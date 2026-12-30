# *Event sourcing*

<!-- cspell:words Almacen Manejadores Migrarlos Rehidratar almacen cifrarlos deserializan idempotentes javac println reintenta releida upcasting -->

> **Tipo de página:** explicación. Te ayuda a entender qué significa guardar el estado como una secuencia de eventos y cuándo compensa; no es un tutorial de una base de eventos concreta.

## El problema

La tabla `cuentas` tiene una columna `saldo`. Un cliente reclama que su saldo del día 12 no cuadra con su estado de cuenta, y lo único que la base sabe es el saldo de hoy. Para responder hay que reconstruir la historia a partir de *logs*, si existen. Además, dos procesos que leen el saldo y lo sobrescriben al mismo tiempo pueden perder un retiro sin que quede rastro.

El modelo habitual, que guarda solo el último estado, pierde la historia de cómo se llegó ahí, y la guía de patrones de Azure lo señala justo así: un sistema CRUD que solo guarda el estado más reciente pierde la historia de los datos si no tiene un mecanismo de auditoría aparte.

## La idea central

Fowler define el patrón así: ***event sourcing*** asegura que todos los cambios al estado de la aplicación se guarden como una secuencia de eventos. En lugar de actualizar el saldo, se anexan hechos: `CuentaAbierta`, `Depositado(500)`, `Retirado(120)`. El estado actual no se guarda como fuente de verdad: se calcula reproduciendo los eventos.

Eso da tres capacidades que Fowler enumera: **reconstruir** el estado completo desde cero, **consultar el pasado** reproduciendo los eventos hasta una fecha, y **corregir** revirtiendo un evento equivocado y reproduciendo los siguientes.

## Cómo se estructura

```mermaid
flowchart LR
    C[Comando: retirar 600] --> A[Cuenta reconstruida desde sus eventos]
    A -->|valida la regla| E[Evento Retirado]
    E --> S[(Almacén de eventos, solo anexar)]
    S --> P1[Proyección: saldo actual]
    S --> P2[Proyección: movimientos por mes]
```

- **Almacén solo de anexar.** La guía de Azure lo describe como el sistema de registro: cada entidad tiene su flujo de eventos y los eventos guardados no se modifican.
- **Rehidratar.** Para atender un comando, se leen los eventos del flujo y se aplican en orden para obtener el estado. Las reglas se validan contra ese estado antes de emitir el evento nuevo.
- **Concurrencia optimista.** Cada flujo tiene una versión (el número de eventos). Al anexar, se dice qué versión se leyó; si alguien anexó antes, el almacén rechaza y el proceso relee y reintenta. Es la misma idea de [concurrencia optimista](../datos/concurrencia-optimista-y-pesimista.md), aplicada al flujo.
- **Proyecciones.** Las consultas no leen el almacén de eventos: leen vistas materializadas, construidas a partir de los eventos y optimizadas para cada consulta. Por eso el patrón suele ir junto con [CQRS](cqrs.md).
- ***Snapshots*.** Si un flujo tiene miles de eventos, se guarda cada tanto una foto del estado y se reproducen solo los eventos posteriores. Azure aclara que son una optimización, no un reemplazo del flujo.

### Lo que la guía de Azure pide considerar

- **Diseñar eventos que capturen la intención.** "Se reservaron dos asientos" dice más que "quedan 42 asientos".
- **Versionar los eventos.** Como el almacén es permanente, los eventos viejos no se reescriben: se deserializan con tolerancia, se versionan o se transforman al leerlos (*upcasting*). Migrarlos en el lugar es el último recurso porque rompe la auditoría.
- **Aceptar consistencia eventual** en las proyecciones: una vista puede ir unos instantes detrás del almacén.
- **Manejadores idempotentes**, porque la entrega suele ser al menos una vez.
- **Datos personales.** Un almacén que nunca borra choca con el derecho a ser olvidado; la guía sugiere guardar esos datos fuera de los eventos o cifrarlos con una clave que se pueda destruir.

Fowler agrega un cuidado al reproducir: si procesar un evento llama a un sistema externo (mandar un correo, cobrar), reproducirlo repetiría la llamada. Propone envolver esos sistemas en una pasarela que se desactive durante la reproducción.

## Cuándo no usarlo

