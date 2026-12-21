# Percentiles de latencia

<!-- cspell:words André Luiz Percentil javac percentil println recalcular teoria cacm -->

> **Tipo de página:** explicación. Te ayuda a medir cuánto tarda un servicio de una forma que muestre lo que viven los usuarios más afectados, y a entender por qué la cola de la distribución pesa más cuando un servicio llama a muchos; no es una guía de una herramienta de monitoreo.

## El problema

El tablero del servicio de pedidos muestra una latencia promedio de 31 ms, estable todo el día. Mientras tanto, soporte recibe quejas de pantallas que tardan casi un segundo. Las dos cosas son ciertas: la mayoría de las peticiones tarda unos 20 ms y unas pocas tardan 500 ms o más. El promedio las mezcla en un número que no describe a nadie.

## La idea central

Un **percentil** dice qué valor no supera un porcentaje de las mediciones. El p50 (la mediana) es la latencia que no supera la mitad de las peticiones; el p99, la que no supera el 99 %. Dicho al revés: una de cada cien peticiones tarda más que el p99.

El capítulo sobre objetivos de nivel de servicio del libro de SRE de Google lo plantea así: la mayoría de las métricas se entienden mejor como distribuciones que como promedios, un promedio simple puede esconder las latencias de la cola y sus cambios, y un percentil alto como el 99 o el 99.9 muestra un peor caso plausible. Agrega que no se puede suponer que la media y la mediana sean iguales, ni siquiera parecidas.

## Cómo se estructura

### Qué percentiles mirar

- **p50** describe la experiencia típica.
- **p95 y p99** describen a los usuarios que esperan más. Un objetivo como "el 99 % de las peticiones en menos de 300 ms" se escribe sobre el p99.
- **p99.9 y el máximo** importan cuando hay mucho volumen: con un millón de peticiones al día, el p99.9 son mil peticiones lentas.

### Por qué la cola crece con el *fan-out*

Cuando una página llama a varios servicios en paralelo, tarda lo que tarda el más lento. Jeffrey Dean y Luiz André Barroso lo cuantifican en *The Tail at Scale*: si un servidor responde normalmente en 10 ms pero su p99 es de un segundo, y una petición necesita la respuesta de 100 servidores así, el 63 % de las peticiones de usuario tardará más de un segundo. La cuenta sale de que la probabilidad de que las 100 llamadas sean rápidas es 0.99¹⁰⁰ ≈ 0.37.

El mismo artículo describe técnicas para recortar la cola, como las **peticiones de cobertura** (*hedged requests*): mandar la petición a una réplica y, si no responde en un tiempo cercano a su p95, mandar una segunda a otra réplica y usar la primera respuesta que llegue. Según los autores, esperar hasta el p95 limita la carga extra a cerca del 5 %.

### Cómo medir sin engañarse

- **Calcula percentiles sobre las mediciones, no sobre promedios.** Promediar el p99 de cinco servidores no da el p99 del total.
- **Mide desde donde espera el usuario.** La latencia del servidor no incluye la red ni la cola de entrada; en una [prueba de carga](pruebas-de-carga.md) también importa medir desde cuándo debía salir la petición.
- **Guarda la distribución** (histogramas) para poder calcular percentiles por ventana de tiempo después.

## Cuándo no usarlo

- **Con pocas mediciones.** El p99 de 50 peticiones es prácticamente la más lenta; con muestras chicas conviene mirar los valores individuales.
- **Para trabajos por lotes** donde importa el tiempo total y no cada operación.
- **Como único indicador.** Un p99 bajo con muchos errores rápidos no es buena noticia; la latencia se lee junto con la tasa de errores y el volumen.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Ver a los usuarios que esperan más, que el promedio esconde | Guardar distribuciones o histogramas, no un solo número |
| Objetivos de servicio que se pueden verificar | Percentiles que no se pueden promediar ni sumar entre servidores |
| Entender por qué una página con muchas llamadas es lenta aunque cada servicio "vaya bien" | Más métricas que mirar y explicar |

## Confusiones frecuentes

