# CAP, PACELC y consistencia eventual

<!-- cspell:words Abadi Megastore PACELC PNUTS Quórums Riak Vogels javac println ésima -->

> **Tipo de página:** explicación. Te ayuda a entender qué decide un sistema replicado cuando la red falla y cuando no falla, y qué garantías hay entre "todos ven lo mismo" y "algún día verán lo mismo"; no es una comparación de bases de datos concretas.

## El problema

El carrito de compras se guarda en tres réplicas, en dos centros de datos. Un día se corta el enlace entre los centros. Un cliente agrega un producto desde un lado; otro proceso lee el carrito desde el otro. El sistema tiene dos opciones y ninguna es gratis: responder con lo que tiene, aunque esté viejo, o negarse a responder hasta poder confirmar con las demás réplicas.

Y aun sin cortes hay una versión diaria de la misma pregunta: cada escritura, ¿espera a que confirmen todas las réplicas, con la latencia que eso cuesta, o confirma rápido y deja que las demás se pongan al día?

## La idea central

- **CAP.** Eric Brewer planteó que un sistema de datos compartidos puede tener a lo sumo dos de tres propiedades: consistencia (C, equivalente a tener una sola copia actualizada de los datos), disponibilidad (A, que cada petición reciba respuesta) y tolerancia a particiones (P, seguir funcionando aunque la red separe a los nodos). En su artículo de 2012 él mismo aclara que "dos de tres" engaña: las particiones son raras, y mientras no hay una no hay que renunciar a nada. La decisión real es qué hacer **durante** una partición: priorizar C (rechazar o retrasar operaciones) o A (responder y reconciliar después).
- **PACELC.** Daniel Abadi propuso completar CAP con el caso normal: si hay partición (P), se elige entre disponibilidad (A) y consistencia (C); si no (E, *else*), se elige entre latencia (L) y consistencia (C). El segundo compromiso existe siempre que hay replicación, porque mantener las réplicas iguales obliga a esperar a la red.
- **Consistencia eventual.** Werner Vogels la define como una forma de consistencia débil: si no llegan escrituras nuevas, con el tiempo todas las lecturas devuelven el último valor. El tiempo entre la escritura y ese momento es la **ventana de inconsistencia**.

## Cómo se estructura

### Qué hacer durante una partición

Brewer describe tres pasos para un sistema que elige disponibilidad: detectar la partición, entrar en un modo de partición donde algunas operaciones se limitan, y recuperarse al volver la comunicación, reconciliando lo que cada lado hizo. Añade que en la práctica una partición es un límite de tiempo: si una réplica no responde a tiempo, el sistema tiene que decidir como si hubiera partición, aunque solo sea lentitud. Por eso la pregunta se conecta con los [*timeouts*](timeouts-reintentos-y-circuit-breaker.md).

### Cómo clasifica PACELC a algunos sistemas

En su artículo, Abadi ubica así la configuración por defecto de varias bases:

| Clasificación | Sistemas que menciona Abadi | Qué significa |
| --- | --- | --- |
| PA/EL | Dynamo, Cassandra, Riak | Disponibles en partición y rápidos sin ella; aceptan lecturas viejas |
| PC/EC | VoltDB/H-Store, Megastore | Consistentes siempre; pagan en disponibilidad y latencia |
| PA/EC | MongoDB | Consistentes en operación normal, disponibles en partición |
| PC/EL | PNUTS | Rápidos en operación normal, consistentes en partición |

La clasificación es de 2012 y de configuraciones por defecto; varios de estos sistemas permiten ajustar el nivel por operación.

### Garantías intermedias

Entre consistencia fuerte y eventual hay garantías más útiles que la eventual a secas. Vogels enumera estas:

- **Leer tus propias escrituras:** quien escribe un valor no vuelve a ver uno anterior.
- **Sesión:** lo mismo, mientras dure la sesión.
- **Lecturas monótonas:** si un proceso vio un valor, no verá después uno más viejo.
- **Escrituras monótonas:** las escrituras de un mismo proceso se aplican en el orden en que las hizo.
- **Causal:** si A le avisa a B que escribió, B ve esa escritura.

### Quórums: N, W y R

