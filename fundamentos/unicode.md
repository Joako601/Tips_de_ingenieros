# Unicode y codificación de texto

<!-- cspell:words Charsets CİUDAD NFKC NFKD VARCHAR grafema grafemas javac println -->

> **Tipo de página:** explicación. Te ayuda a entender por qué dos textos que se ven iguales pueden no serlo, cuánto mide realmente un texto y dónde se rompe el código que asume una letra por `char`; no es una explicación completa del estándar Unicode.

## El problema

Un usuario se registra como "José" desde un iPhone y luego no puede iniciar sesión desde Windows: el sistema dice que no existe. La validación de "máximo 20 caracteres" rechaza un nombre de 18 letras con emojis. Un SMS se corta y el último carácter llega como un símbolo raro. Y la columna `VARCHAR(20)` de la base acepta en una base y rechaza en otra el mismo texto.

## La idea central

**Unicode** asigna un número, llamado **punto de código**, a cada carácter: `U+00E9` es "é", `U+1F44D` es "👍". Una **codificación** dice cómo se guardan esos números en bytes. UTF-8 usa de 1 a 4 bytes por punto de código y es la codificación común en archivos, redes y bases de datos. Java guarda los `String` en UTF-16: la documentación de `String` explica que los caracteres fuera del plano básico se representan con **pares sustitutos**, de modo que ocupan dos posiciones, y que `length()` cuenta esas unidades de 16 bits, no caracteres.

Además, lo que una persona percibe como una letra (un **grafema**) puede ser varios puntos de código: una "e" más un acento combinable, o un emoji más un modificador de tono de piel.

Por eso "¿cuánto mide este texto?" tiene al menos cuatro respuestas: unidades UTF-16 (`length()`), puntos de código, grafemas y bytes en UTF-8.

## Cómo se estructura

### La misma letra, dos formas

La documentación de `Normalizer` lo explica con la "Á": puede escribirse como un solo punto de código (`U+00C1`, forma compuesta) o como "A" más un acento agudo combinable (`U+0041 U+0301`, forma descompuesta). Para el usuario son la misma letra, y al buscar o comparar texto hay que tratarlas como equivalentes. Para eso está la **normalización**, que define el anexo 15 del estándar Unicode y que Java ofrece en cuatro formas:

| Forma | Qué hace |
| --- | --- |
| NFC | Compone: deja "é" como un solo punto de código cuando existe |
| NFD | Descompone: separa "é" en "e" más el acento |
| NFKC | Compone y además reemplaza variantes de compatibilidad, como ligaduras, por su equivalente |
| NFKD | Descompone y reemplaza variantes de compatibilidad |

### Reglas prácticas

- **Normaliza al entrar** (por lo general a NFC) lo que se compara o se usa como clave: usuarios, correos, nombres de archivo.
- **Declara la codificación siempre** que conviertas entre bytes y texto: `getBytes(StandardCharsets.UTF_8)`, `new String(bytes, UTF_8)`, `javac -encoding UTF-8`. La codificación por defecto depende de la plataforma y de la versión.
- **Cuenta lo que el negocio quiere contar.** Un límite para una persona son grafemas; un límite de almacenamiento son bytes.
- **No cortes texto por `substring` con posiciones arbitrarias**: puedes partir un par sustituto o separar una letra de su acento.
- **Pasa el idioma a `toUpperCase` y `toLowerCase`.** Las reglas cambian por idioma: en turco, la "i" en mayúscula es "İ".

## Cuándo no usarlo

- **Identificadores técnicos** como códigos de producto o claves de API, que se restringen a ASCII por diseño. Validar el alfabeto permitido es más simple que normalizar.
- **Normalizar NFKC texto que se va a mostrar tal cual.** Las formas de compatibilidad cambian caracteres (una ligadura se vuelve varias letras); sirven para buscar, no para guardar el original.
- **Contar grafemas en cada operación interna.** Es más caro que `length()`. Úsalo donde una persona ve el resultado, como un límite de caracteres en un formulario.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Búsquedas, comparaciones e inicios de sesión que funcionan en cualquier dispositivo | Un paso de normalización en las entradas |
| Límites de longitud que coinciden con lo que la persona ve | Contar grafemas cuesta más que contar `char` |
| Textos que no se corrompen al pasar por archivos, redes y bases | Disciplina para declarar la codificación en cada conversión |

## Confusiones frecuentes

