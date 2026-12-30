# Programación asíncrona: `CompletableFuture` y `async`/`await`

<!-- cspell:words Asincrono Envio bloqueante combínalos dotnet envio javac println -->

> **Tipo de página:** explicación. Te ayuda a componer varias operaciones que esperan (llamadas HTTP, consultas) para que corran a la vez, con límites de tiempo y manejo de errores; no es una referencia completa de la API.

## El problema

La pantalla "mi pedido" necesita tres datos de tres servicios: el cliente (300 ms), sus puntos (200 ms) y el estado del envío (400 ms). El código los pide uno tras otro, así que la pantalla tarda la suma, 900 ms, aunque ninguna llamada depende de las otras. Y si el servicio de envíos se cuelga, la pantalla entera se cuelga con él.

Lanzar tres hilos a mano y esperarlos con `join` resuelve lo primero, pero deja sin resolver cómo combinar los resultados, cómo ponerle un límite de tiempo a cada uno y qué pasa cuando uno falla.

## La idea central

La programación asíncrona representa una operación en curso como un valor: una promesa de resultado. En Java es un `CompletableFuture<T>`; en C#, un `Task<T>`. Sobre ese valor se encadenan pasos ("cuando termine, transforma el resultado", "cuando terminen ambos, combínalos", "si falla, usa esto"), y el código que arma la cadena no se queda bloqueado esperando.

La clave para ganar tiempo es arrancar las operaciones independientes antes de esperar cualquiera. La guía de Microsoft lo explica con el ejemplo de un desayuno: una sola persona puede poner el café, freír los huevos y tostar el pan sin esperar a que termine cada cosa, y solo espera cuando necesita el resultado. Asíncrono no es lo mismo que paralelo: lo primero es no quedarse esperando; lo segundo, tener varios trabajadores.

## Cómo se estructura

### Java: `CompletableFuture`

| Operación | Qué hace |
| --- | --- |
| `supplyAsync(tarea, ejecutor)` | Arranca la tarea en el ejecutor indicado y devuelve el futuro |
| `thenApply(f)` | Transforma el resultado cuando llega, como `map` en `Optional` o `Stream` |
| `thenCompose(f)` | Encadena otra operación asíncrona que depende del resultado, sin anidar futuros |
| `thenCombine(otro, f)` | Espera dos futuros independientes y combina sus resultados |
| `allOf(...)` | Un futuro que termina cuando terminan todos |
| `orTimeout(t)` | Termina con `TimeoutException` si no llegó antes del límite |
| `completeOnTimeout(valor, t)` | Usa un valor por defecto si no llegó antes del límite |
| `exceptionally(f)` | Si la etapa falló, calcula un resultado a partir de la excepción |

La documentación de `CompletableFuture` advierte que los métodos `Async` sin ejecutor explícito corren en `ForkJoinPool.commonPool()`. Ese *pool* es compartido por toda la aplicación, así que bloquearlo con llamadas de red frena a todo lo que lo use. Para tareas que esperan E/S conviene pasar un ejecutor propio; con Java 21, uno de [hilos virtuales](hilos-virtuales.md) es una buena opción.

### C#: `async` y `await`

En C#, un método `async` devuelve un `Task` y `await` suspende el método sin bloquear el hilo hasta que la tarea termina. La guía de Microsoft pide arrancar primero las tareas independientes y esperar cada una solo cuando se necesita su resultado. Para esperar varias están `Task.WhenAll`, que termina cuando terminan todas, y `Task.WhenAny`, que termina con la primera.

## Cuándo no usarlo

- **Cuando las operaciones dependen unas de otras.** Si necesitas el cliente para pedir sus puntos, la cadena es secuencial de todas formas; `thenCompose` la expresa, pero no la acelera.
- **Para trabajo de CPU dentro de una petición.** Dividir un cálculo entre núcleos es paralelismo; para eso están los *streams* paralelos o un *pool* dimensionado a los núcleos, no futuros encadenados.
- **En Java 21 con código bloqueante sencillo.** Con hilos virtuales, escribir el código secuencial y lanzar cada llamada en su propio hilo virtual puede ser más legible que una cadena de `thenCombine`. Las dos opciones resuelven la espera; la diferencia está en cómo se lee el código.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| La espera total es la de la operación más lenta, no la suma | Trazas de error más difíciles de seguir entre etapas |
| Límites de tiempo y valores por defecto por operación | Hay que decidir en qué ejecutor corre cada etapa |
| Combinar resultados sin manejar hilos a mano | Cadenas largas de lambdas que cuesta leer y depurar |

## Confusiones frecuentes

- **"`async` crea un hilo nuevo."** En C#, `await` sobre una operación de E/S no ocupa un hilo mientras espera. La guía de Microsoft insiste en que asíncrono no implica varios hilos.
- **"Si uso `CompletableFuture`, ya es concurrente."** Solo si las operaciones arrancan antes de esperarlas. `supplyAsync(a).join()` seguido de `supplyAsync(b).join()` sigue siendo secuencial.
- **"El *timeout* detiene la tarea lenta."** `orTimeout` y `completeOnTimeout` completan el futuro, pero la tarea que corre detrás sigue hasta terminar, a menos que el código la detenga. En el ejemplo, la llamada de 3 s sigue viva después de que la pantalla ya respondió.
- **"`exceptionally` recibe la excepción original."** En una cadena, la excepción suele llegar envuelta en `CompletionException`; la original está en `getCause()`.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces. Las tres llamadas se simulan con `Thread.sleep` y corren en hilos virtuales.

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

public class Asincrono {

    record Pantalla(String cliente, int puntos, String envio) {}

