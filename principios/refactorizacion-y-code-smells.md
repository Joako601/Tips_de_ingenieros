# Refactorización y *code smells*

<!-- cspell:words BONIFICACION Bonificacion Caracterizacion Despues MAYOREO MINIMO Mayoreo despues javac mayoreo println reescritura refactorizaciones -->

> **Tipo de página:** explicación. Te ayuda a reconocer cuándo el código pide cambios de estructura y a hacerlos sin romper lo que ya funciona; no es un catálogo completo de refactorizaciones.

## El problema

El método que genera las facturas empezó con diez líneas. Hoy tiene cuarenta, mezcla el cálculo del IVA, el descuento por mayoreo, la bonificación para clientes frecuentes y el formato del texto, y tiene números sueltos (`1.16`, `0.05`, `1000`) que nadie recuerda de dónde salieron. Agregar una tasa nueva de IVA obliga a leer todo el método, y la última vez que alguien lo tocó se rompió el descuento.

Hay dos tentaciones. Una es no tocarlo "porque funciona", y cada cambio futuro cuesta más. La otra es reescribirlo de cero en una tarde, y descubrir en producción qué reglas no estaban documentadas en ningún lado más que en ese código.

## La idea central

Martin Fowler define la **refactorización** como una técnica disciplinada para reestructurar código existente, cambiando su estructura interna sin cambiar su comportamiento externo. Su núcleo, dice, es una serie de transformaciones pequeñas que preservan el comportamiento: cada una hace poco, así que es difícil que salga mal, y el sistema sigue funcionando después de cada paso. Sin herramientas que garanticen esos pasos, el respaldo es avanzar en pasos pequeños y probar seguido.

Un ***code smell*** (olor en el código) es, en la definición de Fowler, una señal superficial que suele corresponder a un problema más profundo. El término lo acuñó Kent Beck mientras ayudaba a Fowler con el libro *Refactoring*. Fowler insiste en que un olor no es un problema por sí mismo: es una pista para mirar más de cerca. Un método largo puede estar bien; uno que mezcla cuatro responsabilidades, no.

## Cómo se estructura

### Olores frecuentes y la refactorización que suelen pedir

El capítulo 3 del libro de Fowler, escrito con Beck, cataloga los olores. Algunos de los más comunes:

| Olor | Cómo se ve | Refactorización típica |
| --- | --- | --- |
| Función larga | Un método que hace varias cosas y necesita comentarios para separar sus partes | Extraer función (*Extract Function*) |
| Código duplicado | La misma lógica en dos lugares que hay que cambiar juntos | Extraer función y llamarla desde ambos |
| Lista larga de parámetros | Cinco o seis parámetros, varios siempre juntos | Introducir un objeto de parámetros |
| Obsesión por primitivos | Dinero, correos o códigos como `double` o `String` sueltos | Reemplazar el primitivo por un objeto de valor |
| *Switch* repetidos | El mismo `if`/`switch` sobre un tipo en varios métodos | Reemplazar el condicional por polimorfismo |
| Envidia de funcionalidad | Un método que usa más datos de otra clase que de la suya | Mover la función a esa clase (*Move Function*) |
| Clase de datos | Una clase con campos y sin conducta | Mover a ella la lógica que opera sobre sus datos |
| Literales mágicos | `1.16` o `86400` en medio del código | Reemplazar por una constante con nombre |

### El ciclo

1. **Asegura una red de pruebas.** Si el código no tiene pruebas, empieza por pruebas de caracterización: pruebas que registran lo que el código hace hoy, aunque no sea lo ideal. Michael Feathers las describe en *Working Effectively with Legacy Code*.
2. **Da un paso pequeño:** renombrar, extraer un método, mover una función, reemplazar un literal.
3. **Corre las pruebas.** Si fallan, deshaz el paso en vez de depurar; el paso era pequeño.
4. **Haz commit y repite.** Cada commit deja el código funcionando.

Fowler distingue entre refactorizar y agregar funcionalidad, y recomienda no hacer las dos cosas en el mismo paso. Un buen momento para refactorizar es justo antes de un cambio: primero se acomoda el código para que el cambio sea fácil, y luego se hace el cambio. En un repositorio con [Conventional Commits](../git/conventional-commits.md), esa separación se ve en los tipos `refactor` y `feat`.

## Cuándo no usarlo

