# Pruebas de carga

<!-- cspell:words Inet autoescaladores cachés duracion httpserver javac println -->

> **Tipo de página:** explicación. Te ayuda a decidir qué tipo de prueba de carga necesitas, a generar la carga de forma que no oculte las colas y a leer el punto donde el servicio deja de aguantar; no es un tutorial de k6, JMeter ni Gatling.

## El problema

El equipo prueba el servicio antes del Buen Fin con un *script* que abre 50 usuarios en un ciclo: cada uno manda una petición, espera la respuesta y manda la siguiente. El resultado es bueno: p99 de 25 ms. El día del evento, con el doble de tráfico, las respuestas tardan medio segundo y empiezan los *timeouts*. La prueba no mintió sobre lo que midió; midió otra cosa.

## La idea central

Una **prueba de carga** somete el sistema a un volumen de tráfico controlado para medir cómo responde: latencia, errores y uso de recursos. La pregunta que responde depende del tipo de prueba. La documentación de k6 distingue seis:

| Tipo | Para qué sirve |
| --- | --- |
| Humo (*smoke*) | Validar que el *script* funciona y que el sistema responde bien con carga mínima |
| Carga promedio | Ver cómo se comporta con el tráfico normal esperado |
| Estrés | Ver cómo se comporta en sus límites, con más carga que el promedio |
| Resistencia (*soak*) | Ver su confiabilidad y rendimiento durante periodos largos |
| Pico (*spike*) | Ver si sobrevive a aumentos súbitos, cortos y masivos |
| Punto de quiebre (*breakpoint*) | Subir la carga poco a poco hasta encontrar el límite de capacidad |

La misma documentación recomienda empezar por una prueba de humo, y pasar a carga promedio y a patrones más complejos solo cuando el *script* y el sistema responden bien con carga mínima.

## Cómo se estructura

### Modelo cerrado y modelo abierto

- **Modelo cerrado:** cada usuario virtual empieza una iteración nueva solo cuando terminó la anterior. La documentación de k6 advierte que así el tiempo de respuesta del sistema influye en la tasa de la prueba: si el servidor se vuelve lento, se mandan menos peticiones. Algunos textos llaman a ese efecto omisión coordinada (*coordinated omission*). Es útil para simular sesiones, pero esconde las colas.
- **Modelo abierto:** los usuarios virtuales llegan de forma independiente de que terminen las iteraciones anteriores, por ejemplo a una tasa fija de 220 por segundo. Así llega el tráfico real de internet: los usuarios nuevos no esperan a que terminen los demás. Si el servidor no da abasto, la cola crece y se ve en la latencia.

### Medir desde la hora programada

En el modelo abierto, la latencia se mide desde el momento en que la petición debía salir, no desde que el generador logró mandarla. Si el generador se atrasa porque está esperando, y mide desde que mandó, el tiempo en cola no aparece en los resultados.

### Qué mirar en el resultado

- **Peticiones atendidas por segundo frente a pedidas.** Mientras sean iguales, el sistema aguanta. Cuando las atendidas se estancan, se llegó a la capacidad.
- **Percentiles**, no promedios: [percentiles de latencia](percentiles-de-latencia.md) explica por qué.
- **Errores y *timeouts*,** separados de las respuestas correctas.
- **El recurso que se agotó** (CPU, conexiones a la base, hilos), para saber qué ajustar. El [pool de conexiones](../datos/pool-de-conexiones.md) y los hilos del servidor son límites frecuentes.

## Cuándo no usarlo

- **Contra producción sin acuerdo.** Una prueba de estrés puede tumbar el servicio o los que dependen de él; se hace en un entorno que se parezca a producción, o en producción con un plan y con todos avisados.
- **Desde la misma máquina, para medir capacidad real.** El generador compite por CPU con el servidor. Sirve para entender el comportamiento, como en el ejemplo; para números de capacidad, el generador va en otra máquina.
- **Con datos que no se parecen a los reales.** Una base con mil filas responde distinto que una con cien millones; los índices y la caché cambian el resultado.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Conocer la capacidad antes de que la descubran los usuarios | Montar y mantener un entorno y datos parecidos a producción |
| Ver dónde se forma la cola y qué recurso se agota | Tiempo para diseñar escenarios realistas |
| Comparar versiones: detectar que un cambio redujo la capacidad | Resultados que solo valen para el escenario probado |

## Confusiones frecuentes