Vogels resume la configuración de muchos sistemas replicados con tres números: **N** réplicas guardan cada dato, una escritura se confirma cuando responden **W** réplicas y una lectura pregunta a **R**. Si W + R > N, los conjuntos de escritura y lectura siempre se cruzan en al menos una réplica, y la lectura ve el último valor confirmado. Si W + R ≤ N, puede no cruzarse y la consistencia es débil. Con N = 3, W = 2 y R = 2 se tolera una réplica caída sin perder consistencia; W = 1 hace las escrituras rápidas y R = 1 las lecturas, a cambio de lecturas viejas.

Con una base de un solo líder sucede lo mismo con otro nombre: leer de una réplica asíncrona es R = 1 sobre un dato que se escribió con W = 1. [Replicación y particionado](../datos/replicacion-y-particionado.md) lo muestra en PostgreSQL.

## Cuándo no usarlo

- **Para elegir base de datos con una etiqueta.** Decir "esta base es CP" dice poco: muchas permiten elegir el nivel de consistencia por consulta, y lo que importa es qué garantía necesita cada operación.
- **Consistencia eventual donde una regla no puede violarse ni un momento**, como no vender dos veces el último asiento o no gastar dos veces el mismo saldo. Ahí hace falta una operación consistente (una transacción, un bloqueo o una escritura condicional), aunque el resto del sistema sea eventual. [Concurrencia optimista y pesimista](../datos/concurrencia-optimista-y-pesimista.md) muestra cómo.
- **Para justificar microservicios con datos separados sin medir la ventana.** Si la interfaz muestra al usuario un dato que acaba de cambiar, la consistencia eventual se vuelve un error visible.

## Qué se gana y qué se pierde

| Elección | Se gana | Se pierde |
| --- | --- | --- |
| Consistencia durante la partición (PC) | Nadie lee un valor viejo ni hay conflictos que reconciliar | Operaciones rechazadas o lentas mientras dure la partición |
| Disponibilidad durante la partición (PA) | El sistema sigue respondiendo | Valores viejos y conflictos que hay que resolver al recuperarse |
| Latencia sin partición (EL) | Escrituras y lecturas que no esperan a todas las réplicas | Ventana de inconsistencia en operación normal |
| Consistencia sin partición (EC) | Lecturas siempre actuales | Cada operación espera a la red entre réplicas |

## Confusiones frecuentes

- **"La C de CAP es la C de ACID."** No. En CAP es que todas las réplicas respondan como una sola copia; en ACID es que se respeten las reglas de los datos. [Transacciones y ACID](../datos/transacciones-y-acid.md) lo explica desde el otro lado.
- **"Hay que elegir dos de tres siempre."** Brewer aclara que la elección solo aplica durante una partición. Y no se puede "elegir" CA en un sistema distribuido, porque las particiones no se eligen: ocurren.
- **"Eventual significa que puede tardar horas."** Significa que la garantía no dice cuándo, no que sea lento. Vogels señala que, si no hay fallas, el tamaño máximo de la ventana se puede estimar a partir de los retrasos de comunicación, la carga del sistema y el número de réplicas.
- **"Eventual significa que da igual el orden."** Sin garantías adicionales, un mismo cliente puede ver un valor nuevo y luego uno viejo. Por eso existen las lecturas monótonas y la consistencia de sesión.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. La simulación replica cada dato en N = 3 nodos; cada escritura llega a cada réplica con un retraso de 1 a 20 ms y se confirma cuando responden W réplicas. Justo después, el mismo cliente lee preguntando a R réplicas al azar. La lectura es vieja si ninguna de las R réplicas tenía todavía el valor nuevo. Las seis configuraciones usan la misma semilla (`Random(42)`).

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;
import java.util.Random;

public class Quorum {

    static final int N = 3;                 // réplicas de cada dato
    static final int OPERACIONES = 10_000;  // escrituras, cada una seguida de una lectura

    public static void main(String[] args) {
        System.out.println(" W  R  W+R>N  lecturas viejas  latencia escritura  latencia lectura");
        int[][] configuraciones = {{1, 1}, {2, 1}, {1, 2}, {2, 2}, {3, 1}, {1, 3}};
        for (int[] c : configuraciones) {
            simular(c[0], c[1]);
        }
    }

