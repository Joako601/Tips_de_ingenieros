# Perfilado en la JVM

<!-- cspell:words clazz javac jcmd parsear serialización sobrecosto subcomandos -->

> **Tipo de página:** explicación. Te ayuda a encontrar en qué se va el tiempo de una aplicación Java midiendo en lugar de adivinar, con JDK Flight Recorder; no es una guía completa de JFR ni de JDK Mission Control.

## El problema

El reporte nocturno de ventas tarda el doble que hace tres meses. El equipo tiene tres sospechosos: la consulta a la base, la serialización a JSON y "el *garbage collector*". Cada quien optimiza su sospechoso favorito, el reporte sigue tardando lo mismo, y una semana después alguien descubre que el tiempo se iba en partir texto con una expresión regular que se compilaba en cada línea.

## La idea central

**Perfilar** es medir dónde gasta tiempo y memoria un programa mientras corre, para optimizar donde importa. Lo que se suele ver es que el costo se concentra en pocos lugares, y rara vez en los que uno sospechaba.

En la JVM, **JDK Flight Recorder (JFR)** viene incluido en el JDK. Graba eventos de la aplicación y de la JVM (muestras de qué método se está ejecutando, recolecciones de basura, bloqueos, E/S) en un archivo `.jfr`. La documentación del comando `java` dice que la configuración por defecto (`default.jfc`) recoge un conjunto predefinido de información con poco costo y puede usarse en grabaciones que corren de forma continua, y que `profile.jfc` da más datos a cambio de más costo, para periodos cortos.

## Cómo se estructura

### Grabar

- **Al arrancar:** `java -XX:StartFlightRecording=filename=app.jfr,settings=profile -jar app.jar`. Con `duration=60s` la grabación se detiene sola; la documentación indica que `%p` y `%t` en el nombre se reemplazan por el PID y la fecha.
- **En un proceso que ya corre:** `jcmd <pid> JFR.start`, que es lo mismo que hace la opción de arranque, y `jcmd <pid> JFR.dump` para copiar lo grabado a un archivo.

### Leer

El comando `jfr`, también incluido en el JDK, filtra, resume e imprime grabaciones. Sus subcomandos más útiles para empezar:

| Comando | Qué muestra |
| --- | --- |
| `jfr summary app.jfr` | Cuántos eventos de cada tipo hay y cuánto ocupan |
| `jfr view hot-methods app.jfr` | Los métodos que aparecen en más muestras de ejecución |
| `jfr print --events jdk.ExecutionSample app.jfr` | Los eventos crudos, con su pila completa |

Para explorar con gráficas está JDK Mission Control, que abre los mismos archivos.

### El ciclo

1. **Reproduce el caso lento** con datos parecidos a los reales.
2. **Graba** mientras corre.
3. **Mira dónde se concentran las muestras** y sigue la pila hasta tu código: el método caliente suele ser de una biblioteca, y la causa, la forma en que tu código la llama.
4. **Cambia una cosa** y vuelve a medir con el mismo caso. Si no mejora, deshaz el cambio.

## Cuándo no usarlo

- **Antes de saber si hay un problema.** Sin un objetivo (el reporte debe tardar menos de 10 minutos), perfilar lleva a optimizar código que no importa.
- **Con `profile.jfc` todo el tiempo en producción.** La propia documentación lo propone para periodos cortos; para grabación continua está la configuración por defecto.
- **Para un problema que no es de CPU.** Si el tiempo se va esperando a la red o a la base, las muestras de ejecución lo muestran poco; ahí sirven más las trazas distribuidas, las métricas del *pool* de conexiones o el plan de la consulta.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Optimizar donde está el costo, no donde se sospecha | Tiempo para reproducir el caso con datos realistas |
| Una herramienta que ya viene en el JDK, sin instalar agentes | Leer pilas de bibliotecas para llegar a la causa en tu código |
| Una forma de comprobar que un cambio mejoró algo | Un poco de sobrecosto mientras se graba, mayor con `profile.jfc` |

## Confusiones frecuentes

- **"Mido con `System.currentTimeMillis()` alrededor del método y ya."** Eso dice cuánto tarda, no por qué. El perfil muestra qué hay dentro.
- **"El método más caliente es el que hay que cambiar."** Suele ser un método de la biblioteca estándar; lo que hay que cambiar es quién lo llama y cuántas veces.
- **"Perfilar en mi laptop vale para producción."** Sirve para encontrar patrones como el del ejemplo. La proporción exacta cambia con otros datos, otra JVM y otro hardware.
- **"La primera ejecución dice cuánto tarda."** La JVM compila el código caliente mientras corre; las primeras vueltas son más lentas. Mide varias veces.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces en cada versión, más una vez con JFR. El programa parte 200 000 líneas de ventas 40 veces. La versión original usa `String.split("[;]")`; la documentación de `String.split` dice que equivale a `Pattern.compile(regex).split(...)`.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.regex.Pattern;