- **"El promedio y la mediana son casi lo mismo."** En latencias casi nunca: unas pocas peticiones muy lentas suben el promedio y no mueven la mediana.
- **"Un p99 de 500 ms afecta al 1 % de los usuarios."** Afecta al 1 % de las peticiones. Un usuario que hace cien peticiones en una sesión probablemente vea alguna lenta.
- **"Si cada servicio cumple su p99, la página cumple."** Con *fan-out*, la página hereda la cola de todos.
- **"Puedo promediar los p99 por hora para tener el del día."** No: hay que recalcular sobre todas las mediciones, o combinar histogramas.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. Genera 100 000 latencias con `Random(42)`: el 98 % ronda los 20 ms y el 2 % tarda entre 300 y 800 ms. Calcula la media y varios percentiles, y luego simula páginas que llaman a *k* servicios en paralelo.

```java
import java.util.Arrays;
import java.util.Random;

public class Percentiles {

    public static void main(String[] args) {
        Random azar = new Random(42);
        int n = 100_000;
        double[] latencias = new double[n];
        for (int i = 0; i < n; i++) {
            // 98 % de las peticiones: unos 20 ms. 2 %: esperan una pausa o un disco lento, 300-800 ms.
            latencias[i] = azar.nextDouble() < 0.98
                    ? 15 + azar.nextGaussian() * 3 + azar.nextDouble() * 10
                    : 300 + azar.nextDouble() * 500;
        }
        double media = Arrays.stream(latencias).average().orElseThrow();
        Arrays.sort(latencias);
        System.out.printf("media %.1f ms | p50 %.1f | p90 %.1f | p95 %.1f | p99 %.1f | p99.9 %.1f | máx %.1f%n",
                media, p(latencias, 50), p(latencias, 90), p(latencias, 95), p(latencias, 99), p(latencias, 99.9),
                latencias[n - 1]);

        // Una página que llama a k servicios en paralelo tarda lo que el más lento.
        double p99 = p(latencias, 99);
        System.out.println(" llamadas  peticiones de la página que superan el p99 de un servicio");
        for (int k : new int[] {1, 10, 50, 100}) {
            double teoria = 1 - Math.pow(0.99, k);
            int lentas = 0;
            for (int pagina = 0; pagina < 20_000; pagina++) {
                double peor = 0;
                for (int j = 0; j < k; j++) {
                    peor = Math.max(peor, latencias[azar.nextInt(n)]);
                }
                if (peor > p99) lentas++;
            }
            System.out.printf("%9d  %5.1f %% simulado, %5.1f %% teórico%n", k, 100.0 * lentas / 20_000, 100 * teoria);
        }
    }

    // Percentil por el método del rango más cercano sobre datos ordenados.
    static double p(double[] ordenadas, double percentil) {
        int rango = (int) Math.ceil(percentil / 100 * ordenadas.length);
        return ordenadas[Math.max(0, rango - 1)];
    }
}
```

Salida:

```text
media 30.7 ms | p50 20.1 | p90 25.8 | p95 27.7 | p99 549.9 | p99.9 774.8 | máx 799.8
 llamadas  peticiones de la página que superan el p99 de un servicio
        1    0.9 % simulado,   1.0 % teórico
       10    9.3 % simulado,   9.6 % teórico
       50   39.4 % simulado,  39.5 % teórico
      100   63.1 % simulado,  63.4 % teórico
```

La media de 30.7 ms está por encima de casi todas las peticiones (el p90 es 25.8 ms) y muy por debajo del 2 % lento: no describe a nadie. El p99 de 549.9 ms sí muestra a esos usuarios. En la segunda parte, la simulación reproduce la cuenta de Dean y Barroso: con 100 llamadas en paralelo, el 63.1 % de las páginas supera el p99 de un solo servicio, frente al 63.4 % que da 1 − 0.99¹⁰⁰.

## Referencias

- Dean, J. y Barroso, L. A. (2013). *The Tail at Scale*. Communications of the ACM, 56(2), 74-80. <https://doi.org/10.1145/2408776.2408794> (consultado el 2026-12-21; [copia archivada de la versión en cacm.acm.org](https://web.archive.org/web/20251114001632/https://cacm.acm.org/research/the-tail-at-scale/)). Ejemplo de 100 servidores con p99 de un segundo (63 %) y peticiones de cobertura con su carga extra cercana al 5 %.
- Jones, C., Wilkes, J. y Murphy, N., con Smith, C. (2016). *Service Level Objectives*. En B. Beyer et al. (eds.), *Site Reliability Engineering*. O'Reilly. <https://sre.google/sre-book/service-level-objectives/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261218200311/https://sre.google/sre-book/service-level-objectives/)). Cap. 4: métricas como distribuciones, percentiles altos frente al promedio y la figura 4-1.

Última revisión: 2026-12-21