La guía de Azure es directa: para la mayoría de los sistemas, y para la mayoría de las partes de un sistema, la gestión de datos tradicional basta. En concreto, desaconseja el patrón para:

- Un CRUD sin necesidades de auditoría ni de reproducir la historia.
- Un prototipo, un MVP o un sistema de vida corta.
- Casos donde las vistas tienen que estar al día con cada escritura, sin retraso.
- Datos de referencia que casi no cambian, como un catálogo.
- Un equipo sin experiencia en arquitecturas orientadas a eventos.

Recomienda aplicarlo de forma selectiva, por ejemplo al libro mayor de pagos, y dejar el resto en CRUD.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Historia completa y auditable de cada cambio | Consultas: no hay SQL sobre el estado, hay que construir proyecciones |
| Estado en cualquier fecha pasada | Versionar eventos que no se pueden reescribir |
| Vistas nuevas construidas con eventos que ya existen | Consistencia eventual entre escritura y lectura |
| Conflictos de escritura detectados por versión del flujo | Más piezas: almacén, proyecciones, *snapshots* y reproducción |

## Confusiones frecuentes

- ***"Event sourcing* es lo mismo que publicar eventos."** Publicar [eventos de dominio](../modelado-de-dominio/eventos-de-dominio.md) es notificar un cambio que se guardó de la forma habitual. En *event sourcing*, los eventos son lo que se guarda.
- **"CQRS y *event sourcing* van siempre juntos."** Suelen combinarse, pero la página de [CQRS](cqrs.md) explica que CQRS no exige *event sourcing*. Al revés, sin proyecciones separadas las consultas se vuelven difíciles.
- **"Es un *log* de auditoría."** Un *log* de auditoría acompaña al estado. Aquí el estado sale de los eventos: si un evento falta, el estado está mal.
- **"Si me equivoco, edito el evento."** Se agrega un evento que corrige. Editar el pasado rompe la historia que justificaba el patrón.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. Una cuenta se guarda como flujo de eventos en un almacén en memoria con concurrencia optimista; el ejemplo calcula el saldo actual, el saldo en una fecha pasada, muestra un conflicto entre dos retiros y construye una proyección.

