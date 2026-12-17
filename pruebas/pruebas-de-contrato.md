# Pruebas de contrato

<!-- cspell:words Robinson Pact PactNet Groovy WireMock almacen -->

> **Tipo de página:** explicación. Te ayuda a entender qué comprueba una prueba de contrato entre dos servicios y cuándo conviene; no es un tutorial de Spring Cloud Contract ni de Pact.

## El problema

El servicio de pedidos le pregunta al servicio de inventario cuánto stock queda de un producto. Cada equipo tiene sus pruebas y todas pasan. Pedidos usa un [doble de prueba](dobles-de-prueba.md) que responde `{"productoId": "A-100", "disponible": 7}`. Inventario prueba su controlador y devuelve lo que su equipo cree correcto.

Un día inventario renombra `disponible` a `cantidad`. Sus pruebas se actualizan y pasan. Las de pedidos también pasan, porque el doble sigue respondiendo lo de antes. El error aparece recién cuando los dos servicios se encuentran en un entorno compartido, o en producción.

La forma clásica de detectarlo es una prueba de punta a punta con los dos servicios levantados. Es la que la [pirámide de pruebas](piramide-y-trofeo.md) recomienda tener en poca cantidad: lenta, frágil y difícil de diagnosticar. Con varios [microservicios](../arquitectura/microservicios.md), para probar uno hay que levantar varios.

## La idea central

Un **contrato** es el acuerdo sobre cómo se hablan dos servicios: qué petición manda el consumidor y qué forma tiene la respuesta del productor. Una **prueba de contrato** comprueba ese acuerdo por separado de cada lado, sin levantar los dos servicios juntos.

Ian Robinson describió en 2006, en un artículo publicado en el sitio de Martin Fowler, los **contratos guiados por el consumidor** (*consumer-driven contracts*). Distingue tres ideas:

- **Contrato del proveedor:** todo lo que el servicio ofrece. Es uno, completo y con autoridad.
- **Contrato del consumidor:** lo que un consumidor concreto espera del proveedor. Hay uno por consumidor y cada uno es parcial.
- **Contrato guiado por el consumidor:** el contrato del proveedor que surge de unir las expectativas de todos sus consumidores.

La propuesta de Robinson es que los consumidores expresen sus expectativas de forma ejecutable y que el proveedor las convierta en pruebas que corren en cada compilación. Así el proveedor sabe qué partes de su respuesta usa alguien y qué consumidores se rompen si cambia algo. Robinson dice proveedor; Spring Cloud Contract dice productor. En esta página son lo mismo.

Fowler llegó al mismo punto desde el otro lado en 2011, con la entrada *ContractTest*. Los dobles de prueba hacen rápidas las pruebas, pero pueden alejarse del servicio real sin que nadie lo note. Una prueba de contrato comprueba que el doble responde lo mismo que el servicio real, y le importa más el formato de la respuesta que los datos exactos.

## Cómo se estructura

El ciclo tiene dos lados que comparten un mismo artefacto:

```mermaid
flowchart LR
    C[Contrato: petición y respuesta esperadas] --> P[Productor: prueba generada contra su API real]
    C --> S[Stub generado a partir del contrato]
    S --> K[Consumidor: prueba contra el stub]
```

Si el productor cambia algo que el contrato fija, su prueba falla en su propia compilación, antes de desplegar. Si el consumidor espera algo que el contrato no promete, su prueba contra el *stub* falla. El *stub* es un doble de prueba, pero uno que el productor verificó.

Dos herramientas recorren este ciclo desde extremos distintos:

- **Spring Cloud Contract** parte del lado del productor. Los contratos se escriben en Groovy o YAML y viven en el repositorio del productor. Su plugin de Maven o de Gradle genera dos cosas: pruebas que heredan de una clase base que tú escribes, y *stubs* para WireMock, que se publican como un artefacto con el clasificador `stubs`. El consumidor los descarga y los levanta en sus pruebas con *Stub Runner* y la anotación `@AutoConfigureStubRunner`. Para un flujo guiado por el consumidor, la documentación propone que el consumidor escriba el contrato en un clon del repositorio del productor y lo proponga con un *pull request*.
- **Pact** parte del lado del consumidor. Su documentación lo define como una herramienta de pruebas de contrato guiadas por el consumidor y centrada en código. La prueba del consumidor corre contra un proveedor simulado y, al terminar, genera un *pact file* con cada interacción. Después, Pact reenvía esas peticiones al proveedor real y comprueba que cada respuesta contenga al menos lo esperado. El *Pact Broker*, de código abierto, guarda los contratos y los resultados de verificación, y responde si una versión se puede desplegar con su comando `can-i-deploy`.

## Cuándo no usarlo

