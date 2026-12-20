# Límites de tasa y cuotas

<!-- cspell:words Tarjan Polli Martinez Darrel datatracker httpapi ratelimit RateLimit Retry ratelimit rafaga Cubeta cubeta cubetas fichas RECARGA CAPACIDAD ultimaRecarga disponibles tomar intercambio reintento HttpExchange HttpServer HttpClient HttpRequest HttpResponse Inet ConcurrentHashMap computeIfAbsent printf javac clave dark launch kill httpserver ietf println reintenta apagarlo -->

> **Tipo de página:** explicación. Te ayuda a entender por qué una API limita cuántas peticiones acepta de cada cliente, cómo se calcula ese límite y qué debe hacer un cliente cuando lo alcanza; no es una guía de un *gateway* concreto.

## El problema

La API de pedidos responde bien con su tráfico normal. Un día un cliente despliega un *script* con un error que repite la misma consulta en un ciclo sin pausa, a cientos de peticiones por segundo. La base se satura, las respuestas tardan segundos y los demás clientes, que no hicieron nada, empiezan a recibir errores de tiempo agotado.

Nada en la API distinguía entre ese cliente y los demás: todos compartían la misma capacidad sin reglas. El mismo efecto lo pueden causar un ataque, un cliente que reintenta sin espera o una integración nueva que hace en un minuto lo que antes se hacía en un día.

## La idea central

Un **límite de tasa** (*rate limit*) fija cuántas peticiones acepta la API de un mismo cliente en un periodo, y rechaza las que pasan de ese número. Una **cuota** es lo mismo con un periodo largo, como un día o un mes, y suele estar ligada al plan contratado.

El RFC 6585 definió en 2012 el código `429 Too Many Requests` para estos rechazos. La respuesta puede incluir la cabecera `Retry-After` con cuánto esperar antes de intentar otra vez. El RFC deja abiertos dos puntos: no define cómo identifica el servidor al cliente ni cómo cuenta las peticiones, y menciona como opciones limitar por recurso, por servidor o por grupo de servidores, e identificar al cliente por credenciales o por una *cookie*.

Paul Tarjan, en el artículo de ingeniería de Stripe sobre sus limitadores, separa dos herramientas que suelen confundirse:

- **Limitador de tasa:** controla cuánto tráfico manda **cada cliente**. Stripe limita cada usuario a N peticiones por segundo.
- **Descarte de carga** (*load shedding*): decide según el estado de **todo el sistema**, no del cliente. Cuando los servidores están saturados, rechaza primero el tráfico menos importante.

## Cómo se estructura

El algoritmo más común es la **cubeta de fichas** (*token bucket*), el que describe Stripe. Cada cliente tiene una cubeta con capacidad para N fichas. Cada petición toma una ficha; si la cubeta está vacía, la petición se rechaza. Las fichas se reponen a un ritmo fijo, por ejemplo una por segundo, hasta llenar la cubeta. El resultado permite ráfagas cortas de hasta N peticiones y limita el ritmo sostenido al de recarga.

Stripe combina cuatro limitadores con propósitos distintos:

| Limitador | Qué limita |
| --- | --- |
| De peticiones por segundo | Cuántas peticiones manda cada usuario por segundo |
| De peticiones concurrentes | Cuántas peticiones tiene cada usuario en curso a la vez, para los *endpoints* costosos |
| Descarte por uso de la flota | Reserva parte de los servidores para las operaciones críticas y rechaza con `503` el resto que pase de su parte |
| Descarte por uso de los trabajadores | La última defensa: descarta primero el tráfico de menor prioridad cuando los trabajadores están saturados |

Un buen límite también le dice al cliente dónde está. GitHub, en su API REST, permite 60 peticiones por hora sin autenticar y 5000 por hora autenticado, y responde en cada petición con cabeceras como `x-ratelimit-limit`, `x-ratelimit-remaining` y `x-ratelimit-reset`. Cuando un cliente se pasa recibe `403` o `429`, y GitHub le pide no reintentar antes de lo que indique `retry-after` o `x-ratelimit-reset`.

Esas cabeceras con prefijo `x-` no son estándar. La IETF trabaja en un borrador, *RateLimit header fields for HTTP*, que todavía no es un RFC, y que propone dos campos: `RateLimit-Policy` describe la política (la cuota `q` y la ventana `w` en segundos) y `RateLimit` informa la cuota disponible (`a`) bajo esa política:

```http
RateLimit-Policy: "hour";q=1000;w=3600
RateLimit: "hour";a=100
```

## Cuándo no usarlo

