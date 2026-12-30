# Escalado horizontal

<!-- cspell:words Autoescalado Autoscaler MAXIMO MINIMO autoescalador cachés javac maximo println razon saturarla -->

> **Tipo de página:** explicación. Te ayuda a entender cuándo conviene atender más carga con más instancias en lugar de una máquina más grande, qué necesita la aplicación para permitirlo y cómo decide un autoescalador cuántas instancias poner; no es una guía de configuración de Kubernetes.

## El problema

En el Buen Fin, el tráfico del servicio de pedidos se multiplica por cinco durante unas horas. La respuesta de siempre es pedir un servidor más grande. Funciona hasta que no existe uno más grande, cuesta lo mismo las otras 8 700 horas del año en que no se necesita, y cambiarlo implica reiniciar el único servidor que atiende todo.

## La idea central

Hay dos formas de dar más capacidad. El **escalado vertical** hace más grande la máquina (más CPU, más memoria). El **escalado horizontal** agrega más instancias iguales detrás de un balanceador. La documentación de Kubernetes lo dice así: escalar horizontalmente significa responder a más carga desplegando más *pods*, a diferencia del escalado vertical, que asigna más recursos a los *pods* que ya corren.

El escalado horizontal tiene una condición: que cualquier instancia pueda atender cualquier petición. La [app de doce factores](app-de-doce-factores.md) lo resume en dos factores: procesos sin estado que no comparten nada (VI) y escalar con el modelo de procesos (VIII).

## Cómo se estructura

```mermaid
flowchart LR
    U[Usuarios] --> B[Balanceador]
    B --> I1[Instancia 1]
    B --> I2[Instancia 2]
    B --> I3[Instancia N]
    I1 & I2 & I3 --> R[(Redis: sesiones)]
    I1 & I2 & I3 --> D[(Base de datos)]
```

### Lo que la aplicación necesita

- **Sin estado en el proceso.** La sesión va a un almacén externo con expiración; el sitio de los doce factores dice que las sesiones pegajosas violan la metodología. Los archivos subidos van a un almacenamiento de objetos, no al disco de la instancia.
- **Arranque rápido y apagado ordenado**, para que agregar o quitar instancias no corte peticiones. [Health checks y apagado ordenado](../operaciones/health-checks-y-apagado-ordenado.md) explica cómo.
- **Recursos compartidos que aguanten más clientes.** Diez instancias con un *pool* de 10 conexiones son 100 conexiones a la misma base; [pool de conexiones](../datos/pool-de-conexiones.md) explica por qué eso puede saturarla.
- **Tareas programadas que no se dupliquen.** Un `@Scheduled` corre en cada instancia; con tres instancias, el reporte nocturno se manda tres veces si nada lo coordina.

### Cómo decide un autoescalador

El *HorizontalPodAutoscaler* de Kubernetes revisa las métricas periódicamente (cada 15 segundos por defecto) y calcula cuántas réplicas hacen falta con esta fórmula de su documentación:

```text
réplicas deseadas = ceil(réplicas actuales × valor actual de la métrica / valor objetivo)
```

Si la métrica está cerca del objetivo (a menos de 0.1 de tolerancia por defecto en la razón), no hace nada. Para métricas de uso de CPU o memoria calcula el uso como porcentaje de lo que cada contenedor pidió (`requests`); si los contenedores no declaran esa petición, el uso queda indefinido y el autoescalador no actúa con esa métrica. Su documentación también describe una ventana de estabilización configurable, que al reducir evita quitar réplicas por una baja momentánea.

## Cuándo no usarlo

- **Si la aplicación guarda estado en memoria** y no se puede sacar pronto. Más instancias solo reparten el problema.
- **Si el cuello de botella es la base de datos.** Más instancias de la aplicación mandan más consultas al mismo servidor. Primero hay que revisar [índices](../datos/indices.md), [réplicas de lectura y particionado](../datos/replicacion-y-particionado.md).
- **Con poca carga y estable.** Dos instancias para tolerar la caída de una tienen sentido; un autoescalador para tráfico que no cambia agrega configuración sin beneficio.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Capacidad que crece y baja con la demanda, y se paga por lo que se usa | La aplicación tiene que ser sin estado, con servicios externos para sesiones y archivos |
| Tolerancia a la caída de una instancia | Más conexiones y más carga sobre los servicios compartidos |
| Desplegar reemplazando instancias de una en una, sin cortar el servicio | Coordinar tareas programadas y cachés locales entre instancias |

## Confusiones frecuentes

- **"El autoescalador reacciona al instante."** Mide cada cierto tiempo, decide, y luego las instancias nuevas tienen que arrancar y pasar sus *health checks*. Un pico de segundos llega antes que las réplicas.
- **"Escalar horizontalmente resuelve cualquier lentitud."** Si cada petición tarda por una consulta lenta, diez instancias hacen diez consultas lentas.
- **"Con sesiones pegajosas ya no necesito sacar el estado."** El usuario pierde la sesión cuando su instancia se reinicia o el autoescalador la quita.
- **"Sin `requests`, el autoescalador usa el total del nodo."** La documentación de Kubernetes dice lo contrario: sin la petición declarada, el uso es indefinido y no escala por esa métrica.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. Simula la fórmula del autoescalador con un objetivo de 60 % de CPU, la tolerancia de 0.1, entre 2 y 10 réplicas, un paso cada 15 segundos y una versión simplificada de la ventana de estabilización al reducir, con 300 s elegidos para la simulación. La demanda sube a 4.2 "CPU completas" y luego baja a 1.2.