    // Simulan llamadas remotas que tardan; en un sistema real serían HTTP o base de datos.
    static String cliente(long id) { return esperar(300, "Ana"); }
    static int puntos(long id) { return esperar(200, 1250); }
    static String envio(long pedido) { return esperar(400, "en camino"); }
    static String envioLento(long pedido) { return esperar(3_000, "en camino"); }

    static <T> T esperar(long ms, T valor) {
        try {
            Thread.sleep(ms);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return valor;
    }

    public static void main(String[] args) {
        // 1. Secuencial: los tiempos se suman.
        long inicio = System.nanoTime();
        Pantalla p = new Pantalla(cliente(7), puntos(7), envio(81));
        System.out.printf("Secuencial:   %s en %d ms%n", p, ms(inicio));

        try (ExecutorService ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            // 2. Las tres llamadas arrancan juntas; se combina al final.
            inicio = System.nanoTime();
            CompletableFuture<String> c = CompletableFuture.supplyAsync(() -> cliente(7), ejecutor);
            CompletableFuture<Integer> pts = CompletableFuture.supplyAsync(() -> puntos(7), ejecutor);
            CompletableFuture<String> env = CompletableFuture.supplyAsync(() -> envio(81), ejecutor);
            Pantalla concurrente = c.thenCombine(pts, (nombre, puntos) -> new Pantalla(nombre, puntos, null))
                    .thenCombine(env, (parcial, estado) -> new Pantalla(parcial.cliente(), parcial.puntos(), estado))
                    .join();
            System.out.printf("Concurrente:  %s en %d ms%n", concurrente, ms(inicio));

            // 3. Una dependencia tarda 3 s: se le da 500 ms y se usa un valor por defecto.
            inicio = System.nanoTime();
            CompletableFuture<String> envLento = CompletableFuture.supplyAsync(() -> envioLento(81), ejecutor)
                    .completeOnTimeout("sin dato", 500, TimeUnit.MILLISECONDS);
            Pantalla degradada = CompletableFuture.supplyAsync(() -> cliente(7), ejecutor)
                    .thenCombine(envLento, (nombre, estado) -> new Pantalla(nombre, 0, estado))
                    .join();
            System.out.printf("Con límite:   %s en %d ms%n", degradada, ms(inicio));

            // 4. Un error en una etapa viaja hasta exceptionally.
            String r = CompletableFuture.supplyAsync(() -> {
                        if (true) throw new IllegalStateException("servicio de puntos caído");
                        return 0;
                    }, ejecutor)
                    .thenApply(puntos -> "puntos: " + puntos)
                    .exceptionally(e -> "puntos no disponibles (" + e.getCause().getMessage() + ")")
                    .join();
            System.out.println("Con error:    " + r);
        }
    }

    static long ms(long desde) {
        return (System.nanoTime() - desde) / 1_000_000;
    }
}
```

Salida de la primera ejecución:

```text
Secuencial:   Pantalla[cliente=Ana, puntos=1250, envio=en camino] en 901 ms
Concurrente:  Pantalla[cliente=Ana, puntos=1250, envio=en camino] en 408 ms
Con límite:   Pantalla[cliente=Ana, puntos=0, envio=sin dato] en 501 ms
Con error:    puntos no disponibles (servicio de puntos caído)
```

En las tres ejecuciones, la versión secuencial tardó 901 ms y la concurrente 408 o 409 ms: el tiempo de la llamada más lenta. Con el servicio de envíos colgado, la pantalla respondió a los 501 ms con "sin dato" en vez de esperar 3 s. El error del servicio de puntos llegó envuelto y `getCause()` dio el mensaje original. Al cerrar el ejecutor, el programa todavía espera a que termine la llamada de 3 s, que nadie canceló.

El mismo contraste en C# con .NET 8. Comprobado: compilado y ejecutado con `dotnet run` del SDK 8.0.134.

```csharp
using System.Diagnostics;

// Simulan llamadas remotas; Task.Delay no ocupa un hilo mientras espera.
static async Task<string> ClienteAsync() { await Task.Delay(300); return "Ana"; }
static async Task<int> PuntosAsync() { await Task.Delay(200); return 1250; }
static async Task<string> EnvioAsync() { await Task.Delay(400); return "en camino"; }

var reloj = Stopwatch.StartNew();
var cliente = await ClienteAsync();          // cada await espera antes de arrancar la siguiente
var puntos = await PuntosAsync();
var envio = await EnvioAsync();
Console.WriteLine($"Secuencial:  {cliente}, {puntos}, {envio} en {reloj.ElapsedMilliseconds} ms");

reloj.Restart();
var tCliente = ClienteAsync();               // las tres arrancan aquí
var tPuntos = PuntosAsync();
var tEnvio = EnvioAsync();
await Task.WhenAll(tCliente, tPuntos, tEnvio);
Console.WriteLine($"Concurrente: {tCliente.Result}, {tPuntos.Result}, {tEnvio.Result} en {reloj.ElapsedMilliseconds} ms");
```

```text
Secuencial:  Ana, 1250, en camino en 910 ms
Concurrente: Ana, 1250, en camino en 399 ms
```

## Referencias

- Microsoft (s. f.). *Asynchronous programming with async and await*. Microsoft Learn. <https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261213184511/https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/)). Ejemplo del desayuno, asíncrono frente a paralelo, arrancar tareas antes de esperarlas, `Task.WhenAll` y `Task.WhenAny`.
- Oracle (s. f.). *Class CompletableFuture*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261023090737/https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)). Descripción de la clase (ejecutor por defecto `ForkJoinPool.commonPool()`), y métodos `thenApply`, `thenCompose`, `allOf`, `orTimeout`, `completeOnTimeout` y `exceptionally`.

Última revisión: 2026-12-21