- **Como única defensa ante un ataque distribuido.** Un límite por clave de API no detiene a mil direcciones distintas sin clave; eso se frena antes, en la red o en el proveedor que está delante de la API.
- **Con un número elegido sin datos.** Un límite más bajo que el uso legítimo de un cliente rompe su integración. Stripe recomienda lanzar cada limitador primero "a oscuras" (*dark launch*), observando qué tráfico habría bloqueado antes de bloquear nada, y tener un interruptor para apagarlo si se activa por error.
- **Entre servicios internos que se controlan entre sí.** Si un servicio propio sobrecarga a otro, la solución suele estar en quien llama: [*timeouts*, reintentos con espera y *circuit breaker*](../sistemas-distribuidos/timeouts-reintentos-y-circuit-breaker.md).

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Un cliente con un error no tumba la API para los demás | Clientes legítimos rechazados en picos si el límite queda corto |
| Capacidad predecible para planificar | Estado que guardar por cliente, compartido entre todas las instancias |
| Una base para cuotas por plan | Cabeceras, documentación y soporte para explicar cada `429` |

## Confusiones frecuentes

- **"El límite se cuenta en cada instancia por separado."** Con tres instancias detrás de un balanceador, un contador en memoria en cada una deja pasar tres veces el límite. Stripe usa un servidor central para la cubeta; en la práctica suele ser un almacén compartido como Redis.
- **"Un `429` es un error del servidor."** Es un código `4xx`: dice que el cliente mandó demasiado, y el RFC 6585 lo define así. Un `503` comunica otra cosa, que el servidor no puede atender, y Stripe lo usa para el descarte de carga.
- **"Al recibir un `429`, hay que reintentar de inmediato."** Reintentar sin esperar gasta más cuota y alarga el bloqueo. El cliente debe respetar `Retry-After` y, si no viene, esperar con retroceso exponencial, como pide GitHub para sus límites secundarios. La página de [idempotencia y reintentos](idempotencia-y-reintentos.md) explica cómo reintentar sin duplicar efectos.
- **"La ventana fija de un minuto es suficiente."** Una ventana que se reinicia en el segundo 0 deja que un cliente mande el doble del límite en dos segundos: todo al final de un minuto y todo al principio del siguiente. La cubeta de fichas no tiene ese borde.

## Ejemplo

Servidor HTTP mínimo en Java 21 con `com.sun.net.httpserver`, sin *framework*, que aplica una cubeta de fichas por clave de API: capacidad de 5 y recarga de una ficha por segundo. Responde con las cabeceras del borrador de la IETF y, al rechazar, con `Retry-After`. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces, con la misma salida.

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class LimiteDeTasa {

    // Cubeta de fichas: hasta CAPACIDAD peticiones seguidas y RECARGA fichas por segundo.
    static final double CAPACIDAD = 5;
    static final double RECARGA_POR_SEGUNDO = 1;

    static final class Cubeta {
        private double fichas = CAPACIDAD;
        private long ultimaRecarga = System.nanoTime();

        // Devuelve -1 si la petición pasa, o los segundos que faltan para la próxima ficha.
        synchronized double tomar() {
            long ahora = System.nanoTime();
            fichas = Math.min(CAPACIDAD, fichas + (ahora - ultimaRecarga) / 1e9 * RECARGA_POR_SEGUNDO);
            ultimaRecarga = ahora;
            if (fichas >= 1) {
                fichas -= 1;
                return -1;
            }
            return (1 - fichas) / RECARGA_POR_SEGUNDO;
        }

        synchronized int disponibles() {
            return (int) Math.floor(fichas);
        }
    }

    // Una cubeta por clave de API: un cliente no gasta la cuota de otro.
    static final Map<String, Cubeta> cubetas = new ConcurrentHashMap<>();

    static void manejar(HttpExchange intercambio) throws IOException {
        String clave = intercambio.getRequestHeaders().getFirst("X-API-Key");
        if (clave == null) {
            intercambio.sendResponseHeaders(401, -1);
            return;
        }
        Cubeta cubeta = cubetas.computeIfAbsent(clave, k -> new Cubeta());
        double espera = cubeta.tomar();
        var cabeceras = intercambio.getResponseHeaders();
        cabeceras.add("RateLimit-Policy", "\"rafaga\";q=5;w=5");
        cabeceras.add("RateLimit", "\"rafaga\";a=" + cubeta.disponibles());
        if (espera >= 0) {
            cabeceras.add("Retry-After", String.valueOf((long) Math.ceil(espera)));
            intercambio.sendResponseHeaders(429, -1);
            return;
        }
        intercambio.sendResponseHeaders(200, -1);
    }

    public static void main(String[] args) throws Exception {
        HttpServer servidor = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
        servidor.createContext("/api/pedidos", LimiteDeTasa::manejar);
        servidor.start();
        URI uri = URI.create("http://127.0.0.1:" + servidor.getAddress().getPort() + "/api/pedidos");

        try (HttpClient cliente = HttpClient.newHttpClient()) {
            System.out.println("Cliente A manda 7 peticiones seguidas:");
            for (int i = 1; i <= 7; i++) {
                enviar(cliente, uri, "clave-a", i);
            }
            System.out.println("Cliente B, con su propia clave, no se ve afectado:");
            enviar(cliente, uri, "clave-b", 1);
            System.out.println("Cliente A espera 2 segundos y manda 3 más:");
            Thread.sleep(2_000);
            for (int i = 8; i <= 10; i++) {
                enviar(cliente, uri, "clave-a", i);
            }
        } finally {
            servidor.stop(0);
        }
    }

    static void enviar(HttpClient cliente, URI uri, String clave, int n) throws Exception {
        HttpResponse<Void> r = cliente.send(
                HttpRequest.newBuilder(uri).header("X-API-Key", clave).build(),
                HttpResponse.BodyHandlers.discarding());
        String reintento = r.headers().firstValue("retry-after").map(s -> ", Retry-After: " + s).orElse("");
        System.out.printf("  %2d -> %d, RateLimit: %s%s%n",
                n, r.statusCode(), r.headers().firstValue("ratelimit").orElse("-"), reintento);
    }
}
```

Salida:

```text
Cliente A manda 7 peticiones seguidas:
   1 -> 200, RateLimit: "rafaga";a=4
   2 -> 200, RateLimit: "rafaga";a=3
   3 -> 200, RateLimit: "rafaga";a=2
   4 -> 200, RateLimit: "rafaga";a=1
   5 -> 200, RateLimit: "rafaga";a=0
   6 -> 429, RateLimit: "rafaga";a=0, Retry-After: 1
   7 -> 429, RateLimit: "rafaga";a=0, Retry-After: 1
