# Versionado y compatibilidad de APIs

<!-- cspell:words Postel Fowler Thomson Schinazi Dalal Wilde Reschke Nottingham Freed Klensin Hansen XPath vnd IMF fixdate HandlerInterceptor preHandle WebMvcConfigurer ApiVersionDeprecationHandler StandardApiVersionDeprecationHandler configureApiVersioning apiversion ObjectMapper jackson databind MapGroup IAB enumerado enumerados deserializador Javadoc FasterXML migracion -->

> **Tipo de página:** explicación. Te ayuda a decidir qué cambios de una API necesitan una versión nueva y cómo retirar la anterior sin sorprender a nadie; no es una referencia de un *framework* ni una guía de diseño de URLs.

## El problema

La API de pedidos tiene tres clientes: una app móvil, el panel interno y la integración de una empresa de envíos. Un día cambias `total` por un objeto con monto y moneda. Despliegas el servidor y la app instalada en miles de celulares deja de mostrar el total.

El servidor se despliega cuando tú decides. Los clientes no: cada uno se actualiza a su ritmo, y algunas apps nunca se actualizan. Eso deja dos preguntas:

- ¿Qué cambios puedes hacer sin romper a ningún cliente que ya existe?
- Cuando no queda otra que romper, ¿cómo conviven la versión vieja y la nueva, y cómo avisas que la vieja se va a retirar?

## La idea central

Un cambio es **compatible hacia atrás** cuando un cliente escrito para la versión anterior sigue funcionando sin tocar su código. La regla práctica, que es lectura nuestra: puedes ampliar lo que el servidor acepta y agregar lo que entrega; no puedes restringir lo que acepta ni quitar o cambiar lo que entrega.

| Cambio | ¿Rompe a un cliente existente? | Por qué |
| --- | --- | --- |
| Agregar un campo a la respuesta | No, si el cliente ignora lo que no conoce | El cliente viejo no lo lee |
| Agregar un campo opcional a la petición | No | El cliente viejo no lo envía y el servidor usa un valor por defecto |
| Quitar o renombrar un campo de la respuesta | Sí | El cliente lo busca y ya no está |
| Cambiar el tipo de un campo | Sí | El deserializador del cliente espera otro tipo y falla |
| Volver obligatorio un campo o parámetro de la petición | Sí | Peticiones que ayer eran válidas hoy reciben `400` |
| Agregar un valor a un enumerado de la respuesta | Depende | Rompe a los clientes que tratan todos los valores conocidos y fallan con uno nuevo |
| Cambiar el significado sin cambiar la forma | Sí | Ningún compilador lo detecta: `total` pasa a incluir el envío y los reportes del socio se descuadran |

La primera fila tiene una condición. Martin Fowler la llama **lector tolerante** (*tolerant reader*, 2011): el consumidor de un servicio lee solo los datos que usa, ignora el resto y supone lo mínimo sobre la estructura del mensaje. Su ejemplo con XPath: buscar `//order` en lugar de la ruta completa `/order-history/order-list/order`, para que el proveedor pueda reorganizar lo que rodea al pedido. Fowler recomienda además concentrar la lectura del mensaje en un solo lugar, como un objeto de transferencia, para que un cambio no se riegue por todo el código.

Fowler apoya la idea en la **ley de Postel**, el principio de robustez: sé conservador en lo que envías y liberal en lo que aceptas. Su formulación más antigua está en el RFC 760, la especificación de IP de 1980.

El **RFC 9413** (Thomson y Schinazi, 2023), un documento informativo del IAB, matiza ese principio. Sostiene que tolerar en silencio entradas defectuosas, con los años, vuelve permanentes los errores: cada implementación nueva tiene que imitar los defectos de las viejas para entenderse con ellas (sección 4.1, *Protocol Decay*). Propone mantener la especificación y las implementaciones de forma activa y, a veces, rechazar con un error lo que no cumple (sección 5.1, *Virtuous Intolerance*). También distingue la capacidad de extensión de la tolerancia: un buen mecanismo de extensión define desde el diseño cómo tratar lo nuevo y lo mal formado, en lugar de confiar en que cada implementación lo tolere igual (sección 2.2).

Nuestra lectura para una API: el cliente ignora los campos que no conoce, porque el contrato dice que pueden aparecer; el servidor rechaza con `400` lo que viene mal formado, porque aceptarlo lo convierte en contrato sin que nadie lo haya decidido.

## Cómo se estructura

Cuando el cambio es incompatible, publicas una versión nueva y mantienes la anterior un tiempo. Hay tres formas habituales de que el cliente diga qué versión quiere. La documentación de Spring lo resume: no existe una forma estándar de indicar la versión de una API.

