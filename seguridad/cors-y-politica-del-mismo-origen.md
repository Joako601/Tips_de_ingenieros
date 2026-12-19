# CORS y la política del mismo origen

<!-- cspell:words CORS preflight PortSwigger MDN Mozilla tienda atacante ACAO CrossOrigin CorsRegistry CorsConfigurationSource UrlBasedCorsConfigurationSource CorsFilter allowedOrigins allowedOriginPatterns originPatterns allowCredentials JSESSIONID HttpExchange HttpServer HttpClient HttpRequest HttpResponse ServidorConCors ORIGENES PERMITIDOS intercambio permitido peticion println javac urlencoded Spring redirecciones configurarlas httpserver Inet Charsets cachés -->

> **Tipo de página:** explicación. Te ayuda a entender qué protege la política del mismo origen, qué permite CORS y por qué un error de configuración expone datos de tus usuarios; no es una guía de configuración de un *framework* concreto.

## El problema

El *frontend* de la tienda vive en `https://app.tienda.mx` y la API en `https://api.tienda.mx`. El primer `fetch` desde el navegador falla con un error de CORS en la consola, aunque la misma petición funciona con `curl` o Postman. Lo más rápido es buscar el error y copiar la primera respuesta, que suele ser "responde con `Access-Control-Allow-Origin: *`" o "copia el `Origin` de la petición en la respuesta".

Las dos cosas hacen desaparecer el error, y la segunda, junto con `Access-Control-Allow-Credentials: true`, deja que cualquier página que visite un usuario con sesión abierta lea sus datos de la API.

## La idea central

La **política del mismo origen** (*same-origin policy*) es una regla del navegador. MDN la describe como el mecanismo que restringe cómo un documento o un *script* de un origen interactúa con recursos de otro. Dos URL tienen el mismo **origen** si coinciden en protocolo, *host* y puerto: `https://app.tienda.mx` y `https://api.tienda.mx` son orígenes distintos.

La política no bloquea todo lo que cruza orígenes. Según MDN:

- **Las escrituras suelen estar permitidas**: enlaces, redirecciones y envíos de formularios.
- **Insertar recursos suele estar permitido**: imágenes, *scripts*, hojas de estilo.
- **Leer la respuesta suele estar prohibido.** El JavaScript de una página no puede leer lo que devuelve otro origen.

**CORS** (*Cross-Origin Resource Sharing*) es la forma de relajar esa última restricción. Con cabeceras HTTP, el servidor le dice al navegador qué otros orígenes pueden leer sus respuestas. CORS no agrega protección: abre una puerta que la política del mismo origen tenía cerrada.

## Cómo se estructura

Para una petición "simple" (`GET`, `HEAD` o `POST` con un `Content-Type` de formulario o texto plano), el navegador la envía con la cabecera `Origin` y, al recibir la respuesta, mira `Access-Control-Allow-Origin`. Si no coincide, el JavaScript no ve la respuesta, aunque el servidor la haya procesado y enviado.

Cualquier otra petición, como un `PUT` o un `POST` con `Content-Type: application/json`, va precedida de una **petición previa** (*preflight*):

```mermaid
sequenceDiagram
    participant N as Navegador (app.tienda.mx)
    participant A as API (api.tienda.mx)
    N->>A: OPTIONS /api/cuenta<br/>Origin, Access-Control-Request-Method: PUT
    A-->>N: 204<br/>Access-Control-Allow-Origin: https://app.tienda.mx<br/>Access-Control-Allow-Methods: GET, PUT
    N->>A: PUT /api/cuenta (con cookies)
    A-->>N: 200<br/>Access-Control-Allow-Origin: https://app.tienda.mx
```

Las cabeceras de respuesta que importan:

| Cabecera | Qué dice |
| --- | --- |
| `Access-Control-Allow-Origin` | El origen que puede leer la respuesta, o `*` para cualquiera si la petición no lleva credenciales |
| `Access-Control-Allow-Methods` y `Access-Control-Allow-Headers` | Qué métodos y cabeceras acepta la petición real |
| `Access-Control-Allow-Credentials` | Si la respuesta se puede exponer cuando la petición lleva cookies |
| `Access-Control-Max-Age` | Cuántos segundos puede guardar el navegador la respuesta de la petición previa; MDN dice que por defecto son 5 |
| `Vary: Origin` | Que la respuesta cambia según el origen, para que una caché no sirva a un origen la respuesta de otro |

Dos reglas de MDN cierran la configuración segura. Con credenciales, el servidor **no puede** responder `*` en `Access-Control-Allow-Origin`, ni en métodos ni en cabeceras: tiene que nombrar el origen. Y si el origen permitido cambia según una lista, la respuesta debe incluir `Vary: Origin`.

En Spring Boot, la configuración vive en `@CrossOrigin` o en un `CorsConfigurationSource` global. La documentación de Spring Framework advierte que activar `allowCredentials` establece un nivel alto de confianza con los dominios configurados y no permite comodines en `allowedOrigins`. Si además usas Spring Security, su documentación pide procesar CORS antes que la seguridad: la petición previa no lleva cookies, y si Spring Security la ve primero, la rechaza por no estar autenticada. Declarar un `UrlBasedCorsConfigurationSource` como *bean* basta para que Spring Security lo aplique.

