# REST, gRPC y GraphQL

<!-- cspell:words Charsets Tamanos cachés javac leido println protobuf protoc serializa -->

> **Tipo de página:** explicación. Te ayuda a decidir qué estilo de API conviene según quién la consume y cómo; no es un tutorial de ninguno de los tres.

## El problema

El servicio de pedidos tiene tres tipos de clientes. Una aplicación móvil necesita en una pantalla el pedido, sus líneas, el nombre de cada producto y el estado del envío, y hoy hace cuatro peticiones para armarla. El servicio de facturación, interno, lo llama miles de veces por minuto y solo quiere datos rápidos y un contrato estricto. Y unos socios externos integran sus sistemas con una API pública que tiene que durar años sin romperse.

Una sola API REST puede atender a los tres, pero no siempre es lo más cómodo para cada uno. gRPC y GraphQL nacieron para casos concretos, y cada uno trae costos que REST no tiene.

## La idea central

- **REST** modela la API como recursos con URL propias, manipulados con los verbos y códigos de HTTP. Su ventaja es que reutiliza todo lo que ya entiende HTTP: cachés, códigos de estado, herramientas. [REST y el modelo de Richardson](rest-y-richardson.md) lo detalla.
- **gRPC** modela la API como funciones remotas. El contrato se escribe en un archivo `.proto` con Protocol Buffers, y de ahí se genera código cliente y servidor para cada lenguaje; el cliente llama al método remoto "como si fuera un objeto local", en palabras de la documentación de gRPC.
- **GraphQL** modela la API como un grafo de tipos con un solo punto de entrada. La documentación lo define como un lenguaje de consultas para APIs y un entorno que resuelve esas consultas con tus datos: el cliente pide exactamente los campos que quiere, en una sola petición.

## Cómo se estructura

La misma operación, "dame el pedido 81234 con sus líneas", en los tres estilos:

```http
GET /pedidos/81234 HTTP/1.1
Accept: application/json
```

```proto
service Pedidos {
  rpc ObtenerPedido (ObtenerPedidoRequest) returns (Pedido);
}

message ObtenerPedidoRequest {
  int64 id = 1;
}
```

```graphql
query {
  pedido(id: 81234) {
    cliente
    lineas { sku cantidad }
  }
}
```

### REST

Cada recurso tiene su URL y la respuesta dice con el código de estado qué pasó. La URL funciona como identificador global, y la documentación de GraphQL reconoce que eso es lo que permite a los clientes y a las cachés HTTP reutilizar respuestas. El costo aparece en clientes con pantallas que combinan muchos recursos: o hacen varias peticiones, o el servidor crea *endpoints* a la medida de cada pantalla.

### gRPC

- **Contrato y código generado.** El `.proto` es la fuente de verdad, y `protoc` con el *plugin* de cada lenguaje genera los tipos y los *stubs*. Un cambio incompatible en el contrato se nota al compilar.
- **Formato binario.** La documentación de Protocol Buffers lo compara con JSON, pero más pequeño y más rápido. Los mensajes no se describen a sí mismos: sin el `.proto` los bytes solo dicen "campo 2, texto", y por la misma razón un número de campo borrado no se reutiliza nunca (se declara `reserved`).
- **Cuatro formas de llamada:** unaria (una petición, una respuesta), *streaming* del servidor, *streaming* del cliente y bidireccional.
- ***Deadlines* y cancelación.** El cliente declara cuánto está dispuesto a esperar; al vencerse, la llamada termina con `DEADLINE_EXCEEDED`. La documentación advierte que cancelar no deshace lo que el servidor ya cambió.
- **Transporte.** Según las preguntas frecuentes de gRPC, en la red sigue casi siempre la semántica de HTTP sobre HTTP/2, y permite *streaming* bidireccional completo. Desde un navegador se usa a través de gRPC-Web.

### GraphQL

- **Un solo *endpoint*.** La documentación recomienda servirlo en una URL, por lo general `/graphql`. Las consultas pueden ir por `GET`, pero las mutaciones solo por `POST`.
- **El esquema es el contrato.** Cada campo tiene un tipo y un *resolver* que sabe obtenerlo.
- **Errores parciales.** Una respuesta puede traer datos y errores a la vez; con el tipo `application/graphql-response+json`, la documentación indica responder `2xx` cuando hay datos, aunque haya errores en algunos campos.
- **Rendimiento a cargo del servidor.** Como el cliente decide la forma de la consulta, la documentación de GraphQL advierte del problema N+1 en los *resolvers* (que se resuelve agrupando cargas, con herramientas como DataLoader) y recomienda controlar la demanda: paginación, límites de profundidad y anchura, y análisis de complejidad de cada consulta.

