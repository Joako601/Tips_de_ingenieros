# Hilos virtuales

<!-- cspell:words Oracle OpenJDK JEP JFR Tomcat Jetty WebFlux JDBC JPA ReentrantLock Semaphore ThreadLocal newVirtualThreadPerTaskExecutor newFixedThreadPool tracePinnedThreads VirtualThreadPinned SimpleAsyncTaskExecutor SimpleAsyncTaskScheduler applicationTaskExecutor taskScheduler ForkJoinPool javac nanos NANOS ConsultaDePedidos consultarEstado PedidoBloqueado actualizarConSynchronized atendidos ejecutor medir ESPERA incrementAndGet nanoTime toMillis ofNanos ofMillis availableProcessors bloqueante bloqueantes Djdk migrarlo -->

> **Tipo de página:** explicación. Te ayuda a decidir si los hilos virtuales de Java 21 resuelven tu problema de escala y qué trampas tienen; no es una referencia de la API de `java.util.concurrent`.

## El problema

Un servicio de pedidos atiende cada petición en su propio hilo. Para responder, consulta la base de datos, llama al servicio de pagos y espera al de envíos. Casi todo el tiempo de la petición es espera, no cálculo.

Antes de Java 21, cada `Thread` era un hilo de plataforma: una capa delgada sobre un hilo del sistema operativo, que lo ocupa durante toda su vida. Esos hilos tienen una pila grande y son un recurso escaso. Por eso los servidores usan un *pool* de hilos (un grupo fijo que se reutiliza), por ejemplo de 200.

Con 200 hilos, la petición 201 espera en una cola aunque la CPU esté casi ociosa. El límite no lo pone el procesador, sino cuántos hilos bloqueados aguanta el proceso.

La respuesta habitual fue la [programación asíncrona](programacion-asincrona.md) o reactiva. Spring Framework explica que creó WebFlux por la necesidad de una pila web no bloqueante que maneje la concurrencia con pocos hilos. El costo es otro estilo de código, no bloqueante y declarativo, con una curva de aprendizaje que Spring describe como empinada. La misma documentación reconoce que el código imperativo es el más fácil de escribir, entender y depurar.

## La idea central

Un **hilo virtual** (*virtual thread*) es una instancia de `java.lang.Thread` que no está atada a un hilo del sistema operativo. La implementa el runtime de Java, no el sistema operativo, y un proceso puede tener millones. Llegó a Java 21 con la JEP 444.

Para ejecutarse, el hilo virtual se **monta** sobre un hilo de plataforma, que la documentación llama **portador** (*carrier*). Cuando el hilo virtual hace una operación de E/S bloqueante, el runtime lo suspende y lo **desmonta**: el portador queda libre para ejecutar otro hilo virtual. Cuando la E/S termina, el hilo virtual se vuelve a montar, quizá sobre otro portador.

El resultado: escribes código bloqueante, en el estilo de un hilo por petición, y la espera deja de ocupar un hilo del sistema operativo.

Oracle insiste en un punto: los hilos virtuales no son hilos más rápidos. No ejecutan el código más rápido que un hilo de plataforma. Existen para dar escala (más trabajo terminado por segundo), no velocidad (menos latencia por tarea).

## Cómo se estructura

**Un hilo virtual por tarea.** `Executors.newVirtualThreadPerTaskExecutor()` crea un hilo virtual nuevo para cada tarea que le envías. Su `close()` espera a que todas terminen, así que encaja en un `try` con recursos.

**Nunca un pool de hilos virtuales.** Un pool existe para repartir un recurso caro. Los hilos virtuales son baratos: Oracle recomienda que cada uno represente una tarea, no un recurso compartido. Si necesitas limitar cuántas tareas tocan algo a la vez, usa un `Semaphore`. Un [pool de conexiones](../datos/pool-de-conexiones.md) a la base ya hace ese papel: con diez conexiones, el hilo once espera, y no hace falta otro semáforo encima.

**Fijación (*pinning*) en Java 21.** Hay casos en que el hilo virtual no se puede desmontar al bloquearse y retiene a su portador. En Java 21 pasa cuando ejecuta código dentro de un bloque o método `synchronized`, o un método nativo o una función externa. La fijación no hace incorrecto el programa, pero le quita escala: si todos los portadores quedan fijados, los demás hilos virtuales esperan.

En Java 21 tienes dos formas de detectarla. La propiedad `-Djdk.tracePinnedThreads=full` (o `short`) imprime la pila cuando un hilo se bloquea fijado. El evento de JDK Flight Recorder `jdk.VirtualThreadPinned` se registra cuando la fijación supera un umbral, 20 ms por omisión. Para la fijación larga y frecuente, Oracle recomendaba cambiar `synchronized` por `ReentrantLock`.

