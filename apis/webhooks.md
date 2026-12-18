# Webhooks

<!-- cspell:words webhook webhooks whsec Hmac HmacSHA256 hmac idempotencia idempotente reintenta reintentos javac Stripe Verificador verificador recibir firmar alterado cuerpoCrudo marcaDeTiempo idsProcesados FIRMA INVALIDA PROCESADO DUPLICADO VENTANA tolerancia msg jitter Charsets javax println recalculas deserializa serializar Deduplicar Deduplica -->

> **Tipo de página:** explicación. Te ayuda a entender cómo recibir notificaciones de otro sistema por HTTP sin aceptar entregas falsas ni procesar dos veces la misma; no es una guía de un proveedor concreto.

## El problema

Tu tienda crea un pago con un proveedor externo y el banco del cliente tarda minutos u horas en confirmarlo. Para enterarte, tu servicio puede preguntar cada pocos segundos `GET /pagos/{id}` hasta que el estado cambie. Eso es *polling*: la mayoría de las peticiones devuelven "sigue pendiente", gastan cuota de la API del proveedor y, aun así, te enteras tarde, con el retraso del intervalo que elegiste.

Lo que quieres es que el proveedor te avise cuando el pago cambie. Pero en cuanto abres una URL pública para recibir ese aviso aparecen preguntas nuevas: cómo sabes que el aviso lo mandó el proveedor y no cualquiera que conozca la URL, qué pasa si tu servidor estaba caído justo en ese momento y qué haces si el mismo aviso llega dos veces.

## La idea central

Un ***webhook*** es una petición HTTP, casi siempre `POST`, que el proveedor envía a una URL que tú registraste cuando ocurre un evento. La dirección de la llamada se invierte: el proveedor actúa como cliente y tu servicio como servidor.

Las documentaciones de GitHub y Stripe, y la especificación *Standard Webhooks*, coinciden en cuatro reglas para el lado que recibe:

1. **Verificar la firma antes de creer nada.** El proveedor firma cada entrega con un secreto compartido usando HMAC-SHA256, y tú recalculas la firma sobre el cuerpo crudo de la petición. Si no coincide, la entrega se rechaza.
2. **Rechazar entregas viejas.** La firma incluye una marca de tiempo; si está fuera de una ventana de tolerancia, la entrega puede ser una repetición de una petición interceptada (*replay attack*).
3. **Responder `2xx` rápido y procesar después.** GitHub corta la conexión si no respondes en 10 segundos y cuenta la entrega como fallida. Stripe pide devolver `2xx` antes de cualquier lógica compleja que pueda tardar.
4. **Tolerar duplicados y desorden.** El proveedor reintenta las entregas fallidas, así que el mismo evento puede llegar más de una vez, y Stripe aclara que no garantiza el orden. Cada entrega trae un identificador que sirve para descartar las repetidas.

## Cómo se estructura

```mermaid
sequenceDiagram
    participant P as Proveedor
    participant W as Endpoint del webhook
    participant C as Cola interna
    participant T as Trabajador
    P->>W: POST /webhooks/pagos (id, marca de tiempo, firma, cuerpo)
    W->>W: verifica firma y ventana de tiempo
    W->>W: ¿id ya visto? descarta
    W->>C: encola el evento
    W-->>P: 200 OK
    C->>T: entrega el evento
    T->>T: actualiza el pedido
```

En la especificación *Standard Webhooks*, cada entrega lleva tres cabeceras:

| Cabecera | Contenido |
| --- | --- |
| `webhook-id` | Identificador único del mensaje; se repite igual en cada reintento |
| `webhook-timestamp` | Segundos desde la época Unix en que se firmó |
| `webhook-signature` | Una o más firmas separadas por espacios, cada una con el prefijo de versión `v1,` |

La firma se calcula así:

```text
firma = base64(HMAC-SHA256(clave = secreto, mensaje = "id.marca_de_tiempo.cuerpo"))
```

Stripe sigue la misma idea con otra forma: una sola cabecera `Stripe-Signature` con `t=` (marca de tiempo) y uno o más `v1=` (firmas en hexadecimal), y el mensaje firmado es `marca_de_tiempo.cuerpo`. GitHub manda el identificador de entrega en `X-GitHub-Delivery` y lo conserva igual cuando pides reenviar una entrega.

Tres detalles de implementación que rompen la verificación si se pasan por alto:

- **El cuerpo crudo.** La firma se calcula sobre los bytes exactos que llegaron. Si tu *framework* deserializa el JSON y lo vuelves a serializar, cambian espacios o el orden de los campos y la firma deja de coincidir. En Spring Boot eso significa recibir el cuerpo como `byte[]` o `String`, no como un objeto ya convertido.
- **La comparación en tiempo constante.** Comparar las firmas con `equals` termina en el primer carácter distinto, y ese tiempo de respuesta filtra información a un atacante. Standard Webhooks y Stripe piden una comparación de tiempo constante; en Java es `MessageDigest.isEqual`.
- **Varias firmas válidas a la vez.** Al rotar el secreto, el proveedor firma con el viejo y con el nuevo durante un tiempo (Stripe permite hasta 7 días). Basta con que una de las firmas coincida.