Cliente B, con su propia clave, no se ve afectado:
   1 -> 200, RateLimit: "rafaga";a=4
Cliente A espera 2 segundos y manda 3 más:
   8 -> 200, RateLimit: "rafaga";a=1
   9 -> 200, RateLimit: "rafaga";a=0
  10 -> 429, RateLimit: "rafaga";a=0, Retry-After: 1
```

La ráfaga de cinco pasa entera, y a partir de la sexta el servidor rechaza y dice cuánto esperar. En los dos segundos de espera se repusieron dos fichas, justo las que gastan las peticiones 8 y 9. La política `q=5;w=5` describe la cubeta en los términos del borrador: una cuota de 5 que tarda 5 segundos en recuperarse entera. Las cubetas viven en la memoria de una sola instancia; con varias instancias, ese mapa tiene que pasar a un almacén compartido, por lo dicho en las confusiones frecuentes.

## Referencias

- GitHub (s. f.). *Rate limits for the REST API*. GitHub Docs. <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20261213014809/https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)). Secciones "About primary rate limits", "About secondary rate limits", "Checking the status of your rate limit" y "Exceeding the rate limit".
- Nottingham, M. y Fielding, R. (2012). *RFC 6585: Additional HTTP Status Codes*. <https://www.rfc-editor.org/rfc/rfc6585> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20260520194549/https://www.rfc-editor.org/rfc/rfc6585)). Sección 4: definición de `429 Too Many Requests`, `Retry-After` y la libertad para elegir cómo identificar y contar.
- Polli, R., Martínez Ruiz, A. y Miller, D. (2026). *RateLimit header fields for HTTP* (draft-ietf-httpapi-ratelimit-headers-12, Internet-Draft). <https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20261215122447/https://datatracker.ietf.org/doc/draft-ietf-httpapi-ratelimit-headers/)). Secciones 2.1 (parámetros de `RateLimit-Policy`) y 3.1 (parámetros de `RateLimit`); todavía no es un RFC.
- Tarjan, P. (2017). *Scaling your API with rate limiters*. Stripe Blog. <https://stripe.com/blog/rate-limiters> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20261209213105/https://stripe.com/blog/rate-limiters)). Diferencia entre limitar y descartar carga, los cuatro limitadores de Stripe, la cubeta de fichas y los consejos de lanzar a oscuras y tener un interruptor.

Última revisión: 2026-12-20