- **Cuando un solo equipo despliega los dos lados juntos.** Si consumidor y productor viven en el mismo proceso o se despliegan a la vez, una prueba de integración en el mismo repositorio da la misma señal con menos maquinaria.
- **Para probar reglas de negocio.** La documentación de Spring Cloud Contract lo dice en forma explícita: los contratos no son el lugar para escribir funcionalidad de negocio. Un contrato que verifica cálculos de precios se rompe por cambios que no afectan a nadie.
- **Sin un lugar compartido para los contratos y los *stubs*.** Robinson advierte que el patrón necesita canales y convenciones compartidas entre equipos. Si los contratos viajan por correo, pronto dejan de reflejar lo que hace el código.
- **Para APIs públicas con consumidores desconocidos.** No puedes pedirle sus expectativas a quien no conoces. Ahí sirve más versionar la API y publicar su especificación.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| El productor detecta en su compilación que rompió a un consumidor | Un artefacto más que mantener y versionar entre equipos |
| *Stubs* que el productor verificó, en lugar de dobles escritos a mano | Coordinación: alguien tiene que acordar y revisar cada contrato |
| Menos pruebas de punta a punta, que son lentas y frágiles | No prueba red, configuración ni datos reales del entorno |
| Saber qué campos usa cada consumidor antes de cambiarlos | Robinson aclara que no elimina los cambios incompatibles: los hace visibles |

## Confusiones frecuentes

- **"Una prueba de contrato es una prueba de integración más corta."** No levanta los dos servicios juntos. Cada lado se prueba por separado contra el mismo contrato. Por eso no reemplaza del todo a una prueba de punta a punta del recorrido principal.
- **"Es lo mismo que validar contra un esquema OpenAPI."** Un esquema describe la interfaz completa del proveedor. La documentación de Pact habla de contrato por ejemplo: cada entrada es un par concreto de petición y respuesta, y solo cubre lo que el consumidor usa. El resto queda libre para cambiar.
- **"Si la prueba de contrato falla, hay que frenar el despliegue siempre."** Depende de quién la corre. En el lado del productor, sí: rompió una promesa. En la *ContractTest* que describe Fowler, que el consumidor corre contra el servicio real, Fowler sugiere no romper la compilación y abrir una tarea para revisar el cambio.
- **"Los contratos reducen el acoplamiento."** Robinson dice que no necesariamente. Lo que hacen es mostrar un acoplamiento que ya existía, para poder manejarlo.

## Ejemplo

El servicio de pedidos (consumidor) consulta `GET /productos/{id}/stock` en el servicio de inventario (productor). Usamos Spring Cloud Contract 4.3.4 con Spring Boot 3.5.16, Spring Cloud 2025.0.3, Maven y Java 21. Los fragmentos omiten los `import` y el `pom.xml`.

En inventario, el contrato va en `src/test/resources/contracts/pedidos/consultar_stock.yml`. Fija lo que pedidos usa: el identificador y que `disponible` sea un número entero, sin atarse al valor:

```yaml
description: El servicio de pedidos consulta el stock disponible de un producto
name: consultar_stock_de_un_producto
request:
  method: GET
  url: /productos/A-100/stock
response:
  status: 200
  headers:
    Content-Type: application/json
  body:
    productoId: "A-100"
    disponible: 7
  matchers:
    body:
      - path: $.disponible
        type: by_type
```

El `spring-cloud-contract-maven-plugin` se configura con `<testFramework>JUNIT5</testFramework>`, porque el valor por omisión es JUnit 4, y con `<baseClassForTests>` apuntando a esta clase:

```java
public abstract class ContratoBase {
    @BeforeEach
    void configurar() {
        RestAssuredMockMvc.standaloneSetup(new StockController());
    }
}
```

`mvn install` genera la clase `PedidosTest`, que hereda de `ContratoBase`. Este es su núcleo, recortado:

```java
ResponseOptions response = given().spec(request).get("/productos/A-100/stock");
assertThat(response.statusCode()).isEqualTo(200);
assertThatJson(parsedJson).field("['productoId']").isEqualTo("A-100");
assertThat((Object) parsedJson.read("$.disponible")).isInstanceOf(java.lang.Integer.class);
```

La misma ejecución produce un *mapping* de WireMock en JSON y el artefacto `inventario-0.0.1-SNAPSHOT-stubs.jar`. El controlador real devuelve además un campo `almacen` que el contrato no menciona, y la prueba pasa: inventario puede cambiar ese campo sin romper a pedidos. Cuando renombramos `disponible` a `cantidad`, la prueba generada falló con `PathNotFoundException: No results for path: $['disponible']`.

En pedidos, `ClienteDeInventario` llama a inventario con `RestClient` en la URL de la propiedad `inventario.url`. La prueba levanta el *stub* en el puerto 8090 a partir del artefacto del repositorio Maven local:

