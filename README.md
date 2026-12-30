# Tips de ingenieros

<p align="center">
  <img src=".github/assets/banner.svg" alt="Tips de ingenieros: ingeniería de software, con fuentes. Un martillo está por golpear un tornillo mientras el destornillador espera al lado, y una nota pregunta ¿cuándo no?" width="100%">
</p>

Referencia en español sobre ingeniería de software: estilos de arquitectura, principios de diseño, pruebas, datos, APIs, sistemas distribuidos, seguridad, operaciones, modelado de dominio, concurrencia, nube, fundamentos, rendimiento y prácticas de trabajo con Git. Cada página explica una idea con palabras propias, dice cuándo **no** conviene usarla y cita las fuentes originales para que puedas comprobar lo que afirma.

> **Estado:** el plan inicial de nueve apartados está completo y ya se sumaron modelado de dominio, concurrencia, nube, fundamentos y rendimiento, así que hoy son catorce. Las páginas se agregan o se corrigen de a una, por pull request.

## Para quién es

Para desarrolladores que ya programan y quieren entender por qué se recomiendan ciertas prácticas, no solo cómo aplicarlas. Los ejemplos de código usan Java 21 con Spring Boot 3.x y, cuando aporta, C# con .NET 8.

## Índice

| Carpeta | Contenido | Estado |
| --- | --- | --- |
| [`arquitectura/`](arquitectura/) | Capas, hexagonal, clean architecture, monolito modular, microservicios, CQRS, *vertical slice*, *event sourcing*, registros de decisiones de arquitectura (ADR) | Publicado |
| [`principios/`](principios/) | SOLID; DRY, KISS y YAGNI; composición sobre herencia; ley de Demeter y *Tell, Don't Ask*; patrones de diseño, manejo de errores, refactorización y *code smells* | Publicado |
| [`git/`](git/) | Conventional Commits, estrategias de ramas, *merge*, *rebase* y *squash*, code review, versionado semántico y *releases* | Publicado |
| [`pruebas/`](pruebas/) | Pirámide y trofeo, dobles de prueba, TDD, pruebas de contrato | Publicado |
| [`datos/`](datos/) | Transacciones y aislamiento, concurrencia optimista y pesimista, ORM y N+1, índices, migraciones de esquema, pool de conexiones, replicación y particionado | Publicado |
| [`apis/`](apis/) | REST y modelo de Richardson, idempotencia, paginación, versionado y compatibilidad, webhooks, límites de tasa y cuotas, REST, gRPC y GraphQL | Publicado |
| [`sistemas-distribuidos/`](sistemas-distribuidos/) | Outbox y eventos, sagas, timeouts, reintentos y circuit breaker, entrega de mensajes y colas de mensajes fallidos, CAP, PACELC y consistencia eventual | Publicado |
| [`seguridad/`](seguridad/) | Sesiones y JWT, autorización y BOLA, validación e inyección, OAuth 2.0 y PKCE, manejo de secretos, almacenamiento de contraseñas, CORS y política del mismo origen, dependencias y cadena de suministro | Publicado |
| [`operaciones/`](operaciones/) | Logs, métricas y trazas, caché, CI/CD y feature flags, SLI, SLO y alertas, health checks y apagado ordenado, despliegues canary y azul-verde | Publicado |
| [`modelado-de-dominio/`](modelado-de-dominio/) | Lenguaje ubicuo y contextos, entidades y objetos de valor, agregados, eventos de dominio | Publicado |
| [`concurrencia/`](concurrencia/) | Condiciones de carrera y memoria compartida, bloqueos y deadlocks, hilos virtuales, programación asíncrona | Publicado |
| [`nube/`](nube/) | Contenedores, la app de doce factores, infraestructura como código, escalado horizontal | Publicado |
| [`fundamentos/`](fundamentos/) | Complejidad asintótica, fechas y zonas horarias, dinero y decimales, Unicode | Publicado |
| [`rendimiento/`](rendimiento/) | Percentiles de latencia, pruebas de carga, perfilado en la JVM | Publicado |

## Cómo leer cada página

Todas las páginas siguen la misma estructura: el problema que resuelve la idea, la idea central, su estructura, cuándo no usarla, qué se gana y qué se pierde, confusiones frecuentes, un ejemplo y las referencias. Las páginas de arquitectura comparten un mismo dominio de ejemplo (un sistema de pedidos) para que puedas compararlas.

## Encontraste un error

Abre un issue con el formulario **Error de contenido** e indica la fuente que muestra el error. Las correcciones con fuente se priorizan.

## Contribuir

Lee [CONTRIBUTING.md](CONTRIBUTING.md). Ningún cambio entra a `main` sin un pull request con los checks en verde.

## Cómo citar

> Joako601 y Josspoot. *Tips de ingenieros*. GitHub, 2026. Licencia CC BY 4.0.

Indica la página concreta y, si puedes, el commit que consultaste.

## Licencia

- El texto y los diagramas están bajo [CC BY 4.0](LICENSE): puedes reutilizarlos y adaptarlos citando la fuente.
- Los fragmentos de código están bajo [MIT](LICENSE-CODE), para que puedas copiarlos en tus proyectos sin las condiciones de una licencia pensada para texto.

## Autores

- **Joaquin Uriona**, Backend Developer Jr. Coautoría del contenido. [GitHub](https://github.com/Joako601) · [LinkedIn](https://www.linkedin.com/in/joaquin-uriona-3b47133ab/)
- **Josue Poot Mateo**. Coautoría del contenido. [GitHub](https://github.com/Josspoot)
