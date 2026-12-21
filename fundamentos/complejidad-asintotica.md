# Complejidad asintótica

<!-- cspell:words Cormen Cuadratico Leiserson Linealítmica Rivest javac milisegundos println -->

> **Tipo de página:** explicación. Te ayuda a estimar cómo crece el costo de un algoritmo cuando crecen los datos y a reconocer las estructuras de la biblioteca estándar que cambian ese crecimiento; no es un curso de análisis de algoritmos.

## El problema

La importación de clientes revisa que no haya correos repetidos. Con el archivo de prueba de mil filas tarda unos milisegundos. En producción llega un archivo de 32 000 filas y la importación tarda segundos; con el de 128 000 del siguiente cliente, minutos. El código no cambió: cambió el tamaño de los datos, y el código compara cada correo con todos los demás.

## La idea central

La **complejidad asintótica** describe cómo crece el número de operaciones de un algoritmo en función del tamaño de la entrada, *n*, cuando *n* es grande. Se escribe con la notación O: O(*n*) quiere decir que, a partir de cierto tamaño, el costo crece como mucho proporcional a *n*. Las constantes y los términos menores se ignoran, porque con *n* grande lo que manda es la forma de la curva. Cormen y coautores lo desarrollan en el capítulo 3 de *Introduction to Algorithms*.

La pregunta práctica es: **si los datos se duplican, ¿qué pasa con el tiempo?**

| Notación | Nombre | Si *n* se duplica | Ejemplo |
| --- | --- | --- | --- |
| O(1) | Constante | No cambia | `get` en un `ArrayList`, `get` en un `HashMap` |
| O(log *n*) | Logarítmica | Suma un paso | Búsqueda binaria, buscar en un índice B-tree |
| O(*n*) | Lineal | Se duplica | Recorrer una lista, `contains` en un `ArrayList` |
| O(*n* log *n*) | Linealítmica | Un poco más del doble | Ordenar con `List.sort` |
| O(*n*²) | Cuadrática | Se multiplica por 4 | Comparar cada elemento con todos los demás |
| O(2*ⁿ*) | Exponencial | Se eleva al cuadrado | Probar todos los subconjuntos |

## Cómo se estructura

### Contar el trabajo

- **Un ciclo sobre *n* elementos** es O(*n*) si el cuerpo es O(1).
- **Dos ciclos anidados sobre los mismos datos** son O(*n*²).
- **Un ciclo que llama a una operación O(*n*)** también es O(*n*²), aunque no se vea un segundo ciclo. Es el caso de `lista.contains(x)` dentro de un `for`: el `contains` de una lista recorre la lista.
- **Partir el problema a la mitad en cada paso** da O(log *n*).

### Lo que promete la biblioteca de Java

La documentación de las colecciones de Java dice el costo de sus operaciones. Para `ArrayList`: `size`, `get`, `set` e `iterator` son de tiempo constante; `add` es de tiempo constante amortizado (agregar *n* elementos cuesta O(*n*)); y todas las demás, como `contains` o `remove` por valor, son lineales. Para `HashMap`, `get` y `put` son de tiempo constante, siempre que la función *hash* reparta bien los elementos. Por eso cambiar una lista por un conjunto suele ser la corrección más barata de un O(*n*²).

### Peor caso, caso promedio y amortizado

O(1) de un `HashMap` es el caso esperado; con un *hash* malo, todo cae en el mismo lugar y se degrada. El `add` amortizado de `ArrayList` es casi siempre O(1), pero de vez en cuando copia todo el arreglo a uno más grande; en promedio, sobre muchas inserciones, sigue siendo constante.

La misma idea aparece en bases de datos: una consulta sin índice recorre la tabla (O(*n*)) y con un índice B-tree baja a O(log *n*). [Índices](../datos/indices.md) lo muestra en PostgreSQL.

## Cuándo no usarlo

- **Con datos pequeños y acotados.** Para 20 elementos, un O(*n*²) simple puede ser más rápido que una estructura más elaborada, porque las constantes que la notación ignora dominan.
- **Como única medida de rendimiento.** Dos algoritmos O(*n*) pueden diferir diez veces por la memoria caché o las asignaciones. La notación dice cómo crece, no cuánto tarda; para eso hay que medir, como en [perfilado en la JVM](../rendimiento/perfilado-en-la-jvm.md).
- **Para optimizar antes de saber dónde está el costo.** Si el tiempo se va en la red o en la base, mejorar la complejidad de un ciclo en memoria no se nota.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Predecir qué pasará con 10 o 100 veces más datos, antes de que pase | La notación oculta constantes que importan con datos pequeños |
| Un vocabulario para discutir alternativas en una revisión de código | Las estructuras más rápidas suelen usar más memoria (un `HashSet` frente a una lista) |
| Detectar en el código patrones que no escalan, como `contains` en un ciclo | El caso esperado no garantiza el peor caso |

