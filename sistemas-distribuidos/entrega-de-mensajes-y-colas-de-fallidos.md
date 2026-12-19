# Entrega de mensajes y colas de mensajes fallidos

<!-- cspell:words Woolf Hohpe DLQ DLX nack requeue reencolado reentrega reentregas reentregado redrive maxReceiveCount ReceiveCount Confluent RabbitMQ quorum offset offsets broker brokers venenoso venenosos idempotente idempotentes idempotencia javac Consumidor Fallidos MensajeFallido colaDeFallidos fallosTransitorios procesados intentos ultimoError MAX ENTREGAS cinco println espaciarlos reintenta reencolan -->

> **Tipo de página:** explicación. Te ayuda a entender qué garantiza realmente un sistema de mensajería al entregar un mensaje y qué hacer con los que no se pueden procesar; no es una guía de un *broker* concreto.

## El problema

Un servicio de inventario consume mensajes `PedidoCreado` de una cola y reserva stock por cada uno. Tres cosas pasan tarde o temprano:

- El consumidor reserva el stock, pero se cae antes de avisar al *broker* que terminó. El *broker* entrega el mensaje otra vez y el stock se reserva dos veces.
- El servicio del que depende el consumidor no responde durante un minuto. El mensaje falla, pero en un minuto funcionaría.
- Un mensaje trae una cantidad que no es un número. Falla siempre, el *broker* lo entrega una y otra vez y, si la cola respeta el orden, los mensajes que vienen detrás se quedan esperando.

Los tres casos tienen la misma raíz: el *broker* no sabe si el consumidor procesó el mensaje hasta que este se lo confirma, y entre procesar y confirmar puede pasar cualquier cosa.

## La idea central

Hay tres **semánticas de entrega**, que la documentación de Kafka de Confluent define así:

- ***At most once* (como máximo una vez):** el mensaje se entrega una vez; si algo falla, puede perderse y no se reentrega.
- ***At least once* (al menos una vez):** el mensaje se entrega una o más veces; nunca se pierde, pero puede llegar repetido.
- ***Exactly once* (exactamente una vez):** se entrega una sola vez aunque falle una parte del sistema.

Qué semántica obtienes depende de **cuándo confirma el consumidor**. Si confirma (en Kafka, guarda su *offset*) antes de procesar y se cae a mitad de camino, el mensaje no se procesa: *at most once*. Si procesa y después confirma, el proceso que lo reemplaza puede procesar de nuevo algunos mensajes: *at least once*. La mayoría de los sistemas eligen *at least once*, porque perder un pedido suele ser peor que recibirlo dos veces, y absorben los duplicados con un **consumidor idempotente** que guarda los identificadores de los mensajes ya procesados.

Para los mensajes que no se pueden procesar está el patrón ***Dead Letter Channel*** del libro *Enterprise Integration Patterns*: cuando el sistema determina que no puede o no debe entregar un mensaje, lo mueve a un canal aparte. En la práctica es una **cola de mensajes fallidos** (*dead letter queue*, DLQ) donde el mensaje queda guardado para revisarlo, corregirlo y reenviarlo, en vez de bloquear la cola o perderse.

## Cómo se estructura

```mermaid
flowchart LR
    Q[Cola principal] -->|entrega| C[Consumidor]
    C -->|procesado| A[Confirma: el broker lo borra]
    C -->|ya visto| A
    C -->|error transitorio, quedan intentos| Q
    C -->|error permanente o intentos agotados| D[Cola de mensajes fallidos]
    D -->|tras corregir la causa| Q
```

Las piezas del diseño:

1. **Contar las entregas.** El *broker* lleva la cuenta: en Amazon SQS, la política de *redrive* fija `maxReceiveCount`, el número de veces que un consumidor puede recibir un mensaje antes de que pase a la DLQ; en RabbitMQ, las colas *quorum* tienen un `delivery-limit` con el mismo efecto.
2. **Separar errores transitorios de permanentes.** Un servicio caído merece otro intento; un mensaje mal formado fallará igual en cada intento, así que conviene mandarlo directo a la DLQ en vez de gastar los reintentos.
3. **Guardar por qué falló.** Un mensaje en la DLQ sin el error y el número de intentos obliga a reproducir el fallo a ciegas. RabbitMQ agrega a cada mensaje desviado la cabecera `x-death`, con el historial ordenado del más reciente al más antiguo.
4. **Vigilar la DLQ.** Un mensaje en la DLQ es un pedido que no se completó. Una alerta cuando la DLQ deja de estar vacía, como las de [SLOs y alertas](../operaciones/slos-y-alertas.md), evita descubrirlo semanas después.
5. **Tener una forma de reenviar.** Una vez corregida la causa, los mensajes vuelven a la cola principal; SQS lo llama *dead-letter queue redrive*.

