# La app de doce factores

<!-- cspell:words Charsets Desechabilidad Inet getenv httpserver javac println produccion recompilar -->

> **Tipo de página:** explicación. Te ayuda a entender las doce prácticas que hacen que un servicio web se despliegue y escale sin sorpresas en la nube; no es una guía de una plataforma concreta.

## El problema

El servicio tiene un `application-prod.properties` con la contraseña de la base de datos, otro para pruebas y otro para la laptop de cada desarrollador. Guarda las sesiones de los usuarios en memoria, así que el balanceador tiene que mandar a cada usuario siempre a la misma instancia. Escribe sus *logs* en `/var/log/pedidos.log` dentro del servidor. Funciona con una instancia. Con tres, los usuarios pierden la sesión al cambiar de instancia, los *logs* están repartidos en tres discos y cambiar la contraseña obliga a recompilar.

## La idea central

**La app de doce factores** es una metodología, escrita por Adam Wiggins, para construir aplicaciones que se ofrecen como servicio web. Reúne doce prácticas que sirven en cualquier lenguaje y con cualquier combinación de servicios de respaldo. Cada factor tiene una frase en el sitio original:

| Factor | En una frase |
| --- | --- |
| I. Código base | Un código base en control de versiones, muchos despliegues |
| II. Dependencias | Declarar y aislar las dependencias de forma explícita |
| III. Configuración | Guardar la configuración en el entorno |
| IV. Servicios de respaldo | Tratar los servicios de respaldo como recursos conectados |
| V. Construir, publicar, ejecutar | Separar estrictamente las etapas de construcción y de ejecución |
| VI. Procesos | Ejecutar la app como uno o más procesos sin estado |
| VII. Asignación de puertos | Exponer los servicios mediante un puerto |
| VIII. Concurrencia | Escalar horizontalmente con el modelo de procesos |
| IX. Desechabilidad | Arranque rápido y apagado ordenado |
| X. Paridad entre entornos | Desarrollo, pruebas y producción tan parecidos como se pueda |
| XI. *Logs* | Tratar los *logs* como flujos de eventos |
| XII. Procesos de administración | Correr las tareas de administración como procesos de una sola vez |

## Cómo se estructura

Cuatro factores explican la mayor parte del problema del inicio.

**Configuración (III).** El sitio define configuración como todo lo que puede cambiar entre despliegues: los datos de conexión a la base y otros servicios, credenciales y valores propios de cada despliegue. Propone una prueba: el código debería poder publicarse como código abierto en cualquier momento sin exponer una sola credencial. Prefiere variables de entorno a archivos de configuración porque se cambian por despliegue sin tocar el código, rara vez terminan en el repositorio por error y no dependen del lenguaje. Y advierte que agrupar la configuración en entornos con nombre (`prod`, `staging`, `qa`) no escala: cada despliegue nuevo pide otro grupo.

**Procesos (VI).** Los procesos no guardan estado y no comparten nada entre sí. El sitio dice que las sesiones pegajosas (*sticky sessions*) violan la metodología y no se deben usar, y que la sesión va en un almacén con expiración como Memcached o Redis. Es lo que permite el [escalado horizontal](escalado-horizontal.md).

**Desechabilidad (IX).** Un proceso que arranca rápido y se apaga con orden puede reemplazarse en cualquier momento. [Health checks y apagado ordenado](../operaciones/health-checks-y-apagado-ordenado.md) lo explica en Spring Boot.

***Logs* (XI).** El sitio dice que la aplicación nunca se ocupa de enrutar ni de guardar su salida: cada proceso escribe su flujo de eventos en `stdout` y el entorno de ejecución lo recoge y lo manda adonde haga falta.

Los [contenedores](contenedores.md) encajan con varios factores a la vez: la imagen es el resultado de la etapa de construcción (V), declara sus dependencias (II), recibe su configuración por variables de entorno (III) y expone un puerto (VII).

## Cuándo no usarlo

- **Aplicaciones de escritorio, móviles o de procesamiento por lotes.** La metodología está escrita para servicios web; algunos factores, como la asignación de puertos, no aplican.
- **Al pie de la letra con secretos.** Las variables de entorno son visibles para cualquier proceso hijo y suelen aparecer en volcados de diagnóstico. Para credenciales, muchas plataformas ofrecen un gestor de secretos que las entrega al proceso; el espíritu del factor III (fuera del código, por despliegue) se mantiene.
- **Como lista para cumplir al cien por ciento desde el primer día.** En un prototipo, separar configuración y no guardar estado en memoria rinde mucho; la paridad completa de entornos puede esperar.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| La misma imagen corre en cualquier entorno, cambiando solo variables | Hay que montar servicios externos para lo que antes vivía en memoria o en disco |
| Instancias intercambiables que se agregan o se quitan sin coordinarse | Más piezas de infraestructura: almacén de sesiones, recolector de *logs* |
| Despliegues sin recompilar para cambiar un valor | Disciplina para no volver a meter configuración en el código |