## Confusiones frecuentes

- **"O(1) significa rápido."** Significa que no crece con *n*. Una operación O(1) que hace una llamada de red sigue tardando milisegundos.
- **"O(*n*²) siempre es malo."** Con *n* pequeño y fijo puede ser lo más simple y lo más rápido.
- **"Si no veo dos ciclos, es lineal."** Un método de biblioteca dentro del ciclo puede esconder el segundo: `contains`, `indexOf` y `remove(Object)` de una lista son lineales.
- **"`HashMap` es O(1) siempre."** Es O(1) esperado, si el *hash* reparte bien. Una clave con un `hashCode` mal escrito puede hacerlo lineal.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces. Dos formas de detectar correos repetidos: comparar cada par (O(*n*²)) o recordar los vistos en un `HashSet` (O(*n*)). Los datos no tienen repetidos, así que las dos recorren todo, que es su peor caso.

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Random;
import java.util.Set;

public class Complejidad {

    // ¿Hay correos repetidos? Versión O(n²): compara cada par.
    static boolean hayRepetidosCuadratico(List<String> correos) {
        for (int i = 0; i < correos.size(); i++) {
            for (int j = i + 1; j < correos.size(); j++) {
                if (correos.get(i).equals(correos.get(j))) return true;
            }
        }
        return false;
    }

    // Versión O(n): un HashSet responde "¿ya lo vi?" en tiempo constante esperado.
    static boolean hayRepetidosLineal(List<String> correos) {
        Set<String> vistos = new HashSet<>();
        for (String c : correos) {
            if (!vistos.add(c)) return true;
        }
        return false;
    }

    public static void main(String[] args) {
        // Calentamiento: el JIT compila ambos métodos antes de medir.
        for (int i = 0; i < 5; i++) {
            List<String> prueba = generar(3_000);
            hayRepetidosCuadratico(prueba);
            hayRepetidosLineal(prueba);
        }
        System.out.println("      n   O(n²) ms   O(n) ms");
        for (int n : new int[] {4_000, 8_000, 16_000, 32_000}) {
            List<String> correos = generar(n);
            long t0 = System.nanoTime();
            boolean a = hayRepetidosCuadratico(correos);
            long t1 = System.nanoTime();
            boolean b = hayRepetidosLineal(correos);
            long t2 = System.nanoTime();
            if (a || b) throw new AssertionError("no debería haber repetidos");
            System.out.printf("%7d %10.1f %9.2f%n", n, (t1 - t0) / 1e6, (t2 - t1) / 1e6);
        }
    }

    static List<String> generar(int n) {
        List<String> correos = new ArrayList<>();
        Random azar = new Random(42);
        for (int i = 0; i < n; i++) {
            correos.add("usuario" + i + "-" + azar.nextInt(1000) + "@example.com"); // sin repetidos: peor caso
        }
        return correos;
    }
}
```

Salida de la primera ejecución:

```text
      n   O(n²) ms   O(n) ms
   4000       25.1      1.00
   8000      106.5      2.44
  16000      417.3      3.13
  32000     2160.7      6.06
```

Cada vez que *n* se duplica, la versión cuadrática tarda entre 3.9 y 5.2 veces más (de 25 ms a 2 161 ms entre 4 000 y 32 000 correos), cerca del 4 que predice O(*n*²); la lineal se mantiene en pocos milisegundos y crece más o menos al doble. Las otras dos ejecuciones dieron tiempos parecidos (entre 2 075 y 2 276 ms para 32 000). Con 128 000 correos, la versión cuadrática tardaría del orden de 16 veces lo que tardó con 32 000; la lineal, unas 4.

## Referencias

- Cormen, T. H., Leiserson, C. E., Rivest, R. L. y Stein, C. (2022). *Introduction to Algorithms* (4.ª ed.). MIT Press. Cap. 3 (*Characterizing Running Times*): notación O, Ω y Θ.
- Oracle (s. f.). *Class ArrayList*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261214101129/https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)). Descripción de la clase: costo constante, constante amortizado y lineal de cada operación.
- Oracle (s. f.). *Class HashMap*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html> (consultado el 2026-12-21). Descripción de la clase: `get` y `put` de tiempo constante si la función *hash* reparte bien los elementos.

Última revisión: 2026-12-21