En RabbitMQ, un mensaje se desvía a la *dead letter exchange* (DLX) cuando el consumidor lo rechaza con `basic.reject` o `basic.nack` y `requeue` en `false`, cuando expira su TTL, cuando la cola supera su límite de longitud o cuando una cola *quorum* lo devuelve más veces que su `delivery-limit`. La DLX se configura de preferencia con una política, no con argumentos fijos al declarar la cola, porque la política se puede cambiar después.

Esta página trata el lado del consumidor. Que el mensaje llegue a la cola sin perderse cuando el productor también escribe en su base de datos es el problema que resuelve el [*outbox*](outbox-y-eventos.md), y la tabla de mensajes procesados del consumidor idempotente se explica ahí mismo.

## Cuándo no usarlo

- **Si el orden de los mensajes es parte de su significado.** La guía de SQS desaconseja la DLQ con colas FIFO cuando no quieres romper el orden exacto: sacar un mensaje intermedio hace que los siguientes se procesen sin él. Ahí suele ser mejor detener el consumo y avisar.
- **Como reemplazo de los reintentos.** Con `maxReceiveCount` en 1, un solo fallo pasajero manda el mensaje a la DLQ; la misma guía de SQS pide un valor lo bastante alto para permitir reintentos suficientes.
- **Si nadie la va a revisar.** Una DLQ sin alerta ni dueño es una forma lenta de perder mensajes.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Un mensaje defectuoso no bloquea a los demás | Hay que vigilar, revisar y reenviar los mensajes desviados |
| Ningún mensaje se pierde en silencio | Un flujo más que operar: alertas, permisos y retención de la DLQ |
| *At least once* con duplicados controlados | Cada consumidor debe ser idempotente |

## Confusiones frecuentes

- **"Mi *broker* da *exactly once*, así que no necesito idempotencia."** Confluent acota la garantía: Kafka da *exactly once* en Kafka Streams y entre *topics* de Kafka con productores y consumidores transaccionales. En cuanto el consumidor escribe en otra base de datos o llama a otra API, vuelves a *at least once* y la idempotencia es tu responsabilidad.
- **"Reintentar diez veces seguidas resuelve los errores transitorios."** Si el servicio de inventario está caído, diez intentos en un segundo fallan los diez. Los reintentos necesitan espera entre ellos; [*timeouts*, reintentos y *circuit breaker*](timeouts-reintentos-y-circuit-breaker.md) explica cómo espaciarlos.
- **"La DLQ es un basurero."** El *Dead Letter Channel* existe para que el mensaje se pueda revisar y recuperar. Si los mensajes de la DLQ se borran sin mirarlos, no hacía falta guardarlos.
- **"Si el mensaje va a la DLQ, tengo tiempo infinito para revisarlo."** En las colas estándar de SQS, el mensaje conserva la marca de tiempo de cuando entró a la cola original, así que puede expirar antes de lo que crees. AWS recomienda dar a la DLQ un periodo de retención más largo que el de la cola original.

## Ejemplo

Simulación en Java 21, sin *broker* ni *framework*, de un consumidor *at least once* con límite de entregas, separación entre errores transitorios y permanentes, y descarte de duplicados. La cola y el contador de entregas hacen lo que haría el *broker*. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado.