```java
@SpringBootTest(properties = "inventario.url=http://localhost:8090")
@AutoConfigureStubRunner(
        ids = "com.ejemplo:inventario:+:stubs:8090",
        stubsMode = StubRunnerProperties.StubsMode.LOCAL)
class ClienteDeInventarioTest {
    @Autowired
    ClienteDeInventario inventario;

    @Test
    void leeElStockDisponible() {
        assertEquals(7, inventario.disponible("A-100"));
    }
}
```

Los dos proyectos compilaron y sus pruebas pasaron con JDK 21. Con un puerto fijo, *Stub Runner* avisa que conviene usar puertos aleatorios. En un entorno real, `stubsMode` sería `REMOTE` y los *stubs* vendrían del repositorio de artefactos de la empresa.

Para C# existe PactNet, la implementación de Pact para .NET, con el mismo ciclo de prueba del consumidor y verificación del proveedor.

## Referencias

- Robinson, I. (2006). *Consumer-Driven Contracts: A Service Evolution Pattern*. <https://martinfowler.com/articles/consumerDrivenContracts.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261202091133/https://martinfowler.com/articles/consumerDrivenContracts.html)). Secciones *Provider Contracts*, *Consumer Contracts*, *Consumer-Driven Contracts*, *Implementation* y *Liabilities*.
- Fowler, M. (2011). *ContractTest*. <https://martinfowler.com/bliki/ContractTest.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261208031208/https://martinfowler.com/bliki/ContractTest.html)). Dobles que se alejan del servicio real, frecuencia de ejecución, qué hacer cuando falla y paso a contratos guiados por el consumidor.
- Spring (s. f.). *Introducing Spring Cloud Contract* y *Step-by-step Guide to Consumer Driven Contracts (CDC) with Contracts on the Producer Side* (Spring Cloud Contract 4.3 Reference). <https://docs.spring.io/spring-cloud-contract/reference/4.3/getting-started/introducing-spring-cloud-contract.html> (consultado el 2026-12-17) y <https://docs.spring.io/spring-cloud-contract/reference/4.3/getting-started/cdc.html> (consultado el 2026-12-17). Propósito, problemas de las pruebas de punta a punta, WireMock como servidor de *stubs* y advertencia sobre la lógica de negocio en los contratos. En la guía: el consumidor define el contrato en un clon del repositorio del productor y lo propone con un *pull request*; el productor es dueño de los contratos.
- Spring (s. f.). *A Three-second Tour* y *Stub Runner Core* (Spring Cloud Contract 4.3 Reference). <https://docs.spring.io/spring-cloud-contract/reference/4.3/getting-started/three-second-tour.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260510115129/https://docs.spring.io/spring-cloud-contract/reference/4.3/getting-started/three-second-tour.html)) y <https://docs.spring.io/spring-cloud-contract/reference/4.3/project-features-stubrunner/stub-runner-core.html> (consultado el 2026-12-17). Contratos en Groovy o YAML, directorio por omisión, clase base y `@AutoConfigureStubRunner` con `stubsMode`; formato de `ids` y valores de `StubsMode`.
- Spring (s. f.). *YML Schema* (Spring Cloud Contract 4.3 Reference). <https://docs.spring.io/spring-cloud-contract/reference/4.3/yml-schema.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260510121122/https://docs.spring.io/spring-cloud-contract/reference/4.3/yml-schema.html)). Claves `request`, `response` y `matchers`, y el tipo `by_type`.
- Spring (s. f.). *Maven Project* y *Gradle Project* (Spring Cloud Contract 4.3 Reference). <https://docs.spring.io/spring-cloud-contract/reference/4.3/maven-project.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260513221749/https://docs.spring.io/spring-cloud-contract/reference/4.3/maven-project.html)) y <https://docs.spring.io/spring-cloud-contract/reference/4.3/gradle-project.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260508155621/https://docs.spring.io/spring-cloud-contract/reference/4.3/gradle-project.html)). `baseClassForTests`, `testFramework` con JUnit 4 por omisión y directorios de contratos.
- Pact (s. f.). *Introduction* (documentación de Pact). <https://docs.pact.io/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261204103144/https://docs.pact.io/)). Pact como herramienta de pruebas de contrato guiadas por el consumidor, centrada en código, y contratos por ejemplo frente a un esquema estático.
- Pact (s. f.). *How Pact works*. <https://docs.pact.io/getting_started/how_pact_works> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261205061540/https://docs.pact.io/getting_started/how_pact_works)). Prueba del consumidor contra un proveedor simulado, *pact file* y verificación del proveedor.
- Pact (s. f.). *Introduction* (Pact Broker). <https://docs.pact.io/pact_broker> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261001124552/https://docs.pact.io/pact_broker)). Para qué sirve el *broker*, `can-i-deploy` y la matriz de versiones compatibles.
- Pact (s. f.). *Overview* (guía de implementación de .NET). <https://docs.pact.io/implementation_guides/net> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260720040256/https://docs.pact.io/implementation_guides/net)). PactNet, la implementación de Pact para .NET.

Última revisión: 2026-12-17