| | REST | gRPC | GraphQL |
| --- | --- | --- | --- |
| Unidad | Recurso con URL | Método de un servicio | Campo de un tipo |
| Contrato | Opcional (OpenAPI) | Obligatorio (`.proto`) | Obligatorio (esquema) |
| Formato habitual | JSON | Protocol Buffers | JSON |
| Caché HTTP | Directa, por URL | No aplica | Hay que construirla con identificadores |
| Navegador | Directo | Con gRPC-Web | Directo |
| Cliente decide los campos | No | No | Sí |

## Cuándo no usarlo

- **gRPC para una API pública consumida desde navegadores o por terceros que no controlas.** Cada consumidor necesita el `.proto` y herramientas de generación, y el navegador necesita un intermediario.
- **GraphQL para un servicio con pocos clientes y consultas fijas.** El esquema, los *resolvers*, el control de complejidad y la caché propia son trabajo que una API REST no pide.
- **REST para comunicación interna de alto volumen con *streaming*.** Se puede, pero se acaba reinventando a mano contratos, generación de clientes y flujos que gRPC ya trae.
- **Cambiar de estilo para resolver un problema de diseño.** Una API REST con recursos mal elegidos se vuelve un esquema GraphQL mal elegido.

## Qué se gana y qué se pierde

| Estilo | Se gana | Se pierde |
| --- | --- | --- |
| REST | Caché HTTP, herramientas universales, fácil de explorar | Varias peticiones por pantalla o *endpoints* a la medida |
| gRPC | Contrato estricto, código generado, mensajes pequeños, *streaming* y *deadlines* | Legibilidad de los mensajes, soporte directo en navegador, depurar con `curl` |
| GraphQL | El cliente pide justo lo que necesita en una petición | Caché HTTP, consultas costosas que hay que limitar, N+1 en los *resolvers* |

## Confusiones frecuentes

- **"GraphQL reemplaza a REST."** Resuelve el problema de clientes con necesidades de datos muy distintas. Para una API de pocos recursos y clientes conocidos, agrega complejidad.
- **"gRPC es más rápido, así que siempre conviene."** El ahorro de bytes y de análisis importa con mucho tráfico entre servicios. Para una API con unas cuantas peticiones por segundo, lo que pesa más es la red y la base.
- **"Con GraphQL no hay versionado."** La práctica es evolucionar el esquema agregando campos y marcando los viejos como obsoletos, pero eso sigue siendo gestionar cambios. [Versionado y compatibilidad](versionado-y-compatibilidad.md) aplica igual.
- **"Un error de GraphQL viene con código 4xx o 5xx."** No necesariamente: una respuesta con datos parciales y una lista de errores puede llegar con `200`. El cliente tiene que revisar el campo `errors`.

## Ejemplo

Java 21 con Protocol Buffers 4.37.1 (`protoc` 37.1 y `protobuf-java` 4.37.1, de Maven Central). Comprobado: `pedido.proto` compilado con `protoc --java_out`, el código generado y `Tamanos.java` compilados con `javac` de OpenJDK 21.0.13 y ejecutados. El ejemplo serializa el mismo pedido en JSON y en Protocol Buffers y compara tamaños.

```proto
syntax = "proto3";

package tienda;

option java_package = "mx.tienda.proto";
option java_multiple_files = true;

message Pedido {
  int64 id = 1;
  string cliente = 2;
  repeated Linea lineas = 3;
  reserved 4;            // número de un campo borrado: no se vuelve a usar
}

message Linea {
  string sku = 1;
  int32 cantidad = 2;
  int64 precio_centavos = 3;
}
```