```java
import java.util.ArrayDeque;
import java.util.ArrayList;
import java.util.Deque;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Map;
import java.util.Set;

public class ConsumidorConColaDeFallidos {

    record Mensaje(String id, String cuerpo) {}

    record MensajeFallido(Mensaje mensaje, int intentos, String ultimoError) {}

    static final int MAX_ENTREGAS = 3;

    // La cola y el contador de entregas imitan lo que hace el broker.
    static final Deque<Mensaje> cola = new ArrayDeque<>();
    static final Map<String, Integer> entregas = new HashMap<>();
    static final List<MensajeFallido> colaDeFallidos = new ArrayList<>();

    // Lado del consumidor: ids ya procesados (en producción, una tabla con clave única).
    static final Set<String> procesados = new HashSet<>();
    static final Map<String, Integer> fallosTransitorios = new HashMap<>(Map.of("m2", 1, "m4", 99));

    static void procesar(Mensaje m) {
        int pendientes = fallosTransitorios.getOrDefault(m.id(), 0);
        if (pendientes > 0) {
            fallosTransitorios.put(m.id(), pendientes - 1);
            throw new IllegalStateException("servicio de inventario no responde");
        }
        int cantidad = Integer.parseInt(m.cuerpo()); // un mensaje venenoso falla aquí siempre
        System.out.println("  " + m.id() + ": reservadas " + cantidad + " unidades");
    }

    static void consumir() {
        while (!cola.isEmpty()) {
            Mensaje m = cola.poll();
            int n = entregas.merge(m.id(), 1, Integer::sum);
            System.out.println("Entrega " + n + " de " + m.id());
            if (procesados.contains(m.id())) {
                System.out.println("  " + m.id() + ": ya procesado, se confirma sin repetir el efecto");
                continue; // ack
            }
            try {
                procesar(m);
                procesados.add(m.id());
                // ack: el broker borra el mensaje
            } catch (IllegalArgumentException e) {
                // Error permanente: reintentar no lo arregla, va directo a la cola de fallidos.
                colaDeFallidos.add(new MensajeFallido(m, n, e.toString()));
                System.out.println("  " + m.id() + ": mensaje inválido, a la cola de fallidos sin reintentar");
            } catch (RuntimeException e) {
                if (n >= MAX_ENTREGAS) {
                    colaDeFallidos.add(new MensajeFallido(m, n, e.toString()));
                    System.out.println("  " + m.id() + ": a la cola de fallidos tras " + n + " entregas");
                } else {
                    System.out.println("  " + m.id() + ": falló (" + e.getMessage() + "), se reentrega");
                    cola.add(m); // nack con reencolado
                }
            }
        }
    }

    public static void main(String[] args) {
        cola.add(new Mensaje("m1", "5"));
        cola.add(new Mensaje("m2", "2"));
        cola.add(new Mensaje("m3", "cinco"));
        cola.add(new Mensaje("m4", "1"));
        cola.add(new Mensaje("m1", "5")); // el ack de m1 se perdió y el broker lo reenvió
        consumir();
        System.out.println("Cola de fallidos:");
        for (MensajeFallido f : colaDeFallidos) {
            System.out.println("  " + f.mensaje().id() + " | intentos=" + f.intentos()
                    + " | " + f.ultimoError());
        }
    }
}
```

Salida:

```text
Entrega 1 de m1
  m1: reservadas 5 unidades
Entrega 1 de m2
  m2: falló (servicio de inventario no responde), se reentrega
Entrega 1 de m3
  m3: mensaje inválido, a la cola de fallidos sin reintentar
Entrega 1 de m4
  m4: falló (servicio de inventario no responde), se reentrega
Entrega 2 de m1
  m1: ya procesado, se confirma sin repetir el efecto
Entrega 2 de m2
  m2: reservadas 2 unidades
Entrega 2 de m4
  m4: falló (servicio de inventario no responde), se reentrega
Entrega 3 de m4
  m4: a la cola de fallidos tras 3 entregas
Cola de fallidos:
  m3 | intentos=1 | java.lang.NumberFormatException: For input string: "cinco"
  m4 | intentos=3 | java.lang.IllegalStateException: servicio de inventario no responde
```

Cada mensaje muestra un caso: `m1` llega dos veces y su efecto ocurre una sola; `m2` falla una vez y se recupera en el segundo intento; `m3` no se reintenta porque `NumberFormatException` es un error del contenido; `m4` agota sus tres entregas y queda en la DLQ con su último error. En este ejemplo los reintentos se reencolan al final sin espera para que la salida sea corta; en un sistema real, el *broker* o el consumidor espacian los intentos. La misma lógica sirve para el trabajador que procesa los eventos de un [*webhook*](../apis/webhooks.md) después de responder al proveedor.

## Referencias

- Amazon Web Services (s. f.). *Using dead-letter queues in Amazon SQS*. Amazon Simple Queue Service Developer Guide. <https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261202064944/https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)). `maxReceiveCount` y política de *redrive*, advertencia sobre valores bajos, colas FIFO y periodo de retención.
- Confluent (s. f.). *Kafka Message Delivery Guarantees*. <https://docs.confluent.io/kafka/design/delivery-semantics.html> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261217201337/https://docs.confluent.io/kafka/design/delivery-semantics.html)). Definición de las tres semánticas, efecto de confirmar el *offset* antes o después de procesar y alcance de *exactly once*.
- Hohpe, G. y Woolf, B. (2003). *Enterprise Integration Patterns: Designing, Building, and Deploying Messaging Solutions*. Addison-Wesley. Patrón *Dead Letter Channel*, resumido en <https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261121033033/https://www.enterpriseintegrationpatterns.com/patterns/messaging/DeadLetterChannel.html)).
- RabbitMQ (s. f.). *Dead Letter Exchanges*. <https://www.rabbitmq.com/docs/dlx> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261205052238/https://www.rabbitmq.com/docs/dlx)). Secciones "What is a Dead Letter Exchange", "Configuring a Dead Letter Exchange using a Policy" y "Dead-Lettered Effects on Messages" (cabecera `x-death`).

Última revisión: 2026-12-18
