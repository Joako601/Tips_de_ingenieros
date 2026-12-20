# Health checks y apagado ordenado

<!-- cspell:words Kubernetes kubelet liveness readiness livenessProbe readinessProbe startupProbe preStop terminationGracePeriodSeconds EndpointSlice EndpointSlices SIGTERM SIGKILL Actuator actuator ApplicationContext CommandLineRunner ApplicationRunner livenessState readinessState httpGet failureThreshold periodSeconds PedidosApplication SpringBootApplication RestController GetMapping GracefulShutdown TomcatWebServer reporteDeVentas javac curl tienda pedidos cachés reintentarse springframework subsecciones subsección configurarlo -->

> **Tipo de página:** explicación. Te ayuda a entender cómo le dice un servicio a la plataforma que está vivo y listo, y cómo se apaga sin cortar las peticiones en curso; no es una guía de Kubernetes.

## El problema

El servicio de pedidos corre en tres instancias detrás de un balanceador. Pasan tres cosas que el balanceador no ve por sí solo:

- **Una instancia arranca** y tarda 20 segundos en calentar cachés y conectarse a la base. Si recibe tráfico en el segundo 1, las primeras peticiones fallan.
- **Una instancia se queda colgada** por un bloqueo entre hilos. El proceso sigue vivo y el puerto acepta conexiones, pero ninguna petición termina.
- **Se despliega una versión nueva** y la plataforma detiene las instancias viejas. Si las mata de golpe, las peticiones a mitad de camino reciben un error, y un pago puede quedar a medias.

## La idea central

Un servicio expone su estado con ***health checks*** (comprobaciones de salud) que la plataforma consulta periódicamente, y separa dos preguntas distintas. La documentación de Spring Boot las define como estados de disponibilidad de la aplicación:

- **Liveness (¿está vivo?).** Si el estado interno permite que la aplicación funcione o se recupere sola. Si falla, la aplicación no se va a recuperar y la plataforma debe reiniciarla.
- **Readiness (¿está listo?).** Si la aplicación puede atender tráfico ahora. Si falla, la plataforma deja de enviarle peticiones por un tiempo, sin reiniciarla. Spring Boot da como casos típicos el arranque, mientras corren los `CommandLineRunner` y `ApplicationRunner`, o cuando la aplicación decide que está demasiado ocupada.

El **apagado ordenado** (*graceful shutdown*) es el tercer elemento: al recibir la señal de terminar, la aplicación deja de aceptar peticiones nuevas, termina las que tiene en curso y recién entonces sale.

## Cómo se estructura

Kubernetes tiene tres sondas (*probes*) que se configuran por contenedor:

| Sonda | Si falla | Uso |
| --- | --- | --- |
| `livenessProbe` | El *kubelet* reinicia el contenedor | Detectar un proceso colgado, como un bloqueo entre hilos |
| `readinessProbe` | Kubernetes quita el *pod* de los *endpoints* de sus servicios | Sacarlo del tráfico mientras arranca o está saturado |
| `startupProbe` | Desactiva las otras dos hasta que tenga éxito | Dar tiempo a una aplicación que tarda en arrancar |

Spring Boot Actuator expone los dos estados como grupos del *endpoint* de salud, `/actuator/health/liveness` y `/actuator/health/readiness`. En el ejemplo de abajo, con Spring Boot 3.5.16 y fuera de Kubernetes, esas dos rutas respondieron `404` hasta activar `management.endpoint.health.probes.enabled=true`. La configuración de Kubernetes que muestra Spring Boot:

```yaml
livenessProbe:
  httpGet:
    path: "/actuator/health/liveness"
    port: <actuator-port>
readinessProbe:
  httpGet:
    path: "/actuator/health/readiness"
    port: <actuator-port>
```

El apagado sigue este orden en Kubernetes, según su documentación sobre la terminación de *pods*:

