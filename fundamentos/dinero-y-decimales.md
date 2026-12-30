# Dinero y decimales

<!-- cspell:words codigo javac println -->

> **Tipo de página:** explicación. Te ayuda a representar importes sin perder centavos, a elegir cómo redondear y a repartir un monto sin que la suma cambie; no es asesoría contable ni fiscal.

## El problema

El carrito suma tres productos de $0.10, $0.20 y $0.30 y la comparación `total == 0.60` da `false`. El reporte mensual de comisiones difiere en unos centavos del estado de cuenta del banco, y nadie sabe en qué paso se fueron. Y cuando una cuenta de $100.00 se divide entre tres personas, cada una paga $33.33 y falta un centavo.

## La idea central

`double` y `float` guardan números en binario, y la mayoría de las fracciones decimales no tienen representación exacta en binario, igual que 1/3 no la tiene en decimal. La documentación de `BigDecimal` lo muestra: `new BigDecimal(0.1)` no vale 0.1, sino 0.1000000000000000055511151231257827021181583404541015625, porque recibe el `double` ya aproximado.

Para dinero hay dos opciones exactas:

- **Un tipo decimal**, como `BigDecimal` en Java o `decimal` en C#, que guarda el número en base 10 con una escala (cuántos decimales).
- **Enteros en la unidad mínima**, como centavos en un `long`: $159.90 es `15990`.

Lo que no se puede evitar es **redondear**: un IVA de 16 % sobre $2.345 da más decimales de los que la moneda permite. Lo que sí se decide es cuándo, con qué regla y quién se queda con el centavo que sobra.

## Cómo se estructura

### Reglas para `BigDecimal`

- **Créalo desde texto** (`new BigDecimal("0.10")`) o con `BigDecimal.valueOf(double)`, que la documentación indica que usa la representación en texto del `double`. Evita `new BigDecimal(double)`.
- **Compara con `compareTo`**, no con `equals`. La documentación aclara que `equals` considera también la escala, así que `2.0` y `2.00` no son iguales con `equals` y sí con `compareTo`.
- **Di siempre cómo redondear al dividir.** `divide` sin escala ni modo de redondeo lanza `ArithmeticException` si el resultado no tiene una expansión decimal finita, como 100 / 3.
- **Usa `RoundingMode`** con el modo que pida la regla de negocio. `HALF_UP` sube los .5 siempre; `HALF_EVEN` (redondeo bancario) los manda al par más cercano, lo que evita que la suma de muchos redondeos se desvíe hacia arriba.

### Decimales por moneda

No todas las monedas tienen dos decimales. Java lo expone con `Currency.getDefaultFractionDigits()`: el peso mexicano y el dólar tienen 2, el yen 0 y el dinar kuwaití 3. Un importe sin su moneda está incompleto; un objeto de valor `Dinero(monto, moneda)` lo evita, como sugiere [entidades y objetos de valor](../modelado-de-dominio/entidades-y-objetos-de-valor.md).

### Repartir sin perder centavos

Dividir y redondear cada parte por separado puede hacer que la suma no dé el total. La técnica habitual es trabajar en centavos: dividir con división entera, calcular el residuo y dar un centavo extra a tantas partes como indique el residuo. Así la suma siempre es exacta.

### En la base de datos

En PostgreSQL, `numeric(12, 2)` guarda el importe exacto. Los tipos `real` y `double precision` tienen el mismo problema que `double` en Java.

## Cuándo no usarlo

- **Cálculos científicos o estadísticos**, donde importa la velocidad y un error relativo pequeño es aceptable. Ahí `double` es la herramienta correcta.
- **Métricas internas aproximadas**, como un promedio de latencia, que nadie va a conciliar contra un banco.
- **`BigDecimal` con escalas sin control.** Multiplicar sin fijar la escala hace crecer los decimales; hay que decidir en qué paso se redondea al número de decimales de la moneda.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Importes exactos que concilian con el banco | `BigDecimal` es más lento y más verboso que `double` |
| Redondeo explícito, en el paso y con el modo que pide el negocio | Hay que decidir y documentar reglas de redondeo y de reparto |
| Monedas con su número correcto de decimales | Llevar la moneda junto con cada importe |

## Confusiones frecuentes

- **"Con dos decimales en el formato ya está."** `String.format("%.2f")` cambia cómo se muestra, no el valor. El error ya está en el número y se acumula al sumar.
- **"`BigDecimal` no redondea."** Redondea cuando se le pide o cuando el resultado no cabe; lo que no hace es redondear sin avisar.
- **"`equals` de `BigDecimal` compara el valor."** Compara valor y escala. Para "¿es el mismo monto?" se usa `compareTo`.
- **"El redondeo de toda la vida es el correcto."** Depende de la regla del negocio o de la autoridad fiscal. El ejemplo muestra que `HALF_UP` y `HALF_EVEN` dan totales distintos con los mismos datos.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.ArrayList;
import java.util.Currency;
import java.util.List;

