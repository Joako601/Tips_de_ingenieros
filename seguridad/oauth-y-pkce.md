# OAuth 2.0, PKCE y OpenID Connect

<!-- cspell:words Hardt Sakimura Agarwal Bradley Lodderstedt Labunets Fett Medeiros Mortimore PKCE OIDC UserInfo nonce oauth2Login oauth2ResourceServer issuer jwks jwt idp openid Pkce pkce desafio javac requireProofKey withPkce DefaultOAuth2AuthorizationRequestResolver OAuth2AuthorizationRequestCustomizers OAuth2AuthorizationRequestResolver ClientRegistrationRepository ClientRegistration clientSettings authorizationEndpoint authorizationRequestResolver setAuthorizationRequestCustomizer SecureRandom MessageDigest BASE64URL base64url redirección redirecciones resourceserver Customizer Charsets intercepción -->

> **Tipo de página:** explicación. Te ayuda a entender cómo una aplicación obtiene acceso a datos de un usuario sin conocer su contraseña y por qué hoy el flujo recomendado es el de código de autorización con PKCE; no es una guía de configuración de un proveedor concreto.

## El problema

Un cliente de la tienda usa una aplicación de seguimiento de envíos, hecha por otra empresa, que quiere leer sus pedidos de la API de pedidos. La forma ingenua es que el cliente le entregue su usuario y contraseña de la tienda.

El RFC 6749 enumera lo que sale mal con eso. La aplicación de terceros guarda la contraseña, casi siempre en claro. Obtiene acceso a toda la cuenta, sin límite de alcance ni de tiempo. El cliente no puede quitarle el acceso a esa aplicación sin cambiar la contraseña para todas. Y si alguien compromete a esa aplicación, se lleva la contraseña y todos los datos.

## La idea central

**OAuth 2.0** separa dos cosas: quien es dueño de los datos y quien los usa. En lugar de la contraseña, la aplicación recibe un **token de acceso**: una credencial distinta, con un alcance (*scope*) y una vida limitados, que emite un servidor de autorización con el permiso del dueño.

El RFC 6749 (sección 1.1) define cuatro roles:

| Rol | Qué es | En el dominio de pedidos |
| --- | --- | --- |
| Propietario del recurso (*resource owner*) | Quien puede conceder acceso; si es una persona, el usuario final | El cliente de la tienda |
| Servidor de recursos (*resource server*) | Aloja los datos protegidos y acepta peticiones con token de acceso | La API de pedidos |
| Cliente (*client*) | La aplicación que pide los datos en nombre del propietario | La aplicación de seguimiento o la web de la tienda |
| Servidor de autorización (*authorization server*) | Autentica al propietario, obtiene su permiso y emite los tokens | El proveedor de identidad |

El RFC también distingue dos tipos de cliente (sección 2.1). Un cliente **confidencial** puede guardar un secreto, como una aplicación web que corre en un servidor. Un cliente **público** no puede: una aplicación móvil o una aplicación de una sola página en el navegador, cuyo código está en manos del usuario.

**PKCE** (*Proof Key for Code Exchange*, RFC 7636) añade una prueba de que quien canjea el código de autorización es la misma instancia que lo pidió. **OpenID Connect** añade, encima de OAuth 2.0, una forma estándar de saber **quién** es el usuario.

## Cómo se estructura

El flujo de **código de autorización** (sección 4.1 del RFC 6749), con PKCE añadido:

```mermaid
sequenceDiagram
    participant U as Navegador del cliente
    participant C as Aplicación (cliente)
    participant AS as Servidor de autorización
    participant API as API de pedidos
    C->>C: genera code_verifier y calcula code_challenge
    C->>U: redirige a /authorize con client_id, redirect_uri, scope, state y code_challenge
    U->>AS: el usuario inicia sesión y acepta
    AS->>U: redirige a redirect_uri con code y state
    U->>C: entrega code y state
    C->>AS: POST /token con code, code_verifier y credenciales del cliente
    AS->>AS: comprueba que el code_verifier corresponde al code_challenge
    AS-->>C: token de acceso (y opcionalmente refresh token)
    C->>API: GET /pedidos con Authorization: Bearer
    API-->>C: pedidos del usuario
```