    static void simular(int w, int r) {
        Random azar = new Random(42); // misma secuencia de retrasos para cada configuración
        int viejas = 0;
        long sumaEscritura = 0;
        long sumaLectura = 0;

        for (int op = 0; op < OPERACIONES; op++) {
            // 1. Escritura: el coordinador la manda a las N réplicas; a cada una le llega
            //    con un retraso distinto, de 1 a 20 ms.
            int[] llegada = new int[N];
            for (int i = 0; i < N; i++) {
                llegada[i] = 1 + azar.nextInt(20);
            }
            // El cliente recibe "escrito" cuando confirman W réplicas: la W-ésima más rápida.
            int[] ordenadas = llegada.clone();
            Arrays.sort(ordenadas);
            int confirmada = ordenadas[w - 1];
            sumaEscritura += confirmada;

            // 2. Lectura inmediata del mismo cliente: pregunta a R réplicas al azar.
            //    Una réplica tiene el valor nuevo si la escritura le llegó antes de la lectura.
            List<Integer> replicas = new ArrayList<>(List.of(0, 1, 2));
            Collections.shuffle(replicas, azar);
            boolean algunaNueva = false;
            int esperaLectura = 0;
            for (int i = 0; i < r; i++) {
                int replica = replicas.get(i);
                if (llegada[replica] <= confirmada) {
                    algunaNueva = true; // el coordinador se queda con la versión más alta
                }
                esperaLectura = Math.max(esperaLectura, 1 + azar.nextInt(20)); // espera a las R respuestas
            }
            sumaLectura += esperaLectura;
            if (!algunaNueva) {
                viejas++;
            }
        }

        System.out.printf("%2d %2d  %-5s  %6d (%5.2f %%)  %15.1f ms  %13.1f ms%n",
                w, r, w + r > N ? "sí" : "no", viejas, 100.0 * viejas / OPERACIONES,
                (double) sumaEscritura / OPERACIONES, (double) sumaLectura / OPERACIONES);
    }
}
```

Salida:

```text
 W  R  W+R>N  lecturas viejas  latencia escritura  latencia lectura
 1  1  no       6433 (64.33 %)              5.5 ms           10.5 ms
 2  1  no       3038 (30.38 %)             10.5 ms           10.5 ms
 1  2  no       3102 (31.02 %)              5.5 ms           13.9 ms
 2  2  sí          0 ( 0.00 %)             10.4 ms           13.9 ms
 3  1  sí          0 ( 0.00 %)             15.5 ms           10.5 ms
 1  3  sí          0 ( 0.00 %)              5.5 ms           15.5 ms
```

Las tres configuraciones con W + R > N no devolvieron ninguna lectura vieja en 10 000 intentos, y las tres con W + R ≤ N devolvieron entre 30 % y 64 %. La latencia muestra la otra mitad de PACELC: con N = 3, pasar de W = 1 a W = 3 casi triplica lo que espera cada escritura (de 5,5 a 15,5 ms), porque hay que esperar a la réplica más lenta. W = 2 y R = 2 queda en medio, y además sigue funcionando con una réplica caída, cosa que W = 3 no puede hacer.

## Referencias

- Abadi, D. (2012). *Consistency Tradeoffs in Modern Distributed Database System Design*. IEEE Computer, 45(2). <https://cs.umd.edu/~abadi/papers/abadi-pacelc.pdf> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261207181606/http://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)). Formulación de PACELC, el compromiso entre latencia y consistencia por la replicación, y la clasificación PA/EL, PC/EC, PA/EC y PC/EL de los sistemas citados.
- Brewer, E. (2012). *CAP Twelve Years Later: How the "Rules" Have Changed*. InfoQ (publicado antes en IEEE Computer). <https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261120205253/https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)). Enunciado de CAP, por qué "dos de tres" engaña, la partición como límite de tiempo y los tres pasos para manejar una partición.
- Vogels, W. (2008). *Eventually Consistent - Revisited*. All Things Distributed. <https://www.allthingsdistributed.com/2008/12/eventually_consistent.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261210073508/https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)). Consistencia fuerte, débil y eventual, ventana de inconsistencia, garantías intermedias y configuraciones de N, W y R.

Última revisión: 2026-12-21