```java
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class EventSourcing {

    sealed interface Evento permits CuentaAbierta, Depositado, Retirado {
        LocalDate fecha();
    }
    record CuentaAbierta(String titular, LocalDate fecha) implements Evento {}
    record Depositado(long centavos, LocalDate fecha) implements Evento {}
    record Retirado(long centavos, LocalDate fecha) implements Evento {}

    // Almacén solo de anexar: cada cuenta es un flujo de eventos con su versión.
    static class AlmacenDeEventos {
        private final Map<String, List<Evento>> flujos = new HashMap<>();

        List<Evento> leer(String id) {
            return List.copyOf(flujos.getOrDefault(id, List.of()));
        }

        // Concurrencia optimista: rechaza si alguien anexó desde que se leyó.
        void anexar(String id, int versionEsperada, List<Evento> nuevos) {
            List<Evento> flujo = flujos.computeIfAbsent(id, k -> new ArrayList<>());
            if (flujo.size() != versionEsperada) {
                throw new IllegalStateException("conflicto: se esperaba la versión " + versionEsperada
                        + " y el flujo va en la " + flujo.size());
            }
            flujo.addAll(nuevos);
        }
    }

    // El estado se deriva de los eventos; las reglas se validan antes de emitir uno nuevo.
    static class Cuenta {
        String titular;
        long saldo;
        int version;

        static Cuenta reconstruir(List<Evento> eventos) {
            Cuenta c = new Cuenta();
            eventos.forEach(c::aplicar);
            return c;
        }

        void aplicar(Evento e) {
            switch (e) {
                case CuentaAbierta a -> titular = a.titular();
                case Depositado d -> saldo += d.centavos();
                case Retirado r -> saldo -= r.centavos();
            }
            version++;
        }

        Retirado retirar(long centavos, LocalDate fecha) {
            if (centavos > saldo) {
                throw new IllegalArgumentException("saldo insuficiente: hay " + saldo + " y se piden " + centavos);
            }
            return new Retirado(centavos, fecha);
        }
    }

    public static void main(String[] args) {
        AlmacenDeEventos almacen = new AlmacenDeEventos();
        String id = "cuenta-7";
        almacen.anexar(id, 0, List.of(
                new CuentaAbierta("Ana", LocalDate.of(2026, 12, 1)),
                new Depositado(500_00, LocalDate.of(2026, 12, 2)),
                new Retirado(120_00, LocalDate.of(2026, 12, 10)),
                new Depositado(300_00, LocalDate.of(2026, 12, 15))));

        // 1. Estado actual: se reproducen todos los eventos.
        Cuenta actual = Cuenta.reconstruir(almacen.leer(id));
        System.out.printf("Saldo actual de %s: %d centavos (versión %d)%n", actual.titular, actual.saldo, actual.version);

        // 2. Consulta temporal: se reproducen solo los eventos hasta una fecha.
        LocalDate corte = LocalDate.of(2026, 12, 12);
        Cuenta alCorte = Cuenta.reconstruir(almacen.leer(id).stream().filter(e -> !e.fecha().isAfter(corte)).toList());
        System.out.printf("Saldo al %s: %d centavos%n", corte, alCorte.saldo);

        // 3. Dos procesos leen la misma versión e intentan retirar.
        Cuenta vistaA = Cuenta.reconstruir(almacen.leer(id));
        Cuenta vistaB = Cuenta.reconstruir(almacen.leer(id));
        almacen.anexar(id, vistaA.version, List.of(vistaA.retirar(600_00, LocalDate.of(2026, 12, 20))));
        System.out.println("Retiro de A anexado");
        try {
            almacen.anexar(id, vistaB.version, List.of(vistaB.retirar(600_00, LocalDate.of(2026, 12, 20))));
        } catch (IllegalStateException e) {
            System.out.println("Retiro de B rechazado: " + e.getMessage());
            Cuenta releida = Cuenta.reconstruir(almacen.leer(id));
            try {
                releida.retirar(600_00, LocalDate.of(2026, 12, 20));
            } catch (IllegalArgumentException regla) {
                System.out.println("Al releer y reintentar: " + regla.getMessage());
            }
        }

        // 4. Proyección: una vista de lectura distinta, construida con los mismos eventos.
        Map<String, Long> movimientosPorMes = new HashMap<>();
        for (Evento e : almacen.leer(id)) {
            if (e instanceof Depositado || e instanceof Retirado) {
                movimientosPorMes.merge(e.fecha().getYear() + "-" + e.fecha().getMonthValue(), 1L, Long::sum);
            }
        }
        System.out.println("Movimientos por mes: " + movimientosPorMes);
        System.out.println("Eventos guardados: " + almacen.leer(id).size());
    }
}
```

Salida:

```text
Saldo actual de Ana: 68000 centavos (versión 4)
Saldo al 2026-12-12: 38000 centavos
Retiro de A anexado
Retiro de B rechazado: conflicto: se esperaba la versión 4 y el flujo va en la 5
Al releer y reintentar: saldo insuficiente: hay 8000 y se piden 60000
Movimientos por mes: {2026-12=4}
Eventos guardados: 5
```

El saldo de 680.00 no está guardado en ninguna parte: sale de reproducir cuatro eventos. El saldo al día 12 (380.00) se obtiene con los mismos eventos, filtrados por fecha, sin tablas de historial. Los dos procesos leyeron la versión 4 y quisieron retirar 600.00; el primero anexó y dejó el flujo en la versión 5, así que el segundo fue rechazado. Al releer, la regla de saldo ve los 80.00 que quedan y rechaza el retiro, que es lo que una actualización ciega de la columna `saldo` no habría detectado.

## Referencias

- Fowler, M. (2005). *Event Sourcing*. <https://martinfowler.com/eaaDev/EventSourcing.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219134155/https://martinfowler.com/eaaDev/EventSourcing.html)). Definición; reconstrucción completa, consulta temporal y reproducción; interacción con sistemas externos durante la reproducción.
- Microsoft (s. f.). *Event Sourcing pattern*. Azure Architecture Center. <https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261221150741/https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)). Secciones "Context and problem", "Solution", "Issues and considerations" (versionado, *snapshots*, idempotencia, concurrencia, datos personales) y "When to use this pattern".

Última revisión: 2026-12-21
