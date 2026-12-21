# Eventos de dominio

<!-- cspell:words javac manejador manejadores ocurrio println recalcula síncrona -->

> **Tipo de página:** explicación. Te ayuda a decidir cuándo modelar un cambio importante como un evento y cómo publicarlo sin acoplar el agregado a sus efectos; no es una guía de un bus de mensajes concreto.

## El problema

Confirmar un pedido tiene consecuencias: apartar los productos en inventario, mandar un correo al cliente, sumar puntos de lealtad. La primera versión pone todo dentro de `Pedido.confirmar()` o del servicio que lo llama, y cada consecuencia nueva obliga a abrir ese método. El agregado termina dependiendo del inventario, del correo y del programa de lealtad, y una prueba de "confirmar pedido" necesita simular los tres.

Peor: si el correo se manda y luego la transacción falla al guardar, el cliente recibe la confirmación de un pedido que no existe.

## La idea central

Un **evento de dominio** es un registro de algo que pasó en el dominio y que a otras partes del sistema les interesa. Fowler lo describe como capturar la memoria de algo interesante que afecta al dominio. La guía de Microsoft sobre microservicios con DDD lo define como algo que ocurrió en el dominio y de lo que otras partes del mismo dominio, dentro del proceso, deben enterarse para reaccionar.

El agregado no llama a quien reacciona: registra el hecho (`PedidoConfirmado`) y alguien más lo reparte a los manejadores interesados. Así el agregado solo sabe de sus propias reglas, y agregar una consecuencia nueva es agregar un manejador.

## Cómo se estructura

- **Nombre en pasado.** La guía de Microsoft lo pide porque el evento es algo que ya pasó: `PedidoConfirmado`, `PedidoEnviado`, no `ConfirmarPedido`.
- **Inmutable.** Un hecho ocurrido no cambia. Fowler señala que los datos de origen del evento deben ser inmutables; si hubo un error, se registra otro evento que lo corrige.
- **Con los datos que el receptor necesita**, para que no tenga que volver a consultar el agregado: el identificador, el cliente, el total y cuándo ocurrió.
- **Registrar ahora, publicar después.** La guía de Microsoft recomienda no despachar el evento en el momento en que el agregado lo produce, sino acumularlo en el agregado y despacharlo justo antes o justo después de confirmar la transacción.

Las dos opciones de cuándo despachar tienen consecuencias distintas, que la misma guía describe:

| Cuándo | Qué pasa | Costo |
| --- | --- | --- |
| Justo antes de confirmar | Los efectos de los manejadores entran en la misma transacción; si algo falla, se deshace todo | Una transacción más grande que toca varios agregados |
| Justo después de confirmar | Cada efecto corre en su propia transacción | Consistencia eventual y acciones de compensación si un efecto falla |

### Eventos de dominio y eventos de integración

La guía de Microsoft separa dos tipos. Los **eventos de dominio** viven dentro del proceso y del mismo dominio, y pueden manejarse de forma síncrona. Los **eventos de integración** propagan a otros servicios cambios que ya se guardaron, así que solo deben publicarse si la entidad se guardó con éxito, y siempre de forma asíncrona, a través de un bus o una cola. Un manejador de un evento de dominio puede ser quien publique el evento de integración. Para que esa publicación no se pierda entre el `commit` y el envío, existe el patrón [outbox](../sistemas-distribuidos/outbox-y-eventos.md).

## Cuándo no usarlo

- **Para una consecuencia única que es parte de la misma regla.** Si confirmar un pedido siempre recalcula su total y nada más, eso es código del agregado, no un evento.
- **Para ordenar algo a otro módulo.** "Apartar inventario" es una orden; "pedido confirmado" es un hecho. Si el emisor necesita saber que la acción ocurrió y su resultado, lo que corresponde es una llamada o un comando, no un evento.
- **En un CRUD sin reglas de negocio.** Los eventos agregan indirección: para saber qué pasa al confirmar, hay que buscar a todos los manejadores.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| El agregado no depende de quienes reaccionan a sus cambios | El flujo ya no se lee de corrido: hay que buscar los manejadores |
| Consecuencias nuevas sin tocar el código que ya funciona | Decidir y documentar en qué transacción corre cada manejador |
| Un vocabulario de hechos del negocio que también sirve para auditoría e integración | Manejar fallas de un manejador sin afectar a los demás |

## Confusiones frecuentes

- **"Un evento de dominio es un mensaje en Kafka."** No necesariamente. Puede repartirse en memoria, dentro de la misma transacción. Publicarlo a otros servicios es un evento de integración, con sus propias garantías.
- **"Si uso eventos, uso *event sourcing*."** Son ideas distintas. Aquí el estado se sigue guardando como siempre y los eventos son una notificación. En [*event sourcing*](../arquitectura/event-sourcing.md) los eventos son el estado.
- **"El manejador corre una sola vez."** La guía de Microsoft recuerda que un comando se procesa una vez, pero un evento puede procesarse cero o muchas veces. Los manejadores conviene escribirlos para tolerar duplicados, como explica [entrega de mensajes](../sistemas-distribuidos/entrega-de-mensajes-y-colas-de-fallidos.md).
- **"Publico el evento dentro del método del agregado y listo."** Si el guardado falla después, los manejadores ya actuaron sobre un cambio que no existe.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. `Pedido` registra sus eventos en una lista; el caso de uso los retira y los publica solo si el guardado terminó bien. El guardado se simula con una bandera que fuerza la falla.

