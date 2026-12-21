# Fechas y zonas horarias

<!-- cspell:words CDMX Despues Pásale anio cdmx javac println timestamptz -->

> **Tipo de página:** explicación. Te ayuda a distinguir un instante de una fecha y hora local, a guardar y mostrar fechas sin perder información y a reconocer los casos donde el horario de verano rompe los cálculos; no es una referencia completa de `java.time`.

## El problema

Un cliente en Mérida paga a las 20:30 del 20 de diciembre. El servidor está en Virginia, la base guarda `2026-12-21 02:30` sin zona, y el reporte de ventas "del día 20" no incluye el pago. Otro día, una tarea programada para "todos los días a las 02:30" en Nueva York no corre el 8 de marzo, y otra programada a la 01:30 corre dos veces el 1 de noviembre. Y una suscripción que vence "en 24 horas" vence una hora antes de lo que el cliente esperaba.

## La idea central

Hay que separar dos ideas que el código suele mezclar:

- Un **instante** es un punto en la línea del tiempo, igual en todo el mundo: `2026-12-21T02:30:00Z`. En Java es `Instant`.
- Una **fecha y hora local** es lo que marca un reloj de pared en algún lugar: "20 de diciembre a las 20:30". Sin saber dónde, no corresponde a un instante. En Java es `LocalDateTime`.

Lo que une a las dos es una **zona horaria** (`America/Mexico_City`): un conjunto de reglas que dice qué desfase respecto a UTC tiene cada instante en ese lugar. Esas reglas cambian por decisiones de gobierno, y la base de datos de zonas horarias de IANA, que usan Java y los sistemas operativos, registra la historia de la hora local de muchos lugares del mundo.

## Cómo se estructura

| Tipo de `java.time` | Qué representa | Úsalo para |
| --- | --- | --- |
| `Instant` | Un instante, en UTC | Cuándo ocurrió algo: un pago, un evento, una marca de auditoría |
| `LocalDate` | Una fecha sin hora ni zona | Cumpleaños, fechas de vencimiento por día |
| `LocalDateTime` | Fecha y hora de reloj, sin zona | Una cita futura junto con su zona, o un dato que no es un instante |
| `ZonedDateTime` | Fecha y hora con zona y sus reglas | Calcular en el calendario de un lugar ("mañana a las 9 en CDMX") |
| `OffsetDateTime` | Fecha y hora con un desfase fijo | Intercambiar un instante con su desfase, por ejemplo en una API |

### Huecos y traslapes

La documentación de `ZonedDateTime` describe los dos casos que produce el horario de verano:

- **Hueco**: cuando el reloj se adelanta, hay horas locales que no existen. Si se pide una hora dentro del hueco, Java la corre hacia adelante tanto como dura el hueco.
- **Traslape**: cuando el reloj se atrasa, hay horas locales que ocurren dos veces. Java conserva el desfase anterior si lo hay y, si no, usa el más temprano; `withLaterOffsetAtOverlap()` elige el segundo.

### Reglas prácticas

- **Guarda instantes** para lo que ocurrió, en UTC (`timestamptz` en PostgreSQL), y convierte a la zona del usuario solo al mostrar.
- **Guarda la zona, no el desfase**, para lo que va a ocurrir en un lugar: "la reunión es a las 10 en `America/Mexico_City`". El desfase de esa fecha futura puede cambiar si cambian las reglas.
- **"Mañana a la misma hora" no es "dentro de 24 horas"**: `plusDays(1)` respeta el reloj local; `plus(Duration.ofHours(24))` respeta el tiempo transcurrido. Elige según lo que signifique para el negocio.
- **No uses el reloj del servidor como zona.** Pásale la zona al código de forma explícita.

## Cuándo no usarlo

- **Fechas que no son instantes.** Una fecha de nacimiento es un `LocalDate`: convertirla a instante en UTC y de vuelta puede correrla un día.
- **Instantes para tareas de calendario.** "Todos los lunes a las 9" no es una lista de instantes calculados hoy; si las reglas de la zona cambian, los instantes guardados quedan mal. Guarda la regla y la zona.
- **Desfases fijos (`-06:00`) como si fueran zonas.** Un desfase no sabe del horario de verano ni de cambios de reglas.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Reportes y comparaciones correctos sin importar dónde corre el servidor | Hay que decidir, para cada dato, si es instante, fecha local o regla de calendario |
| Cálculos de calendario que respetan el horario de verano | Más tipos que `Date` o un `String` |
| Fechas futuras que siguen siendo correctas si cambian las reglas | Mantener actualizados los datos de zonas horarias de la JVM y del sistema |

## Confusiones frecuentes