**En la URL:** `GET /v1/pedidos/7f3c...` y `GET /v2/pedidos/7f3c...`. Es la más visible: aparece en los registros, se prueba desde el navegador y cada versión se enruta y se guarda en caché por separado, porque son URIs distintas. El costo es que la versión pasa a formar parte de la identidad del recurso: el mismo pedido tiene dos URIs, y migrar obliga al cliente a cambiar todas sus rutas. Si tu API entrega enlaces, como en el nivel 3 de [REST y el modelo de Richardson](rest-y-richardson.md), cada enlace también lleva la versión.

**En un encabezado propio:** `GET /pedidos/7f3c...` con `API-Version: 2`. La URI del recurso no cambia entre versiones. A cambio, la versión no se ve en la URL ni en muchos registros, y los intermediarios con caché tienen que saber que la respuesta depende de ese encabezado, así que la respuesta lleva `Vary: API-Version`. Según el RFC 9111 (sección 4.1), un caché solo reutiliza una respuesta guardada si los encabezados que nombra `Vary` coinciden con los de la petición nueva.

**En el tipo de contenido:** `Accept: application/vnd.pedidos.v2+json`. Usa la negociación de contenido de HTTP: la versión describe la representación, no el recurso. El prefijo `vnd.` es el árbol de proveedor que define el RFC 6838 (sección 3.2), y el sufijo `+json` declara la sintaxis de fondo (sección 4.2.8). Es la opción más fiel a HTTP y la más incómoda para quien escribe clientes y herramientas, y también necesita `Vary: Accept`.

Sea cual sea la forma, la versión de la API cuenta solo los cambios incompatibles. Corresponde al número mayor del [versionado semántico](../git/conventional-commits.md): los cambios compatibles se publican dentro de la misma versión, sin que el cliente tenga que pedirlos.

Para retirar una versión, HTTP tiene dos encabezados:

- **`Deprecation`** (RFC 9745, 2025, estándar propuesto). Su valor es una fecha en formato de *Structured Fields*: `@` seguido de los segundos desde 1970, como `@1799020800`. Una fecha pasada dice que el recurso ya está obsoleto; una futura, que lo estará. Marcarlo no cambia su comportamiento: el cliente puede seguir usándolo igual (secciones 1, 2.1 y 5). Un enlace `Link` con `rel="deprecation"` apunta a la documentación del retiro (sección 3).
- **`Sunset`** (RFC 8594, 2019, informativo). Su valor es una fecha HTTP, como `Mon, 05 Jul 2027 00:00:00 GMT`, que indica cuándo es probable que el recurso deje de responder. Es una pista, no una garantía: el RFC pide a los clientes tratarla así (sección 3).

Los dos se combinan. El RFC 9745 (sección 4) agrega que la fecha de `Sunset` no debe ser anterior a la de `Deprecation`.

## Cuándo no usarlo

- **Una versión nueva por cada cambio.** Agregar un campo no justifica una `v2`. Cada versión viva es código que mantener, probar y documentar.
- **Una API interna con un solo cliente que despliegas junto con el servidor.** Puede alcanzar con hacer el cambio en dos pasos: primero el servidor acepta las dos formas, después se actualiza el cliente y al final se quita la forma vieja. No hace falta versionar.
- **Tolerancia del lado del servidor.** El lector tolerante es para quien consume respuestas. El servidor valida las peticiones con rigor, como pide el RFC 9413.
- **`Sunset` sin una fecha decidida.** Si todavía no sabes cuándo se apaga la versión, envía solo `Deprecation` y el enlace a la documentación.

## Qué se gana y qué se pierde

| Forma | Se gana | Se pierde |
| --- | --- | --- |
| En la URL | Visible en registros y navegador; se enruta y se guarda en caché sin configuración extra | El recurso cambia de URI; migrar obliga a reescribir rutas y enlaces |
| Encabezado propio | URIs estables entre versiones | Invisible en la URL; requiere `Vary`; fácil de olvidar en un cliente |
| Tipo de contenido | Versión por representación, con mecanismos estándar de HTTP | Más difícil de usar y depurar; requiere `Vary: Accept` |

## Confusiones frecuentes

- **"Agregar un campo nunca rompe a nadie."** Depende de cómo lee el cliente. Fowler advierte que las clases generadas desde un esquema pueden fallar ante un campo nuevo. En Java, Spring Boot desactiva `FAIL_ON_UNKNOWN_PROPERTIES` en el `ObjectMapper` que configura, pero un cliente que crea el suyo con Jackson 2 conserva el valor por defecto, que lanza una excepción ante una propiedad desconocida.
- **"`Deprecation` apaga la versión."** No cambia nada en el servidor. Solo avisa, y el RFC 9745 dice que el cliente puede seguir usando el recurso como antes.
- **"Con `Sunset` prometo que la versión funciona hasta esa fecha."** El RFC 8594 la define como una pista: indica cuándo es probable que deje de responder, sin garantizar nada antes.
- **"La ley de Postel dice que aceptes cualquier cosa."** El RFC 9413 muestra el costo de esa lectura y recomienda definir qué se ignora y qué se rechaza.
- **"Una `v2` es una copia de todo el sistema."** Las versiones viven en el borde: controladores y objetos de petición y respuesta. El dominio y la persistencia son los mismos.