El secreto se guarda como cualquier otra credencial, fuera del código y del repositorio; [manejo de secretos](../seguridad/manejo-de-secretos.md) explica dónde. GitHub pide además que el *endpoint* use HTTPS con verificación de certificado activada.

## Cuándo no usarlo

- **Si necesitas la respuesta dentro de la misma petición del usuario.** Un *webhook* llega cuando el proveedor quiere; para un dato que el usuario espera en pantalla, una llamada directa a la API es más simple.
- **Si tu servicio no puede exponer una URL pública.** Un servicio detrás de una red cerrada no recibe *webhooks* sin un intermediario, y en ese caso consultar periódicamente puede costar menos que montar ese intermediario.
- **Como única fuente de verdad.** Una entrega puede perderse para siempre si se agotan los reintentos mientras tu servidor está caído. Si el dato importa, complementa con una consulta periódica de conciliación a la API del proveedor.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Te enteras del cambio al momento, sin intervalo de consulta | Un *endpoint* público que hay que proteger y vigilar |
| Menos peticiones inútiles contra la API del proveedor | Duplicados y desorden que tu código tiene que tolerar |
| El proveedor se encarga de reintentar si fallas | Dependes de la política de reintentos del proveedor, que no controlas |

## Confusiones frecuentes

- **"Con HTTPS ya sé que viene del proveedor."** HTTPS cifra la conexión y autentica a tu servidor ante quien llama, no a quien llama ante ti. Cualquiera que conozca la URL puede enviarte un `POST` bien formado; la firma es lo que demuestra el origen.
- **"Si la firma es válida, la entrega es nueva."** Una entrega interceptada sigue teniendo una firma válida. La ventana de tiempo limita cuánto tiempo se puede repetir, y el identificador evita procesarla dos veces dentro de esa ventana. Las bibliotecas oficiales de Stripe usan 5 minutos de tolerancia por defecto, y Stripe advierte que una tolerancia de `0` desactiva la comprobación.
- **"Si devuelvo error, el proveedor no reintenta."** Es al revés: un código que no sea `2xx`, o no responder a tiempo, cuenta como fallo y dispara los reintentos. Stripe reintenta durante hasta tres días con espera exponencial, y la tabla de ejemplo de Standard Webhooks reparte diez intentos a lo largo de más de 75 horas.
- **"El orden de llegada es el orden en que ocurrieron."** Stripe dice explícitamente que no garantiza el orden. Si recibes `invoice.paid` antes que `invoice.created`, consulta el estado actual en la API en vez de deducirlo de la secuencia de eventos.
- **"Deduplicar por el contenido del cuerpo basta."** Dos eventos legítimos pueden tener el mismo contenido. Deduplica por el identificador de la entrega o del evento, igual que con la [clave de idempotencia](idempotencia-y-reintentos.md) de una API.

## Ejemplo

Verificador de *webhooks* con el esquema de Standard Webhooks en Java 21, sin *framework*, para mostrar solo la mecánica. El reloj se fija para que la salida sea siempre la misma. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado.