La petición de autorización lleva `response_type=code` y un `state`, que el RFC 6749 recomienda contra la falsificación de peticiones entre sitios (CSRF). El servidor devuelve un **código de autorización** de un solo uso, y el cliente lo canjea con `grant_type=authorization_code` en una petición de servidor a servidor, que no pasa por el navegador.

**Por qué PKCE.** El código viaja por el navegador, y ahí se puede interceptar. El RFC 7636 describe el ataque original: en un teléfono, una aplicación maliciosa registra el mismo esquema de URI que la aplicación legítima, recibe el código y lo canjea. PKCE lo impide así:

- Antes de empezar, el cliente genera un `code_verifier`: una cadena aleatoria de alta entropía, de 43 a 128 caracteres. El RFC recomienda codificar en *base64url* 32 bytes aleatorios.
- En la petición de autorización envía solo el `code_challenge`. Con el método `S256`, es el *base64url* del SHA-256 del verificador. El RFC exige `S256` a todo cliente que pueda calcularlo; `plain`, que envía el verificador tal cual, queda para quien no pueda.
- Al canjear el código, el cliente envía el `code_verifier`. El servidor lo transforma y lo compara con el desafío guardado. Si no coinciden, responde `invalid_grant`.

Quien intercepta el código no tiene el verificador, porque nunca pasó por el navegador. El RFC 9700 (sección 4.5) añade otro ataque que PKCE frena: la **inyección del código**, en la que el atacante mete un código robado en su propia sesión con el cliente para quedar enlazado a los datos de la víctima.

**PKCE para todos.** El RFC 9700, buenas prácticas actuales de seguridad de OAuth 2.0 (enero de 2025), exige PKCE a los clientes públicos y lo recomienda a los confidenciales (sección 2.1.1). Dice que, aunque PKCE nació para aplicaciones nativas, el consejo aplica a todo tipo de cliente, incluidas las aplicaciones web. Los servidores de autorización deben soportarlo. Como alternativa para clientes confidenciales de OpenID Connect, el RFC admite el `nonce` con precauciones adicionales.

**Flujos desaconsejados.** El RFC 9700 dice que los clientes no deberían usar el flujo **implícito** (`response_type=token`), que entrega el token de acceso directamente en la redirección (sección 2.1.2): ese token puede filtrarse y repetirse, y no hay forma estándar de atarlo a un cliente. El flujo de **contraseña del propietario** (*resource owner password credentials*) no debe usarse (sección 2.4): vuelve a poner la contraseña en manos del cliente y no encaja con la autenticación en varios pasos.

**OpenID Connect.** OAuth 2.0 entrega permiso para acceder a recursos; no dice al cliente quién es el usuario. OpenID Connect Core 1.0 lo define como una capa de identidad sobre OAuth 2.0. El cliente pide el alcance `openid` y, además del token de acceso, recibe un **ID Token**: un JWT con el emisor (`iss`), el sujeto (`sub`), la audiencia (`aud`, que debe incluir el `client_id`), la expiración (`exp`) y la hora de emisión (`iat`). El cliente valida ese token (sección 3.1.3.7) antes de dar por autenticado al usuario. Cómo se valida un JWT en general está en [sesiones y JWT](sesiones-y-jwt.md).

## Cuándo no usarlo

- **Una aplicación web que solo habla con tu propio servidor y gestiona sus propios usuarios.** No hay nada que delegar. Una sesión con cookie, como en [sesiones y JWT](sesiones-y-jwt.md), cubre el caso con menos piezas.
- **OAuth 2.0 a secas para el inicio de sesión con un proveedor externo.** Lo que necesitas es OpenID Connect: pide `openid` y valida el ID Token.
- **El flujo implícito o el de contraseña en un sistema nuevo.** El RFC 9700 los desaconseja; usa código de autorización con PKCE.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| El cliente nunca ve la contraseña del usuario | Una pieza más que operar: el servidor de autorización |
| Acceso con alcance y vida limitados, distinto para cada aplicación | Más redirecciones y más estados de error que manejar |
| Un código interceptado no sirve sin el `code_verifier` | Hay que comprobar que el proveedor soporta PKCE y `S256` |
| Con OpenID Connect, un inicio de sesión estándar entre aplicaciones | Validar bien el ID Token y el token de acceso es responsabilidad tuya |