## Cuándo no usarlo

- **Si el *frontend* y la API pueden compartir origen.** Servir los dos desde `https://tienda.mx`, con la API bajo `/api` detrás de un *proxy* inverso, elimina el problema y la configuración.
- **Para llamadas de servidor a servidor.** CORS lo aplica el navegador. Un servicio que llama a otro con `RestClient` no envía `Origin` ni respeta estas cabeceras, así que configurarlas no lo protege ni lo bloquea.
- **Como control de acceso.** Una API que solo deja pasar a cierto origen sigue respondiendo a quien la llame fuera del navegador. La [autorización](autorizacion-y-bola.md) se valida en el servidor en cada petición.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| El *frontend* y la API pueden vivir en dominios distintos | Una petición previa extra para los métodos y cabeceras no simples, salvo que el navegador la tenga guardada |
| Control explícito de qué orígenes leen respuestas con la sesión del usuario | Una configuración más que mantener por entorno (local, pruebas, producción) |
| Un error de configuración se nota en la consola del navegador | Un error permisivo no se nota en ningún lado: todo funciona y los datos quedan expuestos |

## Confusiones frecuentes

- **"CORS protege mi API."** CORS no impide que llegue la petición; decide si el navegador deja que el JavaScript lea la respuesta. En el ejemplo de abajo, el servidor devuelve el saldo a un origen no permitido; lo único que falta es la cabecera que autoriza al navegador a mostrarlo.
- **"CORS me protege de CSRF."** PortSwigger lo dice de forma directa: CORS no protege contra ataques entre orígenes como la falsificación de peticiones entre sitios. Un formulario de otro sitio puede enviar un `POST` con las cookies del usuario sin pasar por ninguna petición previa. La defensa es un *token* anti-CSRF, con cookies `SameSite` como capa adicional, que [sesiones y JWT](sesiones-y-jwt.md) menciona por la misma razón.
- **"Reflejar el `Origin` es lo mismo que una lista blanca."** Copiar el `Origin` que llega en `Access-Control-Allow-Origin` permite a cualquier dominio leer la respuesta. PortSwigger lo lista como la primera vulnerabilidad de configuración de CORS.
- **"Basta con comprobar que el origen empiece o termine con mi dominio."** `https://app.tienda.mx.atacante.com` empieza con `https://app.tienda.mx`, y `https://atacantetienda.mx` termina con `tienda.mx`. PortSwigger documenta los errores de comparación por prefijo, sufijo o expresión regular; compara contra una lista exacta.
- **"Permitir `null` es inofensivo."** Los navegadores envían `Origin: null` en varias situaciones, y PortSwigger advierte que un atacante puede provocar a propósito una petición con ese valor. No lo agregues a la lista.

## Ejemplo

Servidor HTTP mínimo en Java 21 con `com.sun.net.httpserver`, sin *framework*, que aplica una lista exacta de orígenes. El mismo programa le hace cuatro peticiones con `HttpClient` y muestra qué responde. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado.