```java
import java.util.ArrayDeque;
import java.util.Deque;

public class Autoescalado {

    static final double OBJETIVO = 0.60;   // uso de CPU deseado por réplica (60 %)
    static final double TOLERANCIA = 0.10; // no escala si current/objetivo está entre 0.9 y 1.1
    static final int VENTANA_BAJADA = 20;  // pasos de 15 s = 300 s de estabilización al reducir
    static final int MINIMO = 2;
    static final int MAXIMO = 10;

    public static void main(String[] args) {
        // Demanda total en "réplicas de CPU al 100 %", un valor cada 15 segundos.
        double[] demanda = {1.0, 1.0, 1.1, 2.5, 3.5, 4.2, 4.2, 4.0, 2.0, 1.2, 1.2, 1.2,
                            1.2, 1.2, 1.2, 1.2, 1.2, 1.2, 1.2, 1.2, 1.2, 1.2, 1.2, 1.2,
                            1.2, 1.2, 1.2, 1.2, 1.2, 1.2};
        int replicas = MINIMO;
        Deque<Integer> recomendaciones = new ArrayDeque<>();
        System.out.println("  t   demanda  uso/réplica  calculadas  aplicadas");
        for (int paso = 0; paso < demanda.length; paso++) {
            double uso = demanda[paso] / replicas;
            double razon = uso / OBJETIVO;
            int calculadas = Math.abs(razon - 1.0) <= TOLERANCIA
                    ? replicas
                    : (int) Math.ceil(replicas * razon);           // fórmula del HPA
            calculadas = Math.max(MINIMO, Math.min(MAXIMO, calculadas));

            // Al reducir, se usa la recomendación más alta de la ventana: evita oscilar.
            recomendaciones.addLast(calculadas);
            if (recomendaciones.size() > VENTANA_BAJADA) {
                recomendaciones.removeFirst();
            }
            int maximoReciente = recomendaciones.stream().mapToInt(Integer::intValue).max().orElse(calculadas);
            int nuevas = calculadas >= replicas ? calculadas : Math.min(replicas, maximoReciente);

            System.out.printf("%4ds  %6.1f  %9.0f %%  %9d  %9d%n", paso * 15, demanda[paso], uso * 100, calculadas, nuevas);
            replicas = nuevas;
        }
    }
}
```

Salida:

```text
  t   demanda  uso/réplica  calculadas  aplicadas
   0s     1.0         50 %          2          2
  15s     1.0         50 %          2          2
  30s     1.1         55 %          2          2
  45s     2.5        125 %          5          5
  60s     3.5         70 %          6          6
  75s     4.2         70 %          7          7
  90s     4.2         60 %          7          7
 105s     4.0         57 %          7          7
 120s     2.0         29 %          4          7
 135s     1.2         17 %          3          7
 150s     1.2         17 %          3          7
 165s     1.2         17 %          3          7
 180s     1.2         17 %          3          7
 195s     1.2         17 %          3          7
 210s     1.2         17 %          3          7
 225s     1.2         17 %          3          7
 240s     1.2         17 %          3          7
 255s     1.2         17 %          3          7
 270s     1.2         17 %          3          7
 285s     1.2         17 %          3          7
 300s     1.2         17 %          3          7
 315s     1.2         17 %          3          7
 330s     1.2         17 %          3          7
 345s     1.2         17 %          3          7
 360s     1.2         17 %          3          7
 375s     1.2         17 %          3          7
 390s     1.2         17 %          3          7
 405s     1.2         17 %          3          4
 420s     1.2         30 %          2          3
 435s     1.2         40 %          2          3
```

Con 2 réplicas y uso de 55 %, la razón 0.92 cae dentro de la tolerancia y no cambia nada. Cuando la demanda salta a 2.5, el uso llega a 125 % y la fórmula pide 5 réplicas de golpe; dos pasos después llega a 7, donde el uso por réplica vuelve al 60 % objetivo. Al bajar la demanda, la fórmula pide 4 y luego 3, pero la ventana de la simulación mantiene 7 réplicas durante 300 segundos por si la baja es momentánea, y solo después reduce. Ese margen cuesta réplicas ociosas durante cinco minutos, a cambio de no quitar y volver a agregar instancias con cada oscilación.

## Referencias

- The Kubernetes Authors (s. f.). *Horizontal Pod Autoscaling*. Kubernetes Documentation. <https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261220020318/https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)). Introducción (escalado horizontal y vertical); sección "How does a HorizontalPodAutoscaler work?": intervalo de 15 s, uso relativo a `requests`; "Algorithm details": fórmula y tolerancia de 0.1; sección "Stabilization window".
- Wiggins, A. (s. f.). *VI. Processes*. The Twelve-Factor App. <https://12factor.net/processes> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261206075423/https://www.12factor.net/processes)). Procesos sin estado y sesiones pegajosas.

Última revisión: 2026-12-21