## Confusiones frecuentes

- **"OAuth 2.0 sirve para iniciar sesión."** OAuth 2.0 delega acceso a recursos. Saber quién es el usuario es lo que añade OpenID Connect con el ID Token. En nuestra lectura, usar un token de acceso como prueba de identidad es un error: ese token está pensado para el servidor de recursos, no para el cliente.
- **"PKCE es solo para aplicaciones móviles."** Así nació, y el título del RFC 7636 habla de clientes públicos. El RFC 9700 lo extiende a todos los clientes, incluidas las aplicaciones web con secreto.
- **"Con PKCE ya no hace falta el `client_secret`."** Un cliente confidencial sigue autenticándose al canjear el código. PKCE prueba que el canje viene de quien inició el flujo; el secreto prueba qué aplicación es.
- **"Con PKCE ya no hace falta `state`."** El RFC 9700 permite apoyarse en PKCE contra CSRF solo si el cliente comprobó que el servidor de autorización lo soporta. Si no, exige un `state` de un solo uso atado al navegador.
- **"El ID Token sirve para llamar a la API."** El ID Token tiene como audiencia al cliente. La API espera un token de acceso emitido para ella.
- **"Un token válido basta para devolver cualquier pedido."** El token dice quién llama y con qué alcance. Que el pedido sea suyo hay que comprobarlo aparte, como explica [autorización y BOLA](autorizacion-y-bola.md).

## Ejemplo

Dominio de pedidos con Java 21. La web de la tienda es un cliente confidencial con Spring Security, y la API de pedidos es un servidor de recursos. Usamos Spring Security 6.5, la versión que incluye Spring Boot 3.5. La configuración de Spring es ilustrativa y no está compilada: omite los `import`, las dependencias y el resto de la aplicación.

La web de la tienda se registra con el proveedor. Con `issuer-uri`, Spring descubre los *endpoints* del proveedor a partir de su documento de configuración de OpenID Connect:

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          idp:
            client-id: web-tienda
            client-secret: ${IDP_CLIENT_SECRET}
            authorization-grant-type: authorization_code
            scope: openid, profile, pedidos
        provider:
          idp:
            issuer-uri: https://idp.example.com
```

En Spring Security 6.5, PKCE se usa de forma automática solo en clientes públicos: sin `client-secret` y con `client-authentication-method: none`, o con `ClientRegistration.clientSettings.requireProofKey` en `true`. Para un cliente confidencial como este, si el proveedor lo admite, la documentación indica que puedes activarlo con `OAuth2AuthorizationRequestCustomizers.withPkce()`:

```java
@Bean
SecurityFilterChain web(HttpSecurity http, ClientRegistrationRepository registros) throws Exception {
    var resolver = new DefaultOAuth2AuthorizationRequestResolver(registros, "/oauth2/authorization");
    resolver.setAuthorizationRequestCustomizer(OAuth2AuthorizationRequestCustomizers.withPkce());
    http
        .authorizeHttpRequests(authorize -> authorize.anyRequest().authenticated())
        .oauth2Login(oauth2 -> oauth2
            .authorizationEndpoint(endpoint -> endpoint.authorizationRequestResolver(resolver)));
    return http.build();
}
```

La API de pedidos valida tokens JWT. Con `issuer-uri`, Spring obtiene las claves públicas del proveedor y comprueba la firma, `exp`, `nbf` e `iss`. La audiencia (`aud`) no se valida por defecto; se añade con `audiences`:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://idp.example.com
          audiences: api-pedidos
```

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(authorize -> authorize
            .requestMatchers("/pedidos/**").hasAuthority("SCOPE_pedidos")
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(Customizer.withDefaults()));
    return http.build();
}
```

Spring convierte cada alcance del token en una autoridad con el prefijo `SCOPE_`. Usamos la forma con lambdas: Spring Security 7.0 eliminó `and()` del DSL de `HttpSecurity`, así que la cadena `oauth2ResourceServer().jwt()` sin lambda no sirve al actualizar.

El cálculo del desafío sí está comprobado: este fragmento se compiló con `javac` de OpenJDK 21 y se ejecutó. Con el verificador del apéndice B del RFC 7636 produce el desafío que trae el RFC, `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM`. Un verificador nuevo sale de 32 bytes de `SecureRandom` codificados igual, y mide 43 caracteres.

```java
private static final Base64.Encoder BASE64URL = Base64.getUrlEncoder().withoutPadding();