- **Sin pruebas ni forma de comparar comportamiento.** Refactorizar a ciegas es reescribir con otro nombre. Primero escribe las pruebas de caracterización.
- **Código que se va a eliminar.** Si el módulo se reemplaza el próximo mes, mejorar su estructura no paga.
- **Mezclado con un cambio de comportamiento en el mismo commit o PR.** Si algo se rompe, nadie sabe si fue la refactorización o la funcionalidad nueva, y la revisión se vuelve difícil.
- **Para perseguir un estilo.** Si el código es claro y nadie lo va a cambiar, que no siga el patrón favorito del equipo no es motivo suficiente.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Cambios futuros más baratos, porque cada regla vive en un solo lugar | Tiempo que no produce funcionalidad visible |
| Nombres que explican el código sin comentarios | Diferencias más grandes en el historial y conflictos con ramas abiertas |
| Errores que aparecen al ordenar el código, antes de que lleguen a producción | Riesgo de cambiar el comportamiento si las pruebas no cubren el caso |

## Confusiones frecuentes

- **"Refactorizar es reescribir."** Una reescritura cambia todo de una vez y valida al final. Refactorizar son pasos pequeños, cada uno comprobado.
- **"Cualquier limpieza es refactorización."** Si cambia lo que el código hace, aunque sea para corregir un error, es otra cosa. La corrección va en su propio paso, después.
- **"Un olor siempre hay que eliminarlo."** Fowler lo plantea como señal para investigar. Un método largo que se lee de corrido puede quedarse así.
- **"Necesito un sprint de refactorización."** Fowler propone refactorizar de forma continua, como parte de cada cambio, en lugar de acumularlo para una fase aparte.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. La versión original mezcla todo en un método:

```java
import java.util.List;

// Versión original: un método largo que mezcla cálculo, reglas y formato.
public class FacturaAntes {

    record Linea(String producto, String tipo, int cantidad, double precio) {}

    static String generar(String cliente, List<Linea> lineas, boolean clienteFrecuente) {
        double total = 0;
        StringBuilder sb = new StringBuilder("Factura para " + cliente + "\n");
        for (Linea l : lineas) {
            double importe = l.cantidad() * l.precio();
            if (l.tipo().equals("LIBRO")) {
                importe = importe; // los libros no llevan IVA
            } else if (l.tipo().equals("ALIMENTO")) {
                importe = importe * 1.0;
            } else {
                importe = importe * 1.16;
            }
            if (l.cantidad() >= 10) {
                importe = importe - importe * 0.05;
            }
            total += importe;
            sb.append("  ").append(l.producto()).append(": ").append(String.format("%.2f", importe)).append("\n");
        }
        if (clienteFrecuente && total > 1000) {
            total = total - 50;
        }
        sb.append("Total: ").append(String.format("%.2f", total));
        return sb.toString();
    }
}
```

Los pasos aplicados, uno a la vez: reemplazar los literales `1.16`, `0.05`, `10`, `1000` y `50` por constantes con nombre; extraer el cálculo del importe a un método y moverlo a `Linea`, porque solo usa datos de la línea (envidia de funcionalidad); reemplazar la cadena de `if` sobre el tipo por un `enum` que conoce su tasa de IVA, de modo que un tipo nuevo es una línea; separar el formato del cálculo del total; y extraer la regla de la bonificación a un método con nombre. El resultado:

```java
import java.util.List;

// Misma conducta, después de varias refactorizaciones pequeñas.
public class FacturaDespues {

    enum Tipo {
        LIBRO(0.0), ALIMENTO(0.0), GENERAL(0.16);

        final double iva;

        Tipo(double iva) {
            this.iva = iva;
        }

        static Tipo de(String nombre) {
            return switch (nombre) {
                case "LIBRO" -> LIBRO;
                case "ALIMENTO" -> ALIMENTO;
                default -> GENERAL;
            };
        }
    }

    record Linea(String producto, String tipo, int cantidad, double precio) {

        static final int CANTIDAD_MAYOREO = 10;
        static final double DESCUENTO_MAYOREO = 0.05;

        double importe() {
            double conIva = cantidad * precio * (1 + Tipo.de(tipo).iva);
            return esMayoreo() ? conIva * (1 - DESCUENTO_MAYOREO) : conIva;
        }

        boolean esMayoreo() {
            return cantidad >= CANTIDAD_MAYOREO;
        }
    }

    static final double MINIMO_BONIFICACION = 1000;
    static final double BONIFICACION_FRECUENTE = 50;

    static String generar(String cliente, List<Linea> lineas, boolean clienteFrecuente) {
        StringBuilder sb = new StringBuilder("Factura para " + cliente + "\n");
        for (Linea l : lineas) {
            sb.append("  ").append(l.producto()).append(": ").append(dinero(l.importe())).append("\n");
        }
        sb.append("Total: ").append(dinero(total(lineas, clienteFrecuente)));
        return sb.toString();
    }

    static double total(List<Linea> lineas, boolean clienteFrecuente) {
        double subtotal = lineas.stream().mapToDouble(Linea::importe).sum();
        return aplicaBonificacion(subtotal, clienteFrecuente) ? subtotal - BONIFICACION_FRECUENTE : subtotal;
    }

    static boolean aplicaBonificacion(double subtotal, boolean clienteFrecuente) {
        return clienteFrecuente && subtotal > MINIMO_BONIFICACION;
    }

    static String dinero(double valor) {
        return String.format("%.2f", valor);
    }
}
```