## Ejemplo

Dominio de pedidos con Java 21 y Spring Boot 3. Los fragmentos de Spring son ilustrativos: omiten los `import`, la entidad `Pedido`, cuyo `total()` devuelve un `Dinero` con monto y moneda, y el servicio `ConsultarPedido`.

**Paso 1, cambio compatible.** `v1` expone el total como número y se le agrega `fechaEntregaEstimada`, un campo opcional. Los clientes tolerantes lo ignoran y no hace falta una versión nueva.

**Paso 2, cambio incompatible.** El socio de envíos opera en varios países y `total` tiene que llevar la moneda. Cambiar su tipo rompe a los clientes, así que se publica `v2` y `v1` sigue viva. Las dos versiones conviven en el mismo controlador y usan el mismo servicio; solo cambia la forma de la respuesta. Si cada versión crece, puedes separarlas en dos controladores con el mismo patrón:

```java
record Dinero(BigDecimal monto, String moneda) {}
record PedidoV1(UUID id, String estado, BigDecimal total, LocalDate fechaEntregaEstimada) {}
record PedidoV2(UUID id, String estado, Dinero total, LocalDate fechaEntregaEstimada) {}

@RestController
class PedidoController {
    private final ConsultarPedido consultar;

    PedidoController(ConsultarPedido consultar) {
        this.consultar = consultar;
    }

    @GetMapping("/v1/pedidos/{id}")
    PedidoV1 obtenerV1(@PathVariable UUID id) {
        var p = consultar.porId(id);
        return new PedidoV1(p.id(), p.estado(), p.total().monto(), p.fechaEntregaEstimada());
    }

    @GetMapping("/v2/pedidos/{id}")
    PedidoV2 obtenerV2(@PathVariable UUID id) {
        var p = consultar.porId(id);
        return new PedidoV2(p.id(), p.estado(), p.total(), p.fechaEntregaEstimada());
    }
}
```

**Paso 3, anunciar el retiro de `v1`.** Un interceptor agrega los encabezados a toda respuesta bajo `/v1/`, así ningún método puede olvidarlos. Se registra en un `WebMvcConfigurer` con `registry.addInterceptor(new AvisoDeRetiroV1()).addPathPatterns("/v1/**")`:

```java
class AvisoDeRetiroV1 implements HandlerInterceptor {
    private static final String DEPRECATION =
            EncabezadosDeRetiro.deprecation(Instant.parse("2027-01-04T00:00:00Z"));
    private static final String SUNSET =
            EncabezadosDeRetiro.sunset(Instant.parse("2027-07-05T00:00:00Z"));

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        response.setHeader("Deprecation", DEPRECATION);
        response.setHeader("Sunset", SUNSET);
        response.setHeader(HttpHeaders.LINK, "</docs/migracion-a-v2>; rel=\"deprecation\"");
        return true;
    }
}
```

`EncabezadosDeRetiro` sí está compilada y ejecutada con JDK 21:

```java
final class EncabezadosDeRetiro {
    // IMF-fixdate (RFC 9110, 5.6.7): día con dos dígitos y zona "GMT".
    private static final DateTimeFormatter IMF_FIXDATE = DateTimeFormatter
            .ofPattern("EEE, dd MMM yyyy HH:mm:ss 'GMT'", Locale.US)
            .withZone(ZoneOffset.UTC);

    static String deprecation(Instant fecha) { return "@" + fecha.getEpochSecond(); }

    static String sunset(Instant fecha) { return IMF_FIXDATE.format(fecha); }
}
```

`DateTimeFormatter.RFC_1123_DATE_TIME` no sirve aquí: con la fecha del ejemplo produjo `Mon, 5 Jul 2027`, y el RFC 9110 exige el día con dos dígitos. Lo que recibe un cliente de `v1`:

```http
HTTP/1.1 200 OK
Content-Type: application/json
Deprecation: @1799020800
Sunset: Mon, 05 Jul 2027 00:00:00 GMT
Link: </docs/migracion-a-v2>; rel="deprecation"

{"id": "7f3c...", "estado": "ENVIADO", "total": 1250.00, "fechaEntregaEstimada": "2027-01-08"}
```