**Lo que cambió en JDK 24.** La JEP 491, entregada en JDK 24 (disponible desde el 18 de marzo de 2025), hace que un hilo virtual bloqueado dentro de `synchronized` libere su portador. También se desmonta al esperar un monitor y en `Object.wait()`. La fijación queda para casos poco frecuentes, por ejemplo código nativo que vuelve a llamar a Java y se bloquea. Con esto, `jdk.tracePinnedThreads` deja de tener efecto, el evento de JFR se conserva para los casos restantes y migrar a `ReentrantLock` ya no hace falta. La JEP aclara que no hay que revertir el código que ya migraste.

**En Spring Boot.** Desde la versión 3.2, con Java 21 o superior, la propiedad `spring.threads.virtual.enabled=true` hace que Tomcat y Jetty procesen las peticiones en hilos virtuales. También cambia el `applicationTaskExecutor` (el que usan `@Async` y el procesamiento asíncrono de Spring MVC) por un `SimpleAsyncTaskExecutor` con hilos virtuales, y el planificador de tareas por un `SimpleAsyncTaskScheduler`. Spring Boot 3.2 agregó además `spring.main.keep-alive`, que mantiene viva la JVM aunque solo queden hilos virtuales o hilos *daemon* (de fondo).

Los hilos virtuales siguen siendo `Thread`: las [condiciones de carrera y las reglas de memoria compartida](condiciones-de-carrera-y-memoria-compartida.md) aplican igual. Los [bloqueos y deadlocks](bloqueos-y-deadlocks.md) también: un ciclo de espera entre hilos virtuales los deja parados igual, y `ThreadMXBean.findDeadlockedThreads()` no detecta los ciclos que incluyen hilos virtuales.

## Cuándo no usarlo

- **Trabajo de CPU.** Si la tarea calcula en lugar de esperar, no hay espera que aprovechar. Oracle aclara que no están pensados para operaciones largas e intensivas en CPU.
- **Pocas tareas concurrentes.** La regla práctica de Oracle: si tu aplicación nunca llega a 10 000 hilos virtuales o más, es poco probable que se beneficie.
- **Cuando el cuello de botella es un recurso limitado.** Diez mil peticiones en hilos virtuales siguen compartiendo, por ejemplo, 20 conexiones a la base. Los hilos ya no faltan, pero la espera se muda a la cola del pool de conexiones.
- **Con `ThreadLocal` usado como caché de objetos caros.** Los hilos virtuales admiten `ThreadLocal`, pero nunca se reutilizan entre tareas. Un objeto caro guardado ahí se crea una vez por tarea, no una vez por hilo del pool. Para datos de contexto, como el usuario de la petición, sigue siendo razonable.
- **En Java 21 a 23, con mucha E/S dentro de `synchronized`.** Si una biblioteca que usas bloquea dentro de un monitor en cada petición, la fijación puede anular la ganancia. Actualiza a JDK 24 o mide antes.
- **Si la aplicación ya es reactiva.** Oracle advierte que los marcos que no dedican un hilo por tarea no deben esperar mucho beneficio, y desaconseja mezclar código bloqueante con marcos asíncronos.

## Qué se gana y qué se pierde

| Modelo | Se gana | Se pierde |
| --- | --- | --- |
| Hilo de plataforma por petición, con pool | Código bloqueante, fácil de leer y depurar | La concurrencia queda limitada por el tamaño del pool |
| Reactivo (WebFlux) | Mucha concurrencia con pocos hilos | Otro estilo de código, curva de aprendizaje y bibliotecas no bloqueantes en toda la cadena |
| Hilo virtual por petición | Código bloqueante y mucha concurrencia cuando la tarea espera E/S | Fijación en Java 21 a 23, cuidado con `ThreadLocal` y con los recursos limitados que quedan detrás |

## Confusiones frecuentes

- **"Los hilos virtuales hacen más rápida mi aplicación."** Cada tarea tarda lo mismo. Lo que cambia es cuántas tareas pueden esperar a la vez sin ocupar hilos del sistema.
- **"Conviene un pool de hilos virtuales para reutilizarlos."** Es lo contrario de lo que recomienda Oracle. Crea uno por tarea y limita con semáforos o con el pool del recurso escaso.
- **"Con hilos virtuales puedo tener 10 000 consultas a la base a la vez."** Puedes tener 10 000 tareas esperando. Cuántas consultas corren a la vez lo decide el pool de conexiones.
- **"`synchronized` siempre fija el hilo virtual."** Eso valía en Java 21 a 23. Desde JDK 24, con la JEP 491, ya no.
- **"Los hilos virtuales reemplazan a la programación reactiva."** Lectura nuestra: resuelven el motivo de escala que llevó a muchos equipos a lo reactivo, pero no lo convierten en innecesario para todo. Si ya tienes un sistema reactivo que funciona, no hay una razón de escala para migrarlo.