La prueba de caracterización genera 10 000 facturas al azar con una semilla fija y compara el texto de las dos versiones:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.Random;

// Prueba de caracterización: compara la salida de las dos versiones con 10 000 facturas al azar.
public class Caracterizacion {

    public static void main(String[] args) {
        Random azar = new Random(42);
        String[] tipos = {"LIBRO", "ALIMENTO", "ROPA", "ELECTRONICA"};
        int iguales = 0;
        int casos = 10_000;
        for (int i = 0; i < casos; i++) {
            List<FacturaAntes.Linea> antes = new ArrayList<>();
            List<FacturaDespues.Linea> despues = new ArrayList<>();
            int n = 1 + azar.nextInt(5);
            for (int j = 0; j < n; j++) {
                String tipo = tipos[azar.nextInt(tipos.length)];
                int cantidad = 1 + azar.nextInt(15);
                double precio = 10 + azar.nextInt(500);
                antes.add(new FacturaAntes.Linea("P" + j, tipo, cantidad, precio));
                despues.add(new FacturaDespues.Linea("P" + j, tipo, cantidad, precio));
            }
            boolean frecuente = azar.nextBoolean();
            String a = FacturaAntes.generar("Ana", antes, frecuente);
            String d = FacturaDespues.generar("Ana", despues, frecuente);
            if (a.equals(d)) {
                iguales++;
            }
        }
        System.out.printf("%d de %d facturas idénticas%n", iguales, casos);
        System.out.println(FacturaDespues.generar("Ana", List.of(
                new FacturaDespues.Linea("Novela", "LIBRO", 2, 250),
                new FacturaDespues.Linea("Audífonos", "ELECTRONICA", 1, 899),
                new FacturaDespues.Linea("Café", "ALIMENTO", 12, 95)), true));
    }
}
```

Salida:

```text
10000 de 10000 facturas idénticas
Factura para Ana
  Novela: 500.00
  Audífonos: 1042.84
  Café: 1083.00
Total: 2575.84
```

Las dos versiones produjeron el mismo texto en las 10 000 facturas. La versión nueva todavía usa `double` para el dinero; cambiarlo por `BigDecimal` sería el siguiente paso, pero ese sí cambia resultados en algunos redondeos, así que va en un commit aparte con sus propias pruebas. [Dinero y decimales](../fundamentos/dinero-y-decimales.md) explica por qué.

## Referencias

- Feathers, M. (2004). *Working Effectively with Legacy Code*. Prentice Hall. Cap. 13 (*I Need to Make a Change, but I Don't Know What Tests to Write*): pruebas de caracterización.
- Fowler, M. (2006). *CodeSmell*. <https://martinfowler.com/bliki/CodeSmell.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261220151405/https://martinfowler.com/bliki/CodeSmell.html)). Definición de *code smell*, origen del término con Kent Beck y por qué un olor no es un problema por sí mismo.
- Fowler, M. (2018). *Refactoring: Improving the Design of Existing Code* (2.ª ed.). Addison-Wesley. Cap. 2 (*Principles in Refactoring*): refactorizar frente a agregar funcionalidad y cuándo refactorizar; cap. 3 (*Bad Smells in Code*, con Kent Beck): catálogo de olores.
- Fowler, M. (s. f.). *Refactoring*. <https://refactoring.com/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261220172635/https://refactoring.com/)). Definición de refactorización y transformaciones pequeñas que preservan el comportamiento.

Última revisión: 2026-12-21