**Con Spring Framework 7 y Spring Boot 4** el soporte viene incluido. Configuras de dónde se lee la versión (encabezado, parámetro de consulta, segmento de la ruta o parámetro del tipo de contenido) con `configureApiVersioning` o con las propiedades `spring.mvc.apiversion.*`, y mapeas cada método con el atributo `version`, por ejemplo `@GetMapping(version = "2")`. Una versión no soportada o ausente, si es obligatoria, responde `400`. El `StandardApiVersionDeprecationHandler` incluido envía `Deprecation`, `Sunset` y `Link` según los RFC 9745 y 8594.

En C# con .NET 8, los grupos de rutas de Minimal APIs (`app.MapGroup("/v1/pedidos")`) cumplen el papel de las dos rutas, y un filtro del grupo puede agregar los mismos encabezados.

## Referencias

- Fowler, M. (2011). *Tolerant Reader*. <https://martinfowler.com/bliki/TolerantReader.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261124170140/https://martinfowler.com/bliki/TolerantReader.html)). Definición del lector tolerante, ejemplo con XPath, relación con la ley de Postel y riesgo de las clases generadas desde un esquema.
- Thomson, M. y Schinazi, D. (2023). *RFC 9413: Maintaining Robust Protocols*. <https://www.rfc-editor.org/rfc/rfc9413> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260417115811/https://www.rfc-editor.org/rfc/rfc9413)). Origen del principio de robustez en el RFC 760 (sección 2), extensiones (2.2), deterioro de los protocolos (4.1) e intolerancia virtuosa (5.1).
- Dalal, S. y Wilde, E. (2025). *RFC 9745: The Deprecation HTTP Response Header Field*. <https://www.rfc-editor.org/rfc/rfc9745> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20251017135628/https://www.rfc-editor.org/rfc/rfc9745)). Sintaxis y semántica de `Deprecation` (2.1), relación `deprecation` (3), relación con `Sunset` (4) y ausencia de cambio de comportamiento (1 y 5).
- Wilde, E. (2019). *RFC 8594: The Sunset HTTP Header Field*. <https://www.rfc-editor.org/rfc/rfc8594> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260514123619/https://www.rfc-editor.org/rfc/rfc8594)). Sintaxis de `Sunset` y su carácter de pista (sección 3).
- Fielding, R., Nottingham, M. y Reschke, J. (2022). *RFC 9110: HTTP Semantics*. <https://www.rfc-editor.org/rfc/rfc9110> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260520194653/https://www.rfc-editor.org/rfc/rfc9110)). Formato IMF-fixdate con el día en dos dígitos (5.6.7).
- Fielding, R., Nottingham, M. y Reschke, J. (2022). *RFC 9111: HTTP Caching*. <https://www.rfc-editor.org/rfc/rfc9111> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260430063305/https://www.rfc-editor.org/rfc/rfc9111)). Claves de caché con `Vary` (4.1).
- Freed, N., Klensin, J. y Hansen, T. (2013). *RFC 6838: Media Type Specifications and Registration Procedures*. <https://www.rfc-editor.org/rfc/rfc6838> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260510040106/https://www.rfc-editor.org/rfc/rfc6838)). Árbol de proveedor `vnd.` (3.2) y sufijos como `+json` (4.2.8).
- Spring (s. f.). *API Versioning* (Spring Framework 7.0 Reference). <https://docs.spring.io/spring/reference/7.0/web/webmvc-versioning.html> (consultado el 2026-12-17). Formas de resolver la versión, respuestas `400` y `StandardApiVersionDeprecationHandler` con los RFC 9745 y 8594.
- Spring (s. f.). *Mapping Requests*, sección *API Version* (Spring Framework 7.0 Reference). <https://docs.spring.io/spring/reference/7.0/web/webmvc/mvc-controller/ann-requestmapping.html> (consultado el 2026-12-17). Atributo `version`, versión fija y versión base, y la frase de que no hay una forma estándar de indicar la versión.
- Spring (2025). *Spring Boot 4.0 Release Notes*. <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261207022622/https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Release-Notes)). Spring Boot 4.0 usa Spring Framework 7.0 y configura el versionado con `spring.mvc.apiversion.*`.
- Spring (s. f.). *Customize the Jackson ObjectMapper* (Spring Boot 3.5 How-to Guides). <https://docs.spring.io/spring-boot/3.5/how-to/spring-mvc.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260202140048/https://docs.spring.io/spring-boot/3.5/how-to/spring-mvc.html)). Spring Boot desactiva `FAIL_ON_UNKNOWN_PROPERTIES`.
- FasterXML (s. f.). *DeserializationFeature* (jackson-databind 2.7 Javadoc). <https://javadoc.io/static/com.fasterxml.jackson.core/jackson-databind/2.7.0/com/fasterxml/jackson/databind/DeserializationFeature.html> (consultado el 2026-12-17). `FAIL_ON_UNKNOWN_PROPERTIES` está activo por defecto.

Última revisión: 2026-12-17
