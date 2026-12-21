# Manejo de errores

<!-- cspell:words Almacen Dalal codigo javac peticion println -->

> **Tipo de página:** explicación. Te ayuda a decidir cuándo un error es una excepción, cuándo es un resultado normal que la firma debe mostrar y cómo se comunica a quien llama; no es una referencia de la API de excepciones de Java o .NET.

## El problema

El *endpoint* que agrega productos al carrito falla de muchas maneras. El cliente manda "tres" en vez de 3. Pide 80 unidades cuando el límite es 50. Pide 40 cuando solo hay 30. Y a veces la base de existencias no responde. En el código actual, todos esos casos lanzan `RuntimeException` con un mensaje distinto, un `@ExceptionHandler` genérico los convierte en `500`, y el *log* tiene la misma línea para un usuario que se equivocó al escribir que para una base caída.

Los dos extremos fallan. Si todo es una excepción, la firma `int agregar(String sku, String cantidad)` no dice que la mitad de las veces el resultado esperado es un rechazo, y el control del flujo se vuelve saltos invisibles. Si nada es una excepción y todo devuelve códigos, cada llamada se llena de comprobaciones y basta olvidar una para perder el error.

## La idea central

La pregunta útil es quién puede hacer algo con el error y si es parte del comportamiento normal.

- **Errores esperados.** Datos inválidos, reglas de negocio que no se cumplen, recursos que no existen. Son parte del contrato: quien llama debe decidir qué hacer, y la firma debería mostrarlo. La guía de Microsoft sobre excepciones recomienda comprobar en el código las condiciones que ocurren con frecuencia y reservar las excepciones para lo que de verdad es excepcional, y pone como ejemplo `Int32.TryParse`, que devuelve si pudo convertir en vez de lanzar.
- **Errores inesperados.** La red cae, la base no responde, un invariante se rompe por un *bug*. Nadie en la ruta normal puede arreglarlos; lo correcto es dejarlos subir hasta un borde (el controlador, el consumidor de la cola) que decide qué ve el cliente y qué queda registrado.

En Java, el tutorial de Oracle sobre excepciones da la regla para la distinción entre excepciones comprobadas (*checked*) y no comprobadas: si es razonable esperar que quien llama se recupere, la excepción debería ser comprobada; si no puede hacer nada, no comprobada. Y advierte contra usar `RuntimeException` solo para no tener que declarar la excepción.

## Cómo se estructura

### Tres formas de expresar un error esperado

| Forma | Cómo se ve | Cuándo encaja |
| --- | --- | --- |
| Excepción comprobada | `Pedido cargar(long id) throws PedidoNoEncontrado` | Java, cuando quien llama puede y debe recuperarse |
| Tipo de resultado | `Resultado<Integer> validarCantidad(String texto)` | Validaciones y reglas con varios rechazos posibles |
| Valor ausente | `Optional<Pedido> buscar(long id)` | Cuando la única falla posible es "no hay" |

Desde Java 21, un tipo de resultado se escribe con una interfaz sellada y *records*; el `switch` con patrones obliga a tratar todos los casos y el compilador avisa si falta uno. En C# el equivalente es el patrón `TryXxx(out var valor)` o un tipo propio de resultado.

### Reglas para las excepciones

- **Conservar la causa.** Al envolver una excepción de bajo nivel en una del dominio, pásala como causa: el *stack trace* original es lo que permite diagnosticar. En C#, la guía de Microsoft explica que `throw;` vuelve a lanzar conservando la traza y `throw e;` la reinicia desde esa línea.
- **Atrapar donde se puede hacer algo.** Un `catch` que solo registra y vuelve a lanzar duplica líneas en el *log*; uno que traga la excepción esconde el fallo. Si en ese punto no hay decisión que tomar, deja que suba.
- **Un solo lugar traduce a la respuesta.** En una API HTTP, el borde convierte cada tipo de error en un código de estado y un cuerpo, en lugar de que cada método arme su propia respuesta. En Spring eso es un `@RestControllerAdvice`.
- **No filtrar detalles internos.** El cliente recibe un mensaje que le sirve; el *log* recibe la causa completa.

### Comunicar el error en una API: RFC 9457

El RFC 9457 (*Problem Details for HTTP APIs*, que reemplaza al RFC 7807) define un formato estándar para el cuerpo de un error, con el tipo de contenido `application/problem+json` y estos miembros:

| Miembro | Qué contiene |
| --- | --- |
| `type` | Una URI que identifica el tipo de problema; si falta, se entiende `about:blank` |
| `status` | El código de estado HTTP |
| `title` | Un resumen legible del tipo de problema, igual para todas sus ocurrencias |
| `detail` | Una explicación de esta ocurrencia concreta |
| `instance` | Una URI que identifica esta ocurrencia |

Spring Framework 6 trae la clase `ProblemDetail` con esos campos. Usar el formato evita que cada servicio invente el suyo y permite a los clientes distinguir errores por `type` en vez de comparar mensajes.

## Cuándo no usarlo

- **Tipos de resultado en todas las capas.** Si casi ningún método puede rechazar nada por reglas de negocio, envolver cada retorno en `Resultado` solo agrega ruido. Úsalo donde hay rechazos esperados.
- **Excepciones comprobadas para fallas de infraestructura** que nadie en la ruta normal puede resolver. Obligan a declarar `throws SQLException` en capas que no deberían saber que hay SQL.
- **`problem+json` dentro del código de dominio.** Es un formato de transporte HTTP; el dominio devuelve sus propios tipos y el borde los traduce.

## Qué se gana y qué se pierde

| Enfoque | Se gana | Se pierde |
| --- | --- | --- |
| Excepciones para lo inesperado | Código de la ruta normal limpio; un solo lugar decide la respuesta | El salto no se ve en la firma |
| Tipo de resultado para lo esperado | La firma dice qué puede fallar y el compilador exige tratarlo | Más tipos y más código en cada llamada |
| Excepciones comprobadas | El compilador obliga a decidir | Firmas que arrastran detalles de capas inferiores |
| Formato RFC 9457 | Clientes que distinguen errores por `type` | Definir y documentar los tipos de problema |

## Confusiones frecuentes

- **"Las excepciones son lentas, así que no hay que usarlas."** La guía de Microsoft recomienda evitarlas en condiciones frecuentes, no en general. Para lo realmente excepcional son la herramienta adecuada.
- **"Un `catch (Exception e)` en cada método hace el código robusto."** Lo hace silencioso. El error sigue ocurriendo, solo que ya nadie lo ve.
- **"Un error de validación es un `500`."** Un `500` dice que el servidor falló. Datos inválidos del cliente son un `4xx`, por lo general `400` o `422`, y el cuerpo debería decir qué corregir.
- **"`Optional` sirve para cualquier error."** `Optional` solo dice "hay o no hay". Si el rechazo tiene motivos distintos que quien llama debe distinguir, hace falta un tipo con esos motivos.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. Los errores esperados (cantidad que no es número, fuera de rango) son un `Resultado` sellado; la falta de existencias es un caso del `switch`; la base caída es una excepción no comprobada que conserva su causa y se atrapa en un solo lugar.