- **"Guardo todo en hora de México y listo."** Funciona hasta que hay usuarios en otra zona o cambian las reglas, y las reglas sí cambian: el ejemplo muestra que CDMX tuvo desfase de -05:00 en julio de 2022 y de -06:00 en julio de 2023.
- **"Un día tiene 24 horas."** El día del cambio de horario tiene 23 o 25 en las zonas con horario de verano.
- **"`-06:00` y `America/Mexico_City` son lo mismo."** Hoy coinciden; no coincidían en el verano de 2022 y no hay garantía de que coincidan en el futuro.
- **"El formato ISO 8601 resuelve las zonas."** El formato puede llevar un desfase, pero no el nombre de la zona ni sus reglas.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. Los resultados dependen de los datos de zonas horarias que trae esa JDK.

```java
import java.time.Duration;
import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;

public class Fechas {

    public static void main(String[] args) {
        ZoneId cdmx = ZoneId.of("America/Mexico_City");
        ZoneId nuevaYork = ZoneId.of("America/New_York");

        // 1. Las reglas cambian: México dejó el horario de verano después de 2022.
        for (int anio : new int[] {2022, 2023}) {
            ZonedDateTime julio = ZonedDateTime.of(LocalDateTime.of(anio, 7, 1, 12, 0), cdmx);
            System.out.printf("1 de julio de %d al mediodía en CDMX: desfase %s%n", anio, julio.getOffset());
        }

        // 2. Hueco: en Nueva York, el 8 de marzo de 2026 las 02:30 no existen.
        ZonedDateTime hueco = ZonedDateTime.of(LocalDateTime.of(2026, 3, 8, 2, 30), nuevaYork);
        System.out.println("02:30 del 8 de marzo en Nueva York se vuelve: " + hueco);

        // 3. Traslape: el 1 de noviembre de 2026 las 01:30 ocurren dos veces.
        ZonedDateTime traslape = ZonedDateTime.of(LocalDateTime.of(2026, 11, 1, 1, 30), nuevaYork);
        System.out.println("01:30 del 1 de noviembre (primera vez): " + traslape);
        System.out.println("01:30 del 1 de noviembre (segunda vez): " + traslape.withLaterOffsetAtOverlap());

        // 4. "Un día después" no siempre son 24 horas.
        ZonedDateTime antes = ZonedDateTime.of(LocalDate.of(2026, 3, 7), LocalTime.of(9, 0), nuevaYork);
        ZonedDateTime diaDespues = antes.plusDays(1);
        System.out.printf("De %s a %s: %d horas%n", antes.toLocalDateTime(), diaDespues.toLocalDateTime(),
                Duration.between(antes, diaDespues).toHours());

        // 5. Se guarda el instante; se muestra en la zona de quien lo lee.
        Instant pago = Instant.parse("2026-12-21T02:30:00Z");
        DateTimeFormatter formato = DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm xxx");
        System.out.println("Pago guardado como " + pago);
        System.out.println("  visto en CDMX:       " + pago.atZone(cdmx).format(formato));
        System.out.println("  visto en Nueva York: " + pago.atZone(nuevaYork).format(formato));
        System.out.println("  fecha local en CDMX: " + pago.atZone(cdmx).toLocalDate() + " (no es el 21)");
    }
}
```

Salida:

```text
1 de julio de 2022 al mediodía en CDMX: desfase -05:00
1 de julio de 2023 al mediodía en CDMX: desfase -06:00
02:30 del 8 de marzo en Nueva York se vuelve: 2026-03-08T03:30-04:00[America/New_York]
01:30 del 1 de noviembre (primera vez): 2026-11-01T01:30-04:00[America/New_York]
01:30 del 1 de noviembre (segunda vez): 2026-11-01T01:30-05:00[America/New_York]
De 2026-03-07T09:00 a 2026-03-08T09:00: 23 horas
Pago guardado como 2026-12-21T02:30:00Z
  visto en CDMX:       2026-12-20 20:30 -06:00
  visto en Nueva York: 2026-12-20 21:30 -05:00
  fecha local en CDMX: 2026-12-20 (no es el 21)
```

El mismo mediodía de julio tuvo desfases distintos en CDMX en 2022 y en 2023, porque México dejó de aplicar el horario de verano después de 2022 y los datos de zonas horarias de la JDK lo reflejan. En Nueva York, las 02:30 del 8 de marzo no existen y Java las convirtió en 03:30; las 01:30 del 1 de noviembre existen dos veces, con -04:00 y con -05:00. El día del cambio, "un día después" fueron 23 horas. Y el pago guardado como instante a las 02:30 UTC del 21 cae el 20 en CDMX: un reporte que agrupe por la fecha en UTC lo pondría en el día equivocado.

## Referencias

- Internet Assigned Numbers Authority (s. f.). *Time Zone Database*. <https://www.iana.org/time-zones> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219041349/https://www.iana.org/time-zones)). Qué contiene la base de datos de zonas horarias.
- Oracle (s. f.). *Class ZonedDateTime*. Java SE 21 API. <https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/ZonedDateTime.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261012234916/https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/ZonedDateTime.html)). Descripción de la clase: huecos, traslapes, estrategia para cada uno, y métodos `withEarlierOffsetAtOverlap` y `withLaterOffsetAtOverlap`.

Última revisión: 2026-12-21