public class Reporte {

    record Venta(String sku, String fecha, long centavos) {}

    static final Pattern SEPARADOR = Pattern.compile("[;]");

    public static void main(String[] args) {
        boolean corregido = args.length > 0 && args[0].equals("corregido");
        List<String> lineas = new ArrayList<>();
        Random azar = new Random(42);
        for (int i = 0; i < 200_000; i++) {
            lineas.add("SKU-" + azar.nextInt(500) + ";2026-12-" + (1 + azar.nextInt(28)) + ";" + azar.nextInt(100_000));
        }
        long inicio = System.nanoTime();
        long total = 0;
        for (int vuelta = 0; vuelta < 40; vuelta++) {
            for (String linea : lineas) {
                total += (corregido ? parsearCorregido(linea) : parsear(linea)).centavos();
            }
        }
        System.out.printf("%s: total %d en %d ms%n", corregido ? "corregido" : "original",
                total, (System.nanoTime() - inicio) / 1_000_000);
    }

    static Venta parsear(String linea) {
        String[] partes = linea.split("[;]"); // equivale a Pattern.compile("[;]").split(linea)
        return new Venta(partes[0], partes[1], Long.parseLong(partes[2]));
    }

    static Venta parsearCorregido(String linea) {
        String[] partes = SEPARADOR.split(linea); // el Pattern se compila una sola vez
        return new Venta(partes[0], partes[1], Long.parseLong(partes[2]));
    }
}
```

Grabación y lectura:

```console
$ java -XX:StartFlightRecording=filename=reporte.jfr,settings=profile Reporte
original: total 399731746040 en 2590 ms
$ jfr view hot-methods reporte.jfr

                                    Java Methods that Executes the Most

Method                                                                                     Samples Percent
------------------------------------------------------------------------------------------ ------- -------
java.util.regex.Pattern$Start.match(Matcher, int, CharSequence)                                 57  27.94%
java.util.regex.Pattern$BmpCharProperty.match(Matcher, int, CharSequence)                       32  15.69%
java.util.regex.Pattern.expr(Pattern$Node)                                                      23  11.27%
java.util.regex.Pattern.compile()                                                               22  10.78%
java.util.ArrayList.grow(int)                                                                   12   5.88%
java.util.regex.Pattern.clazz(boolean)                                                          11   5.39%
java.lang.Long.parseLong(String, int)                                                           10   4.90%
java.util.regex.Pattern$Node.study(Pattern$TreeInfo)                                             8   3.92%
```

Cuatro de los primeros ocho métodos (`Pattern.expr`, `Pattern.compile`, `Pattern.clazz` y `Pattern$Node.study`) son la compilación de la expresión regular, y suman cerca del 31 % de las muestras: el programa compila el mismo patrón 8 millones de veces. La versión corregida lo compila una vez en una constante. Su perfil ya no tiene esos métodos; lo que queda es aplicar el patrón y convertir números:

```console
$ java -XX:StartFlightRecording=filename=corregido.jfr,settings=profile Reporte corregido
corregido: total 399731746040 en 1801 ms
$ jfr view hot-methods corregido.jfr

                                    Java Methods that Executes the Most

Method                                                                                     Samples Percent
------------------------------------------------------------------------------------------ ------- -------
java.util.regex.Pattern$Start.match(Matcher, int, CharSequence)                                 53  37.86%
java.util.regex.Pattern$BmpCharProperty.match(Matcher, int, CharSequence)                       36  25.71%
java.util.ArrayList.grow(int)                                                                   16  11.43%
java.lang.Long.parseLong(String, int)                                                           11   7.86%
java.util.regex.Pattern.split(CharSequence)                                                      7   5.00%
```

Sin JFR, en tres ejecuciones de cada versión, la original tardó entre 2 378 y 2 620 ms y la corregida entre 1 671 y 1 907 ms: alrededor de un 30 % menos, con el mismo resultado. El siguiente candidato en el perfil es la propia expresión regular (`Pattern$Start.match`); partir con `indexOf` lo eliminaría, y se mediría igual.

## Referencias

- Oracle (s. f.). *Class String*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html> (consultado el 2026-12-21). Métodos `split(String)` y `split(String, int)`: equivalencia con `Pattern.compile(regex).split(...)`.
- Oracle (s. f.). *The java Command*. Java SE 21 Tools Reference. <https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261129140509/https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)). Opción `-XX:StartFlightRecording`: equivalencia con `JFR.start`, parámetros `duration`, `filename` y `settings`, y diferencia entre `default.jfc` y `profile.jfc`.
- Oracle (s. f.). *The jfr Command*. Java SE 21 Tools Reference. <https://docs.oracle.com/en/java/javase/21/docs/specs/man/jfr.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261005125859/https://docs.oracle.com/en/java/javase/21/docs/specs/man/jfr.html)). Descripción y subcomandos `print`, `view` y `summary`.

Última revisión: 2026-12-21