```java
import java.util.List;

public class ManejoDeErrores {

    // Errores esperados: forman parte del contrato y quien llama debe decidir qué hacer.
    sealed interface Resultado<T> permits Ok, Rechazo {}
    record Ok<T>(T valor) implements Resultado<T> {}
    record Rechazo<T>(String codigo, String detalle) implements Resultado<T> {}

    // Error inesperado: la base no responde. Nadie en la ruta normal puede arreglarlo.
    static class AlmacenNoDisponible extends RuntimeException {
        AlmacenNoDisponible(String mensaje, Throwable causa) {
            super(mensaje, causa); // se conserva la causa original
        }
    }

    static Resultado<Integer> validarCantidad(String texto) {
        int cantidad;
        try {
            cantidad = Integer.parseInt(texto.strip());
        } catch (NumberFormatException e) {
            return new Rechazo<>("cantidad-invalida", "La cantidad '" + texto + "' no es un número entero");
        }
        if (cantidad < 1 || cantidad > 50) {
            return new Rechazo<>("cantidad-fuera-de-rango", "La cantidad debe estar entre 1 y 50, llegó " + cantidad);
        }
        return new Ok<>(cantidad);
    }

    static int existencias(String sku) {
        try {
            if (sku.startsWith("X")) {
                throw new java.net.ConnectException("Connection refused"); // simula la base caída
            }
            return 30;
        } catch (java.io.IOException e) {
            throw new AlmacenNoDisponible("No se pudo leer existencias de " + sku, e);
        }
    }

    // Traduce un rechazo a un cuerpo application/problem+json (RFC 9457).
    static String problema(Rechazo<?> r, String instancia) {
        return """
                {"type": "https://example.com/problemas/%s", "title": "Pedido inválido", "status": 422,
                 "detail": "%s", "instance": "%s"}""".formatted(r.codigo(), r.detalle(), instancia);
    }

    static String agregarAlCarrito(String sku, String cantidadTexto) {
        return switch (validarCantidad(cantidadTexto)) {
            case Ok<Integer>(Integer cantidad) when cantidad > existencias(sku) ->
                    "409: solo hay " + existencias(sku) + " de " + sku;
            case Ok<Integer>(Integer cantidad) -> "201: " + cantidad + " x " + sku + " en el carrito";
            case Rechazo<Integer> r -> problema(r, "/carritos/7/lineas");
        };
    }

    public static void main(String[] args) {
        for (List<String> peticion : List.of(List.of("A-100", "3"), List.of("A-100", "tres"),
                List.of("A-100", "80"), List.of("A-100", "40"), List.of("X-200", "2"))) {
            try {
                System.out.println(agregarAlCarrito(peticion.get(0), peticion.get(1)));
            } catch (AlmacenNoDisponible e) {
                // Un solo lugar, en el borde, decide qué ve el cliente y qué queda en el log.
                System.out.println("503: servicio no disponible");
                System.out.println("  log: " + e.getMessage() + " <- causa: " + e.getCause());
            }
        }
    }
}
```

Salida:

```text
201: 3 x A-100 en el carrito
{"type": "https://example.com/problemas/cantidad-invalida", "title": "Pedido inválido", "status": 422,
 "detail": "La cantidad 'tres' no es un número entero", "instance": "/carritos/7/lineas"}
{"type": "https://example.com/problemas/cantidad-fuera-de-rango", "title": "Pedido inválido", "status": 422,
 "detail": "La cantidad debe estar entre 1 y 50, llegó 80", "instance": "/carritos/7/lineas"}
409: solo hay 30 de A-100
503: servicio no disponible
  log: No se pudo leer existencias de X-200 <- causa: java.net.ConnectException: Connection refused
```

Java no tiene un `TryParse`, así que `validarCantidad` atrapa `NumberFormatException` en el único lugar donde se convierte el texto y la transforma en un rechazo con código; fuera de ese método nadie más ve la excepción. El `switch` cubre `Ok` y `Rechazo`, y si se agregara un tercer caso a la interfaz sellada dejaría de compilar hasta tratarlo. La falla de la base viaja como `AlmacenNoDisponible` sin que `agregarAlCarrito` la mencione, y el `catch` de `main`, que hace el papel del borde, decide que el cliente ve un `503` y el *log* la causa original. Los rechazos salen como `application/problem+json` con los cinco miembros del RFC 9457; `example.com` es un dominio reservado para ejemplos.

## Referencias

- Microsoft (s. f.). *Best practices for exceptions*. Microsoft Learn. <https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261216095038/https://learn.microsoft.com/en-us/dotnet/standard/exceptions/best-practices-for-exceptions)). Sección "Handle common conditions to avoid exceptions" (`Int32.TryParse`) y diferencia entre `throw;` y `throw e;`.
- Nottingham, M., Wilde, E. y Dalal, S. (2023). *RFC 9457: Problem Details for HTTP APIs*. RFC Editor. <https://www.rfc-editor.org/rfc/rfc9457.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261207203520/https://www.rfc-editor.org/rfc/rfc9457.html)). Sección 3: formato y tipo `application/problem+json`; secciones 3.1.1 a 3.1.5: miembros `type`, `status`, `title`, `detail` e `instance`.
- Oracle (s. f.). *Unchecked Exceptions — The Controversy*. The Java Tutorials. <https://docs.oracle.com/javase/tutorial/essential/exceptions/runtime.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261103101703/https://docs.oracle.com/javase/tutorial/essential/exceptions/runtime.html)). Regla para elegir entre excepciones comprobadas y no comprobadas, y advertencia contra usar `RuntimeException` para no declarar.

Última revisión: 2026-12-21