## Ejemplo

Dominio de pedidos con Java 21. Comprobado: compilado con `javac` y ejecutado tres veces con OpenJDK 21.0.13.1 en una máquina de 4 procesadores. Diez mil tareas consultan el estado de un pedido; cada consulta simula 100 ms de E/S con `Thread.sleep`.

```java
import java.time.Duration;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.stream.IntStream;

public class ConsultaDePedidos {
    static final int PEDIDOS = 10_000;
    static final Duration ESPERA_DE_E_S = Duration.ofMillis(100);

    static int consultarEstado(int pedidoId, AtomicInteger atendidos) {
        try {
            Thread.sleep(ESPERA_DE_E_S); // espera, no cálculo
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        atendidos.incrementAndGet();
        return pedidoId;
    }

    static void medir(String nombre, ExecutorService ejecutor) {
        var atendidos = new AtomicInteger();
        long inicio = System.nanoTime();
        try (ejecutor) { // close() espera a que terminen todas las tareas
            IntStream.range(0, PEDIDOS).forEach(id ->
                    ejecutor.submit(() -> consultarEstado(id, atendidos)));
        }
        long ms = Duration.ofNanos(System.nanoTime() - inicio).toMillis();
        System.out.printf("%-28s %5d pedidos en %5d ms%n", nombre, atendidos.get(), ms);
    }

    public static void main(String[] args) {
        medir("pool fijo de 200 hilos", Executors.newFixedThreadPool(200));
        medir("un hilo virtual por tarea", Executors.newVirtualThreadPerTaskExecutor());
    }
}
```

```text
pool fijo de 200 hilos       10000 pedidos en  5055 ms
un hilo virtual por tarea    10000 pedidos en   217 ms
```

El pool fijo tardó unos 5 s en las tres ejecuciones: 10 000 tareas entre 200 hilos son 50 tandas de 100 ms. Con hilos virtuales tardó entre 194 y 219 ms, porque todas las tareas esperan a la vez. Ninguna tarea fue más rápida; terminaron más por segundo.

Para ver la fijación, un segundo programa (`PedidoBloqueado`, no incluido completo aquí) lanzó 100 pedidos en hilos virtuales, cada uno con su propio monitor y la espera dentro de un método `synchronized`, tardó unos 2 520 ms. Con `ReentrantLock` tardó unos 104 ms. Lectura nuestra: el tiempo coincide con 4 portadores fijados, uno por procesador, que atienden las 100 tareas de 4 en 4, en 25 tandas de 100 ms. Con `-Djdk.tracePinnedThreads=short`, Java 21 imprimió la causa:

```text
VirtualThread[#22]/runnable@ForkJoinPool-1-worker-3 reason:MONITOR
    PedidoBloqueado$Pedido.actualizarConSynchronized(PedidoBloqueado.java:14) <== monitors:1
```

No lo probamos en JDK 24; según la JEP 491, ahí la versión con `synchronized` ya no fija los portadores.

En Spring Boot 3.2 o posterior, con Java 21, basta una línea en `application.yml` para que los controladores corran en hilos virtuales:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

En C# con .NET 8, el mismo objetivo se logra con otro enfoque: `await` no bloquea el hilo mientras la tarea espera, pero el código se escribe de forma explícita como asíncrono. Comprobado: el programa siguiente se compiló y se ejecutó tres veces con .NET SDK 8.0.134 en la misma clase de máquina de 4 procesadores. Son las mismas diez mil consultas de 100 ms, primero bloqueando con `Thread.Sleep` dentro del *pool* de hilos y después con `await Task.Delay`:

```csharp
using System.Diagnostics;

const int Pedidos = 10_000;
var esperaDeES = TimeSpan.FromMilliseconds(100);

// Bloqueante: cada tarea ocupa un hilo del pool mientras espera.
int ConsultarEstadoBloqueante(int pedidoId)
{
    Thread.Sleep(esperaDeES); // espera, no cálculo
    return pedidoId;
}

// Asíncrona: mientras espera, la tarea no ocupa ningún hilo.
async Task<int> ConsultarEstadoAsync(int pedidoId)
{
    await Task.Delay(esperaDeES); // en una aplicación real, una llamada de E/S con await
    return pedidoId;
}

async Task Medir(string nombre, Func<int, Task<int>> consulta)
{
    var reloj = Stopwatch.StartNew();
    var resultados = await Task.WhenAll(Enumerable.Range(0, Pedidos).Select(consulta));
    Console.WriteLine($"{nombre,-28} {resultados.Length,5} pedidos en {reloj.ElapsedMilliseconds,5} ms");
}

await Medir("Thread.Sleep en el pool", id => Task.Run(() => ConsultarEstadoBloqueante(id)));
await Medir("await Task.Delay", ConsultarEstadoAsync);
```