- **"50 usuarios virtuales son 50 peticiones por segundo."** En el modelo cerrado, la tasa depende de cuánto tarde cada respuesta. Si el servidor se vuelve lento, la tasa baja.
- **"Si el promedio está bien, aguanta."** La cola aparece primero en el p99.
- **"Pasó la prueba de estrés, aguanta el pico."** Un pico súbito pone a prueba el arranque de instancias, las cachés frías y los autoescaladores, que una subida gradual no toca.
- **"El servidor aguanta 200 por segundo, así que puedo recibir 200."** Justo en la capacidad, cualquier variación forma una cola. Conviene operar con margen.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces, con el servidor y el generador en la misma máquina. El servidor tiene 4 hilos y cada petición ocupa 20 ms, así que su capacidad teórica es de 200 peticiones por segundo. El generador sigue un modelo abierto, una prueba de punto de quiebre con cinco tasas de 4 segundos cada una, y mide desde la hora programada.

```java
import com.sun.net.httpserver.HttpServer;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class PruebaDeCarga {

    public static void main(String[] args) throws Exception {
        // Servidor bajo prueba: 4 hilos y 20 ms de trabajo por petición → capacidad teórica 200 pet/s.
        HttpServer servidor = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 1000);
        servidor.setExecutor(Executors.newFixedThreadPool(4));
        servidor.createContext("/", e -> {
            try {
                Thread.sleep(20);
            } catch (InterruptedException ignorada) {
                Thread.currentThread().interrupt();
            }
            e.sendResponseHeaders(204, -1);
            e.close();
        });
        servidor.start();
        URI uri = URI.create("http://127.0.0.1:" + servidor.getAddress().getPort() + "/");
        HttpClient cliente = HttpClient.newBuilder().executor(Executors.newVirtualThreadPerTaskExecutor()).build();

        medir(cliente, uri, 50, 2, false); // calentamiento: conexiones y JIT, no se reporta
        System.out.println("tasa pedida  atendidas/s     p50      p99");
        for (int tasa : new int[] {50, 100, 150, 180, 220}) {
            medir(cliente, uri, tasa, 4, true);
        }
        servidor.stop(0);
        System.exit(0);
    }

    // Modelo abierto: las peticiones salen a su hora, aunque las anteriores no hayan respondido.
    static void medir(HttpClient cliente, URI uri, int porSegundo, int segundos, boolean reportar) throws Exception {
        int total = porSegundo * segundos;
        long intervalo = 1_000_000_000L / porSegundo;
        List<Future<Long>> respuestas = new ArrayList<>();
        long inicio = System.nanoTime();
        try (ExecutorService hilos = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < total; i++) {
                long programada = inicio + i * intervalo;
                while (System.nanoTime() < programada) {
                    Thread.onSpinWait();
                }
                respuestas.add(hilos.submit(() -> {
                    HttpRequest req = HttpRequest.newBuilder(uri).timeout(Duration.ofSeconds(30)).build();
                    cliente.send(req, HttpResponse.BodyHandlers.discarding());
                    // Se mide desde la hora programada, no desde que salió: así la cola cuenta.
                    return (System.nanoTime() - programada) / 1_000_000;
                }));
            }
            List<Long> ms = new ArrayList<>();
            for (Future<Long> r : respuestas) {
                ms.add(r.get());
            }
            double duracion = (System.nanoTime() - inicio) / 1e9;
            Collections.sort(ms);
            if (!reportar) {
                return;
            }
            System.out.printf("%7d/s  %11.0f  %6d ms  %6d ms%n", porSegundo, total / duracion,
                    ms.get(ms.size() / 2), ms.get((int) Math.ceil(ms.size() * 0.99) - 1));
        }
    }
}
```

Salida de la primera ejecución:

```text
tasa pedida  atendidas/s     p50      p99
     50/s           50      22 ms      25 ms
    100/s          100      21 ms      26 ms
    150/s          149      21 ms      24 ms
    180/s          179      20 ms      24 ms
    220/s          196     253 ms     486 ms
```

Hasta 180 por segundo, el servidor atendió todo lo que se le pidió y el p99 se mantuvo entre 22 y 26 ms en las tres ejecuciones. A 220 por segundo atendió solo 196: la diferencia se acumuló en la cola y la mediana saltó a unos 255 ms, con un p99 de unos 485 ms. No hubo una degradación gradual: el servicio pasó de bien a mal en cuanto la llegada superó su capacidad. Un generador de modelo cerrado con 4 usuarios virtuales nunca habría visto este escalón, porque habría mandado peticiones solo al ritmo al que el servidor las devolvía.

## Referencias

- Grafana Labs (s. f.). *Load test types*. Grafana k6 Documentation. <https://grafana.com/docs/k6/latest/testing-guides/test-types/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261206034630/https://grafana.com/docs/k6/latest/testing-guides/test-types/)). Los seis tipos de prueba y la recomendación de empezar por la prueba de humo.
- Grafana Labs (s. f.). *Open and closed models*. Grafana k6 Documentation. <https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261204094124/https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)). Definición de los modelos cerrado y abierto, y cómo en el cerrado la latencia del sistema reduce la tasa de la prueba (omisión coordinada).

Última revisión: 2026-12-21