```mermaid
sequenceDiagram
    participant K as kubelet
    participant A as Aplicación
    participant E as EndpointSlices
    K->>A: preStop (si existe)
    K->>A: SIGTERM al proceso 1
    K->>E: marca el pod como terminando (en paralelo)
    A->>A: deja de aceptar peticiones nuevas
    A->>A: termina las peticiones en curso y sale
    K-->>A: SIGKILL si sigue vivo al vencer el plazo (30 s por defecto)
```

Dos detalles de ese orden importan. Kubernetes saca el *pod* de los *endpoints* **al mismo tiempo** que envía la señal, no antes, así que durante unos instantes pueden seguir llegando peticiones. Y el plazo total (`terminationGracePeriodSeconds`, 30 segundos por defecto) incluye el `preStop`. Si la aplicación espera hasta 20 segundos a sus peticiones (`spring.lifecycle.timeout-per-shutdown-phase`), ese valor debe quedar por debajo del plazo de Kubernetes con margen para el resto del apagado.

En Spring Boot el apagado ordenado viene activado por defecto con Tomcat, Jetty y Reactor Netty; en el ejemplo no hizo falta configurarlo. Al cerrarse el contexto, el servidor deja de aceptar peticiones en la capa de red y espera a las que están en curso.

## Cuándo no usarlo

- **Una base de datos o un servicio externo en la sonda de liveness.** Spring Boot lo desaconseja: si la base falla, la plataforma puede reiniciar todas las instancias a la vez y provocar fallos en cascada, y el reinicio no arregla la base. Por eso Spring Boot no agrega otros indicadores a esos grupos.
- **Dependencias compartidas en readiness sin pensarlo.** La documentación de Spring Boot lo deja a tu criterio: si la base de la que dependen todas las instancias cae y la incluyes en readiness, todas salen de servicio a la vez; si no la incluyes, tienes que manejar el fallo más arriba, por ejemplo con un [*circuit breaker*](../sistemas-distribuidos/timeouts-reintentos-y-circuit-breaker.md) en quien llama.
- **Apagado ordenado con peticiones que duran minutos.** Una exportación de 10 minutos no cabe en un plazo de 30 segundos. Ese trabajo va a una cola, como en [entrega de mensajes](../sistemas-distribuidos/entrega-de-mensajes-y-colas-de-fallidos.md), donde puede reintentarse si se corta.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Una instancia colgada se reinicia sola | Una sonda mal pensada reinicia instancias sanas o las saca del tráfico |
| El tráfico llega solo a instancias listas | Más configuración por servicio: rutas, umbrales, plazos |
| Los despliegues no cortan peticiones en curso | Cada despliegue tarda lo que tarda la petición más lenta, hasta el plazo |

## Confusiones frecuentes

- **"Liveness y readiness son lo mismo con dos nombres."** Fallar liveness reinicia el contenedor; fallar readiness solo deja de enviarle tráfico. Poner en liveness una comprobación que debería ir en readiness convierte una espera en un reinicio.
- **"Si el *health check* responde 200, la aplicación funciona."** La sonda de liveness de Spring Boot dice que el contexto arrancó bien, no que cada función responda. Las fallas de negocio se detectan con [métricas y alertas](slos-y-alertas.md), no con la sonda.
- **"Kubernetes primero quita el tráfico y después manda SIGTERM."** Su documentación dice que ambas cosas pasan en paralelo. Una aplicación que sale apenas recibe la señal puede rechazar peticiones que todavía le estaban llegando.
- **"Con la sonda de liveness no necesito un *startup probe*."** La documentación de Kubernetes aclara que las sondas de liveness no esperan a que tenga éxito la de readiness. Si la aplicación tarda en arrancar, la sonda de liveness puede reiniciarla antes de que termine, una y otra vez; para eso está el *startup probe*.
- **"Desde el IDE se prueba igual."** Spring Boot advierte que detener la aplicación desde el IDE puede ser inmediato si el IDE no envía una señal `SIGTERM`.

## Ejemplo