```text
Thread.Sleep en el pool      10000 pedidos en 50819 ms
await Task.Delay             10000 pedidos en   117 ms
```

La versión con `await` tardó entre 112 y 117 ms en las tres ejecuciones, del mismo orden que los hilos virtuales. La versión bloqueante tardó entre 45 y 51 s, peor que el pool fijo de Java, porque el *pool* de .NET no empieza con 200 hilos: según Microsoft, crea hilos a demanda hasta un mínimo y, pasado ese mínimo, puede crear más o esperar a que terminen tareas. Mientras tanto, las tareas bloqueadas retienen los pocos hilos que hay. La diferencia de fondo es dónde se paga: Java 21 permite escribir código bloqueante sin bloquear el hilo del sistema, mientras que .NET pide que la asincronía esté escrita con `async` y `await` en toda la cadena de llamadas.

## Referencias

- Oracle (s. f.). *Virtual Threads* (Java Platform, Standard Edition Core Libraries, Release 21). <https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261204054603/https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)). Secciones *What is a Platform Thread?*, *What is a Virtual Thread?*, *Why Use Virtual Threads?*, *Scheduling Virtual Threads and Pinned Virtual Threads* y la guía de adopción: hilos portadores, desmontaje en E/S, escala y no velocidad, fijación con `synchronized` y métodos nativos, `jdk.tracePinnedThreads`, el evento `jdk.VirtualThreadPinned`, no hacer pool, semáforos y `ThreadLocal`.
- OpenJDK (s. f.). *JEP 444: Virtual Threads*. <https://openjdk.org/jeps/444> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261012100907/https://openjdk.org/jeps/444)). Especificación de la función en Java 21. No pudimos abrir la página al escribir esta revisión; lo que la página dice de los hilos virtuales en Java 21 se apoya en la guía de Oracle.
- OpenJDK (s. f.). *JEP 491: Synchronize Virtual Threads without Pinning*. <https://openjdk.org/jeps/491> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261012101113/https://openjdk.org/jeps/491)). Secciones *Motivation*, *Overcoming pinning*, *Diagnosing remaining cases of pinning* y *Choosing between synchronized and java.util.concurrent.locks*.
- OpenJDK (s. f.). *JDK 24*. <https://openjdk.org/projects/jdk/24/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261120223248/https://openjdk.org/projects/jdk/24/)). La JEP 491 forma parte de JDK 24, disponible desde el 18 de marzo de 2025.
- Spring (s. f.). *Spring Boot 3.2 Release Notes*. <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261214033529/https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.2-Release-Notes)). Sección *Support for Virtual Threads*: `spring.threads.virtual.enabled`, Tomcat, Jetty, ejecutores y `spring.main.keep-alive`.
- Spring (s. f.). *Task Execution and Scheduling* (Spring Boot 3.4 Reference). <https://docs.spring.io/spring-boot/3.4/reference/features/task-execution-and-scheduling.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260224234844/https://docs.spring.io/spring-boot/3.4/reference/features/task-execution-and-scheduling.html)). `SimpleAsyncTaskExecutor` y `SimpleAsyncTaskScheduler` con hilos virtuales.
- Spring (s. f.). *Overview* (Spring WebFlux, Spring Framework Reference). <https://docs.spring.io/spring-framework/reference/web/webflux/new-framework.html> (consultado el 2026-12-17). Secciones *Overview*, *Applicability* y *Concurrency Model*: por qué existe WebFlux y cuándo conviene Spring MVC.
- Microsoft (s. f.). *Asynchronous programming with async and await*. <https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261213184511/https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)). `await` no bloquea el hilo mientras la tarea espera.
- Microsoft (s. f.). *The managed thread pool*. <https://learn.microsoft.com/en-us/dotnet/standard/threading/the-managed-thread-pool> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261003150602/https://learn.microsoft.com/en-us/dotnet/standard/threading/the-managed-thread-pool)). Secciones *Thread pool minimums* y *When not to use thread pool threads*: hilos creados a demanda hasta un mínimo y tareas bloqueadas que impiden que otras empiecen.

Última revisión: 2026-12-21