static String desafioS256(String verificador) throws NoSuchAlgorithmException {
    var hash = MessageDigest.getInstance("SHA-256")
            .digest(verificador.getBytes(StandardCharsets.US_ASCII));
    return BASE64URL.encodeToString(hash);
}
```

## Referencias

- Hardt, D. (ed.) (2012). *RFC 6749: The OAuth 2.0 Authorization Framework*. <https://www.rfc-editor.org/rfc/rfc6749> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260516071110/https://www.rfc-editor.org/rfc/rfc6749)). Sección 1: problemas de compartir la contraseña; 1.1: roles; 2.1: clientes confidenciales y públicos; 4.1: flujo de código de autorización y sus parámetros.
- Sakimura, N. (ed.), Bradley, J. y Agarwal, N. (2015). *RFC 7636: Proof Key for Code Exchange by OAuth Public Clients*. <https://www.rfc-editor.org/rfc/rfc7636> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260429021643/https://www.rfc-editor.org/rfc/rfc7636)). Sección 1: ataque de intercepción del código; 4.1 a 4.6: `code_verifier`, `code_challenge`, `S256` y `plain`, verificación; apéndice B: ejemplo de `S256`.
- Lodderstedt, T., Bradley, J., Labunets, A. y Fett, D. (2025). *RFC 9700: Best Current Practice for OAuth 2.0 Security*. <https://www.rfc-editor.org/rfc/rfc9700> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260516162557/https://www.rfc-editor.org/rfc/rfc9700)). Sección 2.1: CSRF, `state`, PKCE y `nonce`; 2.1.1: PKCE para todos los clientes y `S256`; 2.1.2: flujo implícito; 2.4: flujo de contraseña; 4.5: inyección del código.
- Sakimura, N., Bradley, J., Jones, M., de Medeiros, B. y Mortimore, C. (2023). *OpenID Connect Core 1.0 incorporating errata set 2*. OpenID Foundation. <https://openid.net/specs/openid-connect-core-1_0.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261216070230/https://openid.net/specs/openid-connect-core-1_0.html)). Sección 1: capa de identidad sobre OAuth 2.0; 2: ID Token y sus afirmaciones; 3.1.2.1: alcance `openid`; 3.1.3.7: validación del ID Token.
- Spring (s. f.). *Authorization Grant Support* (Spring Security 6.5). <https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/client/authorization-grants.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20251210081251/https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/client/authorization-grants.html)). Cuándo se usa PKCE de forma automática, `withPkce()` para clientes confidenciales y personalización con `DefaultOAuth2AuthorizationRequestResolver`.
- Spring (s. f.). *OAuth 2.0 Login, Core Configuration* (Spring Security 6.5). <https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/login/core.html> (consultado el 2026-12-17). Propiedades `spring.security.oauth2.client.*`, descubrimiento con `issuer-uri` y `oauth2Login`.
- Spring (s. f.). *OAuth 2.0 Resource Server JWT* (Spring Security 6.5). <https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/jwt.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20251208215159/https://docs.spring.io/spring-security/reference/6.5/servlet/oauth2/resource-server/jwt.html)). `issuer-uri`, validación de firma, `exp`, `nbf` e `iss`, `audiences` y el prefijo `SCOPE_`.
- Spring (s. f.). *What's New in Spring Security 7.0*. <https://docs.spring.io/spring-security/reference/7.0/whats-new.html> (consultado el 2026-12-17). Eliminación de `and()` del DSL de `HttpSecurity`.
- Spring (s. f.). *Spring Boot 3.5 Release Notes*. <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.5-Release-Notes> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260810090107/https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.5-Release-Notes)). Spring Boot 3.5 usa Spring Security 6.5.

Última revisión: 2026-12-17