## Confusiones frecuentes

- **"Sin estado significa sin base de datos."** El estado va en servicios de respaldo (la base, Redis, el almacenamiento de objetos). Lo que no tiene estado es el proceso.
- **"Un `application-prod.yml` en el repositorio cumple el factor III."** Es justo el agrupamiento por entornos con nombre que el sitio dice que no escala, y suele terminar con credenciales en el repositorio.
- **"Escribir a un archivo de *log* es más seguro."** En un contenedor efímero, ese archivo desaparece con el contenedor. La salida estándar la recoge la plataforma.
- **"Los doce factores son solo para Heroku."** Nacieron ahí, pero las ideas son las mismas que piden Kubernetes y los servicios de contenedores de cualquier nube.

## Ejemplo

Java 21, sin bibliotecas, empaquetado con el `Dockerfile` de la página de [contenedores](contenedores.md). Comprobado: compilado con `javac` de OpenJDK 21.0.13, ejecutado en dos contenedores con Docker 29.10.1. El servidor lee su configuración del entorno, escribe sus *logs* en la salida estándar y se apaga con orden al recibir `SIGTERM`.

```java
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
import java.nio.charset.StandardCharsets;
import java.time.Instant;

public class App {

    public static void main(String[] args) throws IOException {
        // Configuración desde el entorno, con valores por defecto para desarrollo.
        int puerto = Integer.parseInt(System.getenv().getOrDefault("PORT", "8080"));
        String saludo = System.getenv().getOrDefault("SALUDO", "hola");
        String entorno = System.getenv().getOrDefault("ENTORNO", "local");

        HttpServer servidor = HttpServer.create(new InetSocketAddress(puerto), 0);
        servidor.createContext("/", intercambio -> {
            byte[] cuerpo = (saludo + " desde " + entorno + "\n").getBytes(StandardCharsets.UTF_8);
            intercambio.sendResponseHeaders(200, cuerpo.length);
            intercambio.getResponseBody().write(cuerpo);
            intercambio.close();
            // Los logs van a la salida estándar; quien ejecuta el proceso decide adónde van.
            System.out.printf("%s GET %s 200%n", Instant.now(), intercambio.getRequestURI());
        });
        // SIGTERM (docker stop, Kubernetes) dispara el apagado ordenado.
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            System.out.println("apagando: dejo de aceptar conexiones");
            servidor.stop(2);
        }));
        servidor.start();
        System.out.printf("escuchando en el puerto %d (entorno=%s)%n", puerto, entorno);
    }
}
```

La misma imagen, dos despliegues que solo cambian variables de entorno:

```console
$ docker run -d --name app1 -p 8081:8080 -e ENTORNO=staging -e SALUDO=buenas ejemplo-app:1.0
$ docker run -d --name app2 -p 8082:9000 -e PORT=9000 -e ENTORNO=produccion ejemplo-app:1.0
$ curl localhost:8081/pedidos
buenas desde staging
$ curl localhost:8082/
hola desde produccion
$ docker stop app1 app2
$ docker logs app1
escuchando en el puerto 8080 (entorno=staging)
2026-12-21T21:45:19.144541562Z GET /pedidos 200
apagando: dejo de aceptar conexiones
```

Ninguno de los dos despliegues necesitó otra imagen ni otro archivo de propiedades: el puerto, el saludo y el nombre del entorno llegaron por variables (factor III) y el puerto se expuso hacia afuera con `-p` (factor VII). Los *logs* no quedaron en un archivo dentro del contenedor: Docker los recogió de la salida estándar y `docker logs` los muestra aun después de detenerlo (factor XI). `docker stop` mandó `SIGTERM` y el *hook* de apagado cerró el servidor (factor IX).

## Referencias

- Wiggins, A. (s. f.). *The Twelve-Factor App*. <https://12factor.net/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219120328/https://12factor.net/)). Introducción, a quién va dirigida y la lista de los doce factores.
- Wiggins, A. (s. f.). *III. Config*. The Twelve-Factor App. <https://12factor.net/config> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261217175348/https://12factor.net/config)). Definición de configuración, la prueba del código abierto, variables de entorno frente a archivos y por qué los entornos con nombre no escalan.
- Wiggins, A. (s. f.). *VI. Processes*. The Twelve-Factor App. <https://12factor.net/processes> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261206075423/https://www.12factor.net/processes)). Procesos sin estado, sesiones pegajosas y almacenes con expiración para la sesión.
- Wiggins, A. (s. f.). *XI. Logs*. The Twelve-Factor App. <https://12factor.net/logs> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261206115502/https://12factor.net/logs)). La app no se ocupa de enrutar ni guardar su salida; escribe en `stdout` y el entorno la recoge.

Última revisión: 2026-12-21