```java
import com.sun.net.httpserver.HttpExchange;
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.charset.StandardCharsets;
import java.util.List;
import java.util.Set;

public class ServidorConCors {

    // Lista exacta de orígenes permitidos: esquema, host y puerto, sin comodines.
    static final Set<String> ORIGENES_PERMITIDOS = Set.of("https://app.tienda.mx");

    static void manejar(HttpExchange intercambio) throws IOException {
        var respuesta = intercambio.getResponseHeaders();
        String origen = intercambio.getRequestHeaders().getFirst("Origin");
        boolean permitido = origen != null && ORIGENES_PERMITIDOS.contains(origen);

        // La respuesta cambia según el Origin, así que las cachés deben distinguirlo.
        respuesta.add("Vary", "Origin");

        if (intercambio.getRequestMethod().equals("OPTIONS")) {
            // Petición previa (preflight): no trae cookies ni ejecuta lógica de negocio.
            if (!permitido) {
                intercambio.sendResponseHeaders(403, -1);
                return;
            }
            respuesta.add("Access-Control-Allow-Origin", origen);
            respuesta.add("Access-Control-Allow-Methods", "GET, PUT");
            respuesta.add("Access-Control-Allow-Headers", "Content-Type");
            respuesta.add("Access-Control-Allow-Credentials", "true");
            respuesta.add("Access-Control-Max-Age", "600");
            intercambio.sendResponseHeaders(204, -1);
            return;
        }

        if (permitido) {
            respuesta.add("Access-Control-Allow-Origin", origen);
            respuesta.add("Access-Control-Allow-Credentials", "true");
        }
        // El servidor responde igual a cualquier origen: CORS solo le dice al
        // navegador si el JavaScript de otra página puede leer la respuesta.
        byte[] cuerpo = "{\"saldo\":1250}".getBytes(StandardCharsets.UTF_8);
        respuesta.add("Content-Type", "application/json");
        intercambio.sendResponseHeaders(200, cuerpo.length);
        try (var salida = intercambio.getResponseBody()) {
            salida.write(cuerpo);
        }
    }

    public static void main(String[] args) throws Exception {
        HttpServer servidor = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
        servidor.createContext("/api/cuenta", ServidorConCors::manejar);
        servidor.start();
        URI uri = URI.create("http://127.0.0.1:" + servidor.getAddress().getPort() + "/api/cuenta");

        try (HttpClient cliente = HttpClient.newHttpClient()) {
            enviar(cliente, "Preflight desde el origen permitido", HttpRequest.newBuilder(uri)
                    .method("OPTIONS", HttpRequest.BodyPublishers.noBody())
                    .header("Origin", "https://app.tienda.mx")
                    .header("Access-Control-Request-Method", "PUT")
                    .header("Access-Control-Request-Headers", "content-type")
                    .build());
            enviar(cliente, "Preflight desde un dominio que solo empieza igual", HttpRequest.newBuilder(uri)
                    .method("OPTIONS", HttpRequest.BodyPublishers.noBody())
                    .header("Origin", "https://app.tienda.mx.atacante.com")
                    .header("Access-Control-Request-Method", "PUT")
                    .build());
            enviar(cliente, "GET desde el origen permitido", HttpRequest.newBuilder(uri)
                    .header("Origin", "https://app.tienda.mx").build());
            enviar(cliente, "GET con Origin: null", HttpRequest.newBuilder(uri)
                    .header("Origin", "null").build());
        } finally {
            servidor.stop(0);
        }
    }

    static void enviar(HttpClient cliente, String titulo, HttpRequest peticion) throws Exception {
        HttpResponse<String> r = cliente.send(peticion, HttpResponse.BodyHandlers.ofString());
        System.out.println("== " + titulo + " -> " + r.statusCode());
        for (String nombre : List.of("access-control-allow-origin", "access-control-allow-methods",
                "access-control-allow-headers", "access-control-allow-credentials",
                "access-control-max-age", "vary")) {
            r.headers().firstValue(nombre).ifPresent(v -> System.out.println("   " + nombre + ": " + v));
        }
        if (!r.body().isEmpty()) {
            System.out.println("   cuerpo: " + r.body());
        }
    }
}
```

Salida:

```text
== Preflight desde el origen permitido -> 204
   access-control-allow-origin: https://app.tienda.mx
   access-control-allow-methods: GET, PUT
   access-control-allow-headers: Content-Type
   access-control-allow-credentials: true
   access-control-max-age: 600
   vary: Origin
== Preflight desde un dominio que solo empieza igual -> 403
   vary: Origin
== GET desde el origen permitido -> 200
   access-control-allow-origin: https://app.tienda.mx
   access-control-allow-credentials: true
   vary: Origin
   cuerpo: {"saldo":1250}
== GET con Origin: null -> 200
   vary: Origin
   cuerpo: {"saldo":1250}
```

La última respuesta es la lección de la página. El servidor procesó la petición y devolvió el saldo; si esa petición viniera de una página maliciosa en un navegador, el navegador recibiría el cuerpo pero no se lo entregaría al JavaScript, porque falta `Access-Control-Allow-Origin`. Si en lugar de un `GET` fuera un `POST` de formulario que mueve dinero, el efecto ya habría ocurrido. Por eso las operaciones que cambian estado necesitan su propia defensa contra CSRF, y la autorización se valida en el servidor.

## Referencias

- MDN (s. f.). *Cross-Origin Resource Sharing (CORS)*. MDN Web Docs. <https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261218030518/https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)). Peticiones simples, peticiones previas, `Access-Control-Max-Age`, `Vary: Origin` y la prohibición de `*` con credenciales.
- MDN (s. f.). *Same-origin policy*. MDN Web Docs. <https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20251129115922/https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)). Secciones "Definition of an origin" y "Cross-origin network access".
- PortSwigger (s. f.). *Cross-origin resource sharing (CORS)*. Web Security Academy. <https://portswigger.net/web-security/cors> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261120013836/https://portswigger.net/web-security/cors)). Secciones "Vulnerabilities arising from CORS configuration issues" (origen reflejado, errores al comparar el `Origin`, origen `null`), "What is CORS" (CORS no protege contra CSRF) y "How to prevent CORS-based attacks".
- Spring (s. f.). *CORS*. Spring Framework Reference, Web on Servlet Stack. <https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261024010542/https://docs.spring.io/spring-framework/reference/web/webmvc-cors.html)). Secciones "Credentialed Requests", "`@CrossOrigin`" y "Global Configuration".
- Spring (s. f.). *CORS*. Spring Security Reference. <https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261024012138/https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html)). Por qué CORS se procesa antes que Spring Security y el *bean* `UrlBasedCorsConfigurationSource`.

Última revisión: 2026-12-19