```java
import java.time.Instant;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Consumer;

public class EventosDeDominio {

    // Los eventos son hechos ya ocurridos: nombre en pasado, inmutables.
    sealed interface EventoDeDominio permits PedidoConfirmado, PedidoCancelado {
        Instant ocurrioEn();
    }
    record PedidoConfirmado(long pedidoId, String cliente, long totalCentavos, Instant ocurrioEn) implements EventoDeDominio {}
    record PedidoCancelado(long pedidoId, String motivo, Instant ocurrioEn) implements EventoDeDominio {}

    // El agregado registra los eventos; no sabe quién los escucha.
    static class Pedido {
        private final long id;
        private final String cliente;
        private final long totalCentavos;
        private String estado = "BORRADOR";
        private final List<EventoDeDominio> pendientes = new ArrayList<>();

        Pedido(long id, String cliente, long totalCentavos) {
            this.id = id;
            this.cliente = cliente;
            this.totalCentavos = totalCentavos;
        }

        void confirmar() {
            if (!estado.equals("BORRADOR")) {
                throw new IllegalStateException("Solo se confirma un borrador");
            }
            estado = "CONFIRMADO";
            pendientes.add(new PedidoConfirmado(id, cliente, totalCentavos, Instant.now()));
        }

        void cancelar(String motivo) {
            if (!estado.equals("CONFIRMADO")) {
                throw new IllegalStateException("Solo se cancela un pedido confirmado");
            }
            estado = "CANCELADO";
            pendientes.add(new PedidoCancelado(id, motivo, Instant.now()));
        }

        List<EventoDeDominio> retirarEventos() {
            List<EventoDeDominio> copia = List.copyOf(pendientes);
            pendientes.clear();
            return copia;
        }
    }

    // Reparte cada evento a los manejadores registrados para su tipo.
    static class Despachador {
        private final Map<Class<?>, List<Consumer<EventoDeDominio>>> manejadores = new HashMap<>();

        <E extends EventoDeDominio> void suscribir(Class<E> tipo, Consumer<E> manejador) {
            manejadores.computeIfAbsent(tipo, t -> new ArrayList<>()).add(e -> manejador.accept(tipo.cast(e)));
        }

        void publicar(List<EventoDeDominio> eventos) {
            for (EventoDeDominio e : eventos) {
                manejadores.getOrDefault(e.getClass(), List.of()).forEach(m -> m.accept(e));
            }
        }
    }

    // Caso de uso: guarda el agregado y, solo si se guardó, publica sus eventos.
    static void ejecutar(String nombre, Pedido pedido, Runnable comando, boolean falloAlGuardar, Despachador despachador) {
        System.out.println("== " + nombre);
        try {
            comando.run();
            if (falloAlGuardar) {
                throw new IllegalStateException("la base rechazó la transacción");
            }
            System.out.println("  guardado");
            despachador.publicar(pedido.retirarEventos());
        } catch (IllegalStateException e) {
            pedido.retirarEventos(); // el cambio no se guardó: sus eventos tampoco existen
            System.out.println("  no se guardó (" + e.getMessage() + "); no se publica nada");
        }
    }

    public static void main(String[] args) {
        Despachador despachador = new Despachador();
        despachador.suscribir(PedidoConfirmado.class,
                e -> System.out.println("  inventario: apartar productos del pedido " + e.pedidoId()));
        despachador.suscribir(PedidoConfirmado.class,
                e -> System.out.println("  correo: avisar a " + e.cliente() + " del pedido " + e.pedidoId()));
        despachador.suscribir(PedidoCancelado.class,
                e -> System.out.println("  inventario: liberar productos del pedido " + e.pedidoId() + " (" + e.motivo() + ")"));

        Pedido p1 = new Pedido(81, "ana@example.com", 159_900);
        ejecutar("Confirmar pedido 81", p1, p1::confirmar, false, despachador);
        ejecutar("Cancelar pedido 81", p1, () -> p1.cancelar("cliente se arrepintió"), false, despachador);

        Pedido p2 = new Pedido(82, "luis@example.com", 49_500);
        ejecutar("Confirmar pedido 82 con falla al guardar", p2, p2::confirmar, true, despachador);
    }
}
```

Salida:

```text
== Confirmar pedido 81
  guardado
  inventario: apartar productos del pedido 81
  correo: avisar a ana@example.com del pedido 81
== Cancelar pedido 81
  guardado
  inventario: liberar productos del pedido 81 (cliente se arrepintió)
== Confirmar pedido 82 con falla al guardar
  no se guardó (la base rechazó la transacción); no se publica nada
```

`Pedido` no conoce ni al inventario ni al correo: cada uno se suscribió al tipo de evento que le interesa, y agregar un tercer manejador no toca el agregado. En el pedido 82 la confirmación sí cambió el estado en memoria y registró `PedidoConfirmado`, pero el guardado falló, así que los eventos se descartan y ningún manejador se entera. Este despacho corresponde a la opción "justo después de confirmar": si el correo fallara, el pedido ya estaría guardado y habría que reintentar el correo aparte.

## Referencias

- Fowler, M. (2005). *Domain Event*. <https://martinfowler.com/eaaDev/DomainEvent.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261123050451/https://martinfowler.com/eaaDev/DomainEvent.html)). Definición y por qué los datos de origen del evento son inmutables.
- Microsoft (s. f.). *Domain events: Design and implementation*. .NET Microservices: Architecture for Containerized .NET Applications. <https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/domain-events-design-implementation> (consultado el 2026-12-21). Secciones "What is a domain event?", "Domain events versus integration events", "Implement domain events" (nombre en pasado, inmutabilidad) y "The deferred approach to raise and dispatch events" (antes o después de confirmar).

Última revisión: 2026-12-21