```java
import java.nio.charset.StandardCharsets;
import java.security.MessageDigest;
import java.time.Clock;
import java.time.Duration;
import java.time.Instant;
import java.time.ZoneOffset;
import java.util.Base64;
import java.util.HashSet;
import java.util.Set;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;

public class VerificadorDeWebhooks {

    enum Resultado { PROCESADO, DUPLICADO, FIRMA_INVALIDA, FUERA_DE_VENTANA }

    private final byte[] clave;
    private final Duration tolerancia;
    private final Clock reloj;
    // En producción: una tabla con el id como clave única, no un Set en memoria.
    private final Set<String> idsProcesados = new HashSet<>();

    VerificadorDeWebhooks(String secreto, Duration tolerancia, Clock reloj) {
        // Standard Webhooks: el secreto lleva el prefijo whsec_ y el resto va en Base64.
        this.clave = Base64.getDecoder().decode(secreto.substring("whsec_".length()));
        this.tolerancia = tolerancia;
        this.reloj = reloj;
    }

    Resultado recibir(String id, String marcaDeTiempo, String firmas, byte[] cuerpoCrudo) {
        String esperada = "v1," + firmar(id, marcaDeTiempo, cuerpoCrudo);
        boolean firmaValida = false;
        // La cabecera puede traer varias firmas separadas por espacios (rotación de secretos).
        for (String recibida : firmas.split(" ")) {
            if (MessageDigest.isEqual(
                    recibida.getBytes(StandardCharsets.UTF_8),
                    esperada.getBytes(StandardCharsets.UTF_8))) {
                firmaValida = true;
            }
        }
        if (!firmaValida) {
            return Resultado.FIRMA_INVALIDA;
        }
        Instant enviado = Instant.ofEpochSecond(Long.parseLong(marcaDeTiempo));
        if (Duration.between(enviado, reloj.instant()).abs().compareTo(tolerancia) > 0) {
            return Resultado.FUERA_DE_VENTANA;
        }
        if (!idsProcesados.add(id)) {
            return Resultado.DUPLICADO;
        }
        // Aquí se encola el evento para procesarlo fuera de la petición y se responde 2xx.
        return Resultado.PROCESADO;
    }

    String firmar(String id, String marcaDeTiempo, byte[] cuerpoCrudo) {
        try {
            Mac mac = Mac.getInstance("HmacSHA256");
            mac.init(new SecretKeySpec(clave, "HmacSHA256"));
            mac.update((id + "." + marcaDeTiempo + ".").getBytes(StandardCharsets.UTF_8));
            return Base64.getEncoder().encodeToString(mac.doFinal(cuerpoCrudo));
        } catch (Exception e) {
            throw new IllegalStateException(e);
        }
    }

    public static void main(String[] args) {
        String secreto = "whsec_" + Base64.getEncoder().encodeToString(
                "un-secreto-de-prueba-de-32-bytes".getBytes(StandardCharsets.UTF_8));
        Instant ahora = Instant.parse("2026-12-18T18:00:00Z");
        var verificador = new VerificadorDeWebhooks(
                secreto, Duration.ofMinutes(5), Clock.fixed(ahora, ZoneOffset.UTC));

        String id = "msg_2b8f1c";
        String ts = String.valueOf(ahora.minusSeconds(3).getEpochSecond());
        byte[] cuerpo = "{\"tipo\":\"pago.aprobado\",\"pedido\":\"P-1042\"}"
                .getBytes(StandardCharsets.UTF_8);
        String firma = "v1," + verificador.firmar(id, ts, cuerpo);

        System.out.println("Entrega original:    " + verificador.recibir(id, ts, firma, cuerpo));
        System.out.println("Reintento del mismo: " + verificador.recibir(id, ts, firma, cuerpo));

        byte[] alterado = "{\"tipo\":\"pago.aprobado\",\"pedido\":\"P-9999\"}"
                .getBytes(StandardCharsets.UTF_8);
        System.out.println("Cuerpo alterado:     " + verificador.recibir(id, ts, firma, alterado));

        String idViejo = "msg_77aa01";
        String tsViejo = String.valueOf(ahora.minus(Duration.ofHours(2)).getEpochSecond());
        String firmaVieja = "v1," + verificador.firmar(idViejo, tsViejo, cuerpo);
        System.out.println("Entrega de hace 2 h: "
                + verificador.recibir(idViejo, tsViejo, firmaVieja, cuerpo));
    }
}
```

Salida:

```text
Entrega original:    PROCESADO
Reintento del mismo: DUPLICADO
Cuerpo alterado:     FIRMA_INVALIDA
Entrega de hace 2 h: FUERA_DE_VENTANA
```

El orden de las comprobaciones importa: primero la firma, porque sin ella la marca de tiempo y el identificador pueden ser inventados; después la ventana, y al final el identificador. En un servicio real, `PROCESADO` responde `200` y deja el evento en una cola; `DUPLICADO` también responde `200`, para que el proveedor deje de reintentar; los otros dos responden `400`. Si el trabajador que consume esa cola falla, [entrega de mensajes y colas de mensajes fallidos](../sistemas-distribuidos/entrega-de-mensajes-y-colas-de-fallidos.md) explica qué hacer con el evento.

## Referencias

- GitHub (s. f.). *Best practices for using webhooks*. <https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261214201137/https://docs.github.com/en/webhooks/using-webhooks/best-practices-for-using-webhooks)). Secciones "Use a webhook secret", "Use HTTPS and SSL verification", "Respond within 10 seconds" y "Use the `X-GitHub-Delivery` header".
- Standard Webhooks (s. f.). *Standard Webhooks* (especificación). <https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261214201054/https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md)). Secciones "Signature scheme", "Webhook headers (sending metadata to consumers)", "Verifying signatures" y "Deliverability and reliability": cabeceras, contenido firmado, formato del secreto, comparación en tiempo constante y tabla de reintentos.
- Stripe (s. f.). *Receive Stripe events in your webhook endpoint*. <https://docs.stripe.com/webhooks> (consultado el 2026-12-18; [copia archivada](https://web.archive.org/web/20261214201113/https://docs.stripe.com/webhooks)). Secciones "Event delivery behaviors" (reintentos automáticos y orden de los eventos) y "Best practices for using webhooks" (duplicados, procesamiento asíncrono, rotación de secretos, verificación manual de firmas y prevención de *replay attacks*).

Última revisión: 2026-12-18