```java
import mx.tienda.proto.Linea;
import mx.tienda.proto.Pedido;

import java.nio.charset.StandardCharsets;

public class Tamanos {

    public static void main(String[] args) throws Exception {
        Pedido pedido = Pedido.newBuilder()
                .setId(81234)
                .setCliente("ana@example.com")
                .addLineas(Linea.newBuilder().setSku("A-100").setCantidad(2).setPrecioCentavos(15990))
                .addLineas(Linea.newBuilder().setSku("B-205").setCantidad(1).setPrecioCentavos(4950))
                .build();

        // El mismo pedido en JSON, como lo devolvería una API REST.
        String json = """
                {"id":81234,"cliente":"ana@example.com","lineas":[\
                {"sku":"A-100","cantidad":2,"precioCentavos":15990},\
                {"sku":"B-205","cantidad":1,"precioCentavos":4950}]}""";

        byte[] binario = pedido.toByteArray();
        System.out.println("JSON:     " + json.getBytes(StandardCharsets.UTF_8).length + " bytes");
        System.out.println("Protobuf: " + binario.length + " bytes");

        // Del otro lado se necesita el mismo .proto para interpretar los bytes.
        Pedido leido = Pedido.parseFrom(binario);
        System.out.println("Leído:    " + leido.getCliente() + ", " + leido.getLineasCount() + " líneas");

        // Sin el .proto, los bytes solo dicen "campo 2, texto"; los nombres no viajan.
        System.out.println("Bytes 0-12: " + hex(binario, 13));
    }

    static String hex(byte[] bytes, int cuantos) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < cuantos; i++) {
            sb.append(String.format("%02x ", bytes[i]));
        }
        return sb.toString().strip();
    }
}
```

Salida:

```text
JSON:     154 bytes
Protobuf: 49 bytes
Leído:    ana@example.com, 2 líneas
Bytes 0-12: 08 d2 fa 04 12 0f 61 6e 61 40 65 78 61
```

El mismo pedido ocupa 154 bytes en JSON y 49 en Protocol Buffers, menos de un tercio. La diferencia sale de que JSON repite los nombres de los campos en cada objeto y escribe los números como texto, mientras que Protocol Buffers manda el número de campo y un valor compacto. Los primeros bytes lo muestran: `08` es "campo 1, entero", `d2 fa 04` es 81234 codificado en tres bytes, `12` es "campo 2, texto", `0f` es la longitud (15) y siguen las letras de `ana@exa...`. El nombre `cliente` no viaja: el receptor lo conoce porque tiene el mismo `.proto`. Por eso los mensajes son pequeños y por eso no se pueden leer sin el contrato.

## Referencias

- gRPC Authors (s. f.). *Core concepts, architecture and lifecycle*. gRPC. <https://grpc.io/docs/what-is-grpc/core-concepts/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261217053625/https://grpc.io/docs/what-is-grpc/core-concepts/)). Secciones "Service definition" (cuatro tipos de método), "Deadlines/Timeouts" y "Cancelling an RPC".
- gRPC Authors (s. f.). *FAQ*. gRPC. <https://grpc.io/docs/what-is-grpc/faq/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261217051308/https://grpc.io/docs/what-is-grpc/faq/)). Preguntas "Can I use it in the browser?", "Why is gRPC better than any binary blob over HTTP/2?" y "Why is gRPC better/worse than REST?".
- GraphQL Foundation (s. f.). *Caching*. GraphQL. <https://graphql.org/learn/caching/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261121141248/https://graphql.org/learn/caching/)). La URL como identificador global en REST y los identificadores globales como alternativa en GraphQL.
- GraphQL Foundation (s. f.). *Learn GraphQL*. GraphQL. <https://graphql.org/learn/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219051725/https://graphql.org/learn/)). Definición de GraphQL como lenguaje de consultas y entorno de ejecución.
- GraphQL Foundation (s. f.). *Performance*. GraphQL. <https://graphql.org/learn/performance/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261113115606/https://graphql.org/learn/performance/)). Problema N+1 en los *resolvers*, agrupación de cargas y control de la demanda.
- GraphQL Foundation (s. f.). *Serving over HTTP*. GraphQL. <https://graphql.org/learn/serving-over-http/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219051725/https://graphql.org/learn/serving-over-http/)). Un solo *endpoint*, uso de `GET` y `POST`, y códigos de estado con `application/graphql-response+json`.
- Google (s. f.). *Overview*. Protocol Buffers Documentation. <https://protobuf.dev/overview/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219040230/https://protobuf.dev/overview/)). Comparación con JSON, mensajes que no se describen a sí mismos y números de campo que no se reutilizan.

Última revisión: 2026-12-21