Aplicación Spring Boot 3.5.16 con `spring-boot-starter-web` y `spring-boot-starter-actuator`, con un *endpoint* que tarda 5 segundos. Comprobado: empaquetada con Maven y OpenJDK 21.0.13, y ejecutada con `java -jar`.

```java
package mx.tienda.pedidos;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
@RestController
public class PedidosApplication {

    public static void main(String[] args) {
        SpringApplication.run(PedidosApplication.class, args);
    }

    // Simula un reporte que tarda 5 segundos en generarse.
    @GetMapping("/reportes/ventas")
    public String reporteDeVentas() throws InterruptedException {
        Thread.sleep(5_000);
        return "reporte listo";
    }
}
```

`application.properties`:

```properties
# Expone solo el endpoint de salud.
management.endpoints.web.exposure.include=health
# Expone los grupos liveness y readiness fuera de Kubernetes.
management.endpoint.health.probes.enabled=true
# El apagado ordenado ya viene activado; esto fija cuánto espera como máximo.
spring.lifecycle.timeout-per-shutdown-phase=20s
```

Con la aplicación arrancada, se consultaron las sondas, se lanzó una petición al reporte, un segundo después se envió `SIGTERM` al proceso (`kill -TERM`), y medio segundo más tarde se intentó una petición nueva:

```text
$ curl localhost:8080/actuator/health/liveness
{"status":"UP"}
$ curl localhost:8080/actuator/health/readiness
{"status":"UP"}
$ curl localhost:8080/actuator/health
{"status":"UP","groups":["liveness","readiness"]}
```

Resultado de las dos peticiones:

```text
Petición nueva tras SIGTERM: curl salió con código 7 (no pudo conectar)
Reporte en curso: "reporte listo" (HTTP 200) tras 5,01 s
```

Registro de la aplicación durante el apagado:

```text
INFO o.s.b.w.e.tomcat.GracefulShutdown : Commencing graceful shutdown. Waiting for active requests to complete
INFO o.s.b.w.e.tomcat.GracefulShutdown : Graceful shutdown complete
```

La petición que ya estaba en curso terminó con su respuesta completa, aunque la señal llegó a la mitad, y la nueva no llegó a entrar porque Tomcat ya había dejado de aceptar conexiones. Ese segundo resultado es el motivo de los dos detalles de Kubernetes de arriba: si el balanceador todavía envía peticiones a esta instancia, se encuentran con la puerta cerrada. Un `preStop` que espera unos segundos antes de que llegue la señal da tiempo a que el *pod* salga de los *endpoints*.

## Referencias

- Kubernetes (s. f.). *Liveness, Readiness, and Startup Probes*. Kubernetes Documentation. <https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20260516075142/https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)). Qué pasa cuando falla cada sonda y por qué las de liveness no esperan a las de readiness.
- Kubernetes (s. f.). *Termination of Pods*. Kubernetes Documentation. <https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261120120009/https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/)). Sección "Pod Termination Flow": `preStop`, `SIGTERM`, retiro en paralelo de las EndpointSlices, plazo de 30 segundos y `SIGKILL`.
- Spring (s. f.). *Endpoints*. Spring Boot Reference, Actuator. <https://docs.spring.io/spring-boot/reference/actuator/endpoints.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261218180715/https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)). Secciones "Kubernetes Probes" y "Checking External State With Kubernetes Probes".
- Spring (s. f.). *Graceful Shutdown*. Spring Boot Reference. <https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261217203819/https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html)). Activado por defecto, comportamiento con peticiones nuevas y en curso, `spring.lifecycle.timeout-per-shutdown-phase` y la advertencia sobre el IDE.
- Spring (s. f.). *SpringApplication*. Spring Boot Reference. <https://docs.spring.io/spring-boot/reference/features/spring-application.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261210081040/https://docs.spring.io/spring-boot/reference/features/spring-application.html)). Sección "Application Availability", subsecciones "Liveness State" y "Readiness State".

Última revisión: 2026-12-19