public class Dinero {

    public static void main(String[] args) {
        // 1. double no representa 0.10 exacto.
        double suma = 0.10 + 0.20;
        System.out.println("0.10 + 0.20 con double:       " + suma);
        System.out.println("¿Es igual a 0.30?             " + (suma == 0.30));
        System.out.println("new BigDecimal(0.10):         " + new BigDecimal(0.10));
        System.out.println("\"0.10\" + \"0.20\" con BigDecimal: " + new BigDecimal("0.10").add(new BigDecimal("0.20")));

        // 2. Cada moneda tiene sus decimales.
        for (String codigo : List.of("MXN", "USD", "JPY", "KWD")) {
            System.out.printf("Decimales de %s: %d%n", codigo, Currency.getInstance(codigo).getDefaultFractionDigits());
        }

        // 3. Redondeo: HALF_UP sube siempre los .5; HALF_EVEN los reparte.
        BigDecimal[] importes = {new BigDecimal("2.345"), new BigDecimal("2.355"), new BigDecimal("2.365"), new BigDecimal("2.375")};
        BigDecimal sumaArriba = BigDecimal.ZERO;
        BigDecimal sumaPar = BigDecimal.ZERO;
        BigDecimal sumaExacta = BigDecimal.ZERO;
        for (BigDecimal i : importes) {
            sumaArriba = sumaArriba.add(i.setScale(2, RoundingMode.HALF_UP));
            sumaPar = sumaPar.add(i.setScale(2, RoundingMode.HALF_EVEN));
            sumaExacta = sumaExacta.add(i);
        }
        System.out.printf("Suma exacta %s, con HALF_UP %s, con HALF_EVEN %s%n", sumaExacta, sumaArriba, sumaPar);

        // 4. Dividir $100.00 entre 3 sin perder ni inventar centavos.
        System.out.println("100.00 / 3 redondeado a cada parte: " + partesIngenuas(new BigDecimal("100.00"), 3));
        System.out.println("100.00 / 3 repartiendo el residuo:  " + repartir(new BigDecimal("100.00"), 3));

        // 5. Dividir sin decir cómo redondear falla si el resultado no termina.
        try {
            new BigDecimal("100.00").divide(new BigDecimal("3"));
        } catch (ArithmeticException e) {
            System.out.println("divide sin escala: " + e.getMessage());
        }
    }

    static List<BigDecimal> partesIngenuas(BigDecimal total, int partes) {
        BigDecimal parte = total.divide(BigDecimal.valueOf(partes), 2, RoundingMode.HALF_EVEN);
        List<BigDecimal> lista = new ArrayList<>();
        for (int i = 0; i < partes; i++) lista.add(parte);
        return lista; // suma 99.99
    }

    static List<BigDecimal> repartir(BigDecimal total, int partes) {
        long centavos = total.movePointRight(2).longValueExact();
        long base = centavos / partes;
        long sobrante = centavos % partes;
        List<BigDecimal> lista = new ArrayList<>();
        for (int i = 0; i < partes; i++) {
            long esta = base + (i < sobrante ? 1 : 0); // los primeros reciben un centavo más
            lista.add(BigDecimal.valueOf(esta, 2));
        }
        return lista;
    }
}
```

Salida:

```text
0.10 + 0.20 con double:       0.30000000000000004
¿Es igual a 0.30?             false
new BigDecimal(0.10):         0.1000000000000000055511151231257827021181583404541015625
"0.10" + "0.20" con BigDecimal: 0.30
Decimales de MXN: 2
Decimales de USD: 2
Decimales de JPY: 0
Decimales de KWD: 3
Suma exacta 9.440, con HALF_UP 9.46, con HALF_EVEN 9.44
100.00 / 3 redondeado a cada parte: [33.33, 33.33, 33.33]
100.00 / 3 repartiendo el residuo:  [33.34, 33.33, 33.33]
divide sin escala: Non-terminating decimal expansion; no exact representable decimal result.
```

La suma con `double` da 0.30000000000000004 y no es igual a 0.30; con `BigDecimal` creado desde texto es exacta. Los cuatro importes terminados en 5 suman 9.440: redondeados uno por uno con `HALF_UP` suman 9.46, dos centavos de más, y con `HALF_EVEN` suman 9.44, porque dos suben y dos bajan. Dividir 100.00 entre 3 redondeando cada parte suma 99.99; repartiendo el residuo en centavos, la primera parte lleva 33.34 y la suma es 100.00. Dividir sin escala ni modo de redondeo lanzó la excepción que describe la documentación.

## Referencias

- Oracle (s. f.). *Class BigDecimal*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261212131653/https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/math/BigDecimal.html)). Descripción de la clase (`equals` frente a `compareTo`); constructor `BigDecimal(double)` y método `valueOf(double)`; método `divide(BigDecimal)` y su excepción.

Última revisión: 2026-12-21