- **"Un `char` es un carácter."** Es una unidad UTF-16. Un emoji ocupa dos, y una letra con acento combinable ocupa dos `char` aunque se vea como una.
- **"UTF-8 y Unicode son lo mismo."** Unicode es el catálogo de caracteres; UTF-8 es una forma de guardarlos en bytes, entre varias.
- **"Si se ve igual, `equals` da `true`."** Solo si los puntos de código son los mismos. Las formas compuesta y descompuesta se ven igual y son distintas.
- **"`VARCHAR(20)` son 20 letras."** Depende de la base: algunas cuentan caracteres y otras bytes. Con UTF-8, una letra puede ocupar hasta 4 bytes.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac -encoding UTF-8` de OpenJDK 21.0.13 y ejecutado con salida en UTF-8. El conteo de grafemas usa `\X` de las expresiones regulares de Java, que reconoce un grafema extendido.

```java
import java.nio.charset.StandardCharsets;
import java.text.Normalizer;
import java.util.List;
import java.util.Locale;
import java.util.regex.Pattern;

public class Unicode {

    public static void main(String[] args) {
        // 1. La misma "é" escrita de dos formas.
        String compuesta = "Jos\u00E9";        // é como un solo punto de código (U+00E9)
        String descompuesta = "Jose\u0301";    // e + acento combinable (U+0301)
        System.out.println("Se ven igual: " + compuesta + " / " + descompuesta);
        System.out.println("equals: " + compuesta.equals(descompuesta));
        System.out.println("equals tras NFC: " + Normalizer.normalize(compuesta, Normalizer.Form.NFC)
                .equals(Normalizer.normalize(descompuesta, Normalizer.Form.NFC)));

        // 2. ¿Cuánto mide un texto? Depende de qué cuentes.
        System.out.println("texto      length  puntos  grafemas  bytes UTF-8");
        for (String s : List.of("año", compuesta, descompuesta, "👍", "👍🏽", "🇲🇽")) {
            System.out.printf("%-8s %6d %7d %9d %12d%n", s, s.length(),
                    s.codePointCount(0, s.length()), grafemas(s), s.getBytes(StandardCharsets.UTF_8).length);
        }

        // 3. Cortar por length puede partir un emoji a la mitad.
        String saludo = "Hola 👍";
        String cortado = saludo.substring(0, 6);
        System.out.println("substring(0, 6) de \"" + saludo + "\" termina en U+"
                + Integer.toHexString(cortado.charAt(5)).toUpperCase() + ", medio par sustituto");

        // 4. Mayúsculas dependen del idioma: en turco, "i" no se vuelve "I".
        System.out.println("\"ciudad\".toUpperCase(es): " + "ciudad".toUpperCase(Locale.forLanguageTag("es")));
        System.out.println("\"ciudad\".toUpperCase(tr): " + "ciudad".toUpperCase(Locale.forLanguageTag("tr")));
    }

    static long grafemas(String s) {
        return Pattern.compile("\\X").matcher(s).results().count(); // \X = un grafema extendido
    }
}
```

Salida:

```text
Se ven igual: José / José
equals: false
equals tras NFC: true
texto      length  puntos  grafemas  bytes UTF-8
año           3       3         3            4
José          4       4         4            5
José         5       5         4            6
👍            2       1         1            4
👍🏽          4       2         1            8
🇲🇽          4       2         1            8
substring(0, 6) de "Hola 👍" termina en U+D83D, medio par sustituto
"ciudad".toUpperCase(es): CIUDAD
"ciudad".toUpperCase(tr): CİUDAD
```

Los dos "José" se ven iguales, pero `equals` da `false` hasta normalizar ambos a NFC. La tabla muestra que ninguna medida sirve para todo: el "José" descompuesto tiene 5 de `length()` y 4 grafemas; "👍" mide 2 en `length()` y 1 punto de código; "👍🏽" (pulgar con tono de piel) y la bandera de México miden 4 en `length()`, 2 puntos de código y 1 grafema, y 8 bytes en UTF-8. Cortar "Hola 👍" en la posición 6 dejó la primera mitad de un par sustituto, que ya no es texto válido. Y la misma palabra en mayúsculas da resultados distintos en español y en turco.

## Referencias

- Oracle (s. f.). *Class Normalizer*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Normalizer.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20260913174103/https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Normalizer.html)). Descripción de la clase: formas compuesta y descompuesta de "Á", referencia al anexo 15 de Unicode y las cuatro formas.
- Oracle (s. f.). *Class String*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html> (consultado el 2026-12-21). Descripción de la clase: UTF-16, pares sustitutos e índices en unidades `char`; método `length()`.

Última revisión: 2026-12-21
