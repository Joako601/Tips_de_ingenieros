# Manejo de secretos

<!-- cspell:words OWASP Wiggins HashiCorp Vault Secrets Manager gitleaks Gitleaks configtree datasource postgresql pedidos_app Kubernetes sidecar OIDC hook push scanning filter-repo forks fork CommandLineRunner DataSourceProperties AddKeyPerFile compose Dockerfile ARG ENV revocar revocarlo rotación rotar despliegue desplegar orquestador montado montados reescribir enmascarar comprobarCredenciales vault reescritura jdbc println -->

> **Tipo de página:** explicación. Te ayuda a decidir dónde vive un secreto, cómo llega a la aplicación y qué hacer si se filtra; no es una guía de un gestor de secretos concreto.

## El problema

La aplicación de pedidos necesita la contraseña de su base de datos. Para que funcione en local, alguien la escribe en `application.yml` y hace commit. Días después la borra en otro commit. La contraseña sigue ahí: cualquiera con un clon la ve con `git log -p`. GitHub advierte que no puedes quitar un dato de los clones que otras personas ya tienen, y que si el commit llegó a un *fork* seguirá accesible desde ese *fork*.

Un **secreto** es cualquier valor que da acceso por sí solo: contraseñas, claves de API, *tokens*, claves privadas. El repositorio no es el único sitio donde se escapan:

- **En la imagen de contenedor.** La documentación de Docker dice que los argumentos de construcción y las variables de entorno no son adecuados para pasar secretos, porque quedan en la imagen final.
- **En los [registros](../operaciones/logs-metricas-y-trazas.md).** OWASP advierte que las variables de entorno suelen ser accesibles para todos los procesos y pueden acabar en registros o volcados del sistema. Una línea que imprime la configuración al arrancar basta para filtrar la contraseña. OWASP pide enmascarar o cifrar para que un secreto nunca se registre en texto plano.

## La idea central

La hoja de OWASP sobre manejo de secretos reúne las prácticas en un ciclo de vida. Las resumimos en cuatro ideas:

1. **El secreto no vive con el código.** Vive en un gestor de secretos y llega a la aplicación al desplegar o al arrancar. The Twelve-Factor App propone una prueba: si pudieras publicar el código ahora mismo sin exponer ninguna credencial, la configuración está bien separada.
2. **El secreto dura poco.** Se rota con una frecuencia acorde a su privilegio y a su exposición, y de inmediato si hay sospecha de compromiso. OWASP recomienda los **secretos dinámicos**, generados a pedido y con vida corta, porque reducen el daño de un robo.
3. **El secreto se detecta antes de entrar.** OWASP sugiere activar la detección en el puesto de quien programa, por ejemplo con un *hook* antes del commit.
4. **Si se filtra, primero se revoca.** Limpiar el historial viene después, y a veces sobra.

Hay un matiz entre las dos fuentes. Twelve-Factor recomienda guardar la configuración, credenciales incluidas, en **variables de entorno**: cambian entre despliegues sin tocar el código y es difícil subirlas al repositorio por error. OWASP, más reciente y centrado en seguridad, pide evitar las variables de entorno para secretos cuando se pueda: se ven en la lista de procesos, las heredan los procesos hijos y aparecen en volcados y registros de diagnóstico. Twelve-Factor no trata esos riesgos. Nuestra lectura: las dos coinciden en sacar el secreto del código y difieren en el transporte; para secretos, un archivo montado o una consulta al gestor exponen menos que una variable de entorno.

## Cómo se estructura

```mermaid
flowchart LR
    D["Equipo: hook antes del commit"] --> R["Repositorio: push protection y secret scanning"]
    G["Gestor de secretos"] --> O["Orquestador monta el secreto como archivo"]
    O --> A["Aplicación de pedidos lo lee al arrancar"]
    R --> P["Pipeline despliega la imagen sin secretos"]
    P --> O
```

**Dónde vive.** En un gestor centralizado, con control de acceso y auditoría, por ejemplo AWS Secrets Manager o HashiCorp Vault. La documentación de AWS describe la idea: reemplazar la credencial escrita en el código por una consulta al gestor en tiempo de ejecución, con rotación programada.

**Cómo llega.** OWASP propone que el orquestador monte el secreto como un volumen cuando haga falta, o que un contenedor auxiliar de vida corta (*sidecar*) lo traiga y termine. Nunca con `ENV` o `ARG` en el `Dockerfile`; si la construcción necesita un secreto, Docker ofrece `RUN --mount=type=secret`, que lo deja disponible solo mientras dura esa instrucción. Para el [pipeline de entrega](../operaciones/ci-cd-y-feature-flags.md), OWASP pide dejar fuera los secretos de ejecución, que el servicio desplegado obtenga los suyos y que el pipeline use *tokens* OIDC de vida corta en lugar de claves guardadas.

**Cuánto vive.** Una contraseña fija rotada cada cierto tiempo es lo mínimo. Mejor es una credencial dinámica: el motor de bases de datos de Vault genera credenciales según un rol, distintas para cada servicio, y las invalida cuando vence su concesión (*lease*). Es la misma lógica que en [sesiones y JWT](sesiones-y-jwt.md): un *token* corto limita lo que vale si alguien lo roba.

**Cómo se detecta.** OWASP aconseja usar más de una herramienta. Hay tres puntos de control:

- **Antes del commit:** un *hook* como el de gitleaks revisa los cambios en tu máquina. Su README indica que el proyecto ya solo recibirá parches de seguridad.
- **Al hacer push:** la *push protection* de GitHub bloquea los pushes que contienen secretos antes de que lleguen al repositorio.
- **En el repositorio:** el *secret scanning* de GitHub revisa todo el historial de todas las ramas, además de *issues* y *pull requests*. En repositorios públicos corre gratis y de forma automática, y avisa al proveedor del secreto, que puede revocarlo.

**Cuando se filtra.** El orden importa:

1. **Revocar** el secreto expuesto, de inmediato. OWASP y GitHub coinciden en que va primero.
2. **Rotar:** crear uno nuevo y desplegarlo, idealmente con un proceso automático.
3. **Revisar** la auditoría del gestor y del sistema afectado para saber si alguien lo usó.
4. **Quitarlo** de donde quedó: del historial con `git filter-repo`, coordinando con quien tenga clones, y de los registros sin romper su integridad.

## Cuándo no usarlo

- **Un gestor externo para tu entorno local con datos de prueba.** Un archivo fuera del repositorio, ignorado por Git, con credenciales que no valen en ningún otro sitio, suele bastar.
- **Tratar como secreto lo que no lo es.** La URL de la base o el nombre de usuario son configuración; la documentación de Spring Boot separa en su ejemplo el usuario (configuración) de la contraseña (secreto). Llevarlo todo al gestor complica sin proteger nada.
- **Rotación automática si la aplicación no sabe recargar.** Si solo lee el secreto al arrancar, la conexión falla tras la rotación hasta reiniciar. Coordina la rotación con el despliegue o usa credenciales que la aplicación renueve sola.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Un clon del repositorio o una imagen filtrada no exponen credenciales | Una pieza más que operar y mantener disponible: el gestor |
| Rotar no exige cambiar el código | Hay que coordinar la rotación con el despliegue |
| Una credencial robada vale poco tiempo | Más configuración en el orquestador y en el pipeline |
| Las fugas se detectan antes del push o poco después | Falsos positivos que revisar y excepciones que justificar |

## Confusiones frecuentes

- **"Si lo borro en un commit nuevo, ya no está."** Sigue en el historial y en cada clon. El *secret scanning* de GitHub revisa justo eso: el historial completo.
- **"Una variable de entorno es segura porque no está en el código."** Está fuera del repositorio, que es lo que pide Twelve-Factor, pero OWASP señala que se filtra por la lista de procesos, los procesos hijos y los registros.
- **"La push protection me cubre."** En GitHub cualquiera con permiso de escritura puede saltarla indicando un motivo; el salto queda en el registro de auditoría. A nivel de repositorio viene desactivada y requiere GitHub Secret Protection. Por eso conviene detectar también antes del commit y en el historial.
- **"Limpiar el historial resuelve la filtración."** GitHub pide revocar o rotar primero y advierte que la reescritura no alcanza los clones ajenos, los *forks* ni las *pull requests* que referencian el commit; su página de *secret scanning* añade que limpiar suele ser innecesario si ya revocaste. OWASP recuerda que reescribir rompe los enlaces a esos commits. Ver [merge, rebase y squash](../git/merge-rebase-y-squash.md) sobre el costo de reescribir historia compartida.
- **"Las contraseñas de los usuarios también van al gestor de secretos."** Un secreto es algo que tu aplicación necesita usar en claro. La contraseña de un usuario nunca se recupera, solo se compara, así que se guarda con un *hash* lento y con sal, como explica [almacenamiento de contraseñas](almacenamiento-de-contrasenas.md).

## Ejemplo

Dominio de pedidos con Java 21 y Spring Boot 3. La contraseña de la base no está en `application.yml`; solo hay un *placeholder* que se resuelve al arrancar:

```yaml
spring:
  config:
    import: "optional:configtree:/run/secrets/"
  datasource:
    url: jdbc:postgresql://db:5432/pedidos
    username: pedidos_app
    password: ${pedidos-db-password}
```

`configtree:` convierte cada archivo del directorio en una propiedad: el nombre del archivo es la clave y su contenido, el valor. La ruta debe terminar en `/`. El prefijo `optional:` permite arrancar aunque el directorio no exista. Docker Compose monta cada secreto como un archivo en `/run/secrets/<nombre>`:

```yaml
services:
  pedidos:
    image: pedidos:1.0
    secrets:
      - pedidos-db-password

secrets:
  pedidos-db-password:
    file: ./pedidos-db-password.txt
```

Ese archivo local no va al repositorio. En Kubernetes, un `Secret` montado como volumen en esa ruta produce los mismos archivos; con Spring Cloud Vault, `spring.config.import: vault://` trae los valores del gestor por la misma vía.

Para comprobar al arrancar que la credencial llegó, se registra su presencia, nunca su valor. El fragmento omite la clase de la aplicación y los `import`:

```java
@Bean
CommandLineRunner comprobarCredenciales(DataSourceProperties datasource) {
    return args -> {
        String password = datasource.getPassword();
        System.out.println("usuario=" + datasource.getUsername()
                + " password presente=" + (password != null && !password.isBlank())
                + " longitud=" + (password == null ? 0 : password.length()));
    };
}
```

Comprobado: el proyecto completo se compiló y ejecutó con Spring Boot 3.5.8 y OpenJDK 21, con el directorio `/run/secrets/` creado a mano, y el archivo de Compose se validó con `docker compose config`. Resultados:

```text
archivo /run/secrets/pedidos-db-password (19 caracteres y salto de línea) -> presente=true longitud=19
sin archivo, con la variable PEDIDOS_DB_PASSWORD                         -> presente=true longitud=10
sin archivo y sin variable                                               -> presente=true longitud=22
configtree sin la barra final                                            -> IllegalStateException al arrancar
```

Dos detalles salen de la prueba. El salto de línea final del archivo no llegó a la contraseña. Y si ninguna fuente aporta el valor, la aplicación arranca igual: la contraseña es el texto literal `${pedidos-db-password}`, de 22 caracteres, y el error llegará recién al intentar conectar. Por eso conviene que la comprobación de arranque o la de disponibilidad abran una conexión. La variable de entorno también resolvió el *placeholder*, pero por lo dicho arriba es la opción de último recurso.

En C# con .NET 8, `builder.Configuration.AddKeyPerFile(directoryPath: "/run/secrets", optional: true)` cumple el mismo papel: cada archivo es una clave de configuración. Esa línea no se compiló.

## Referencias

- OWASP Foundation (s. f.). *Secrets Management Cheat Sheet*. <https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261210082736/https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)). Secciones 2.4 (rotación y secretos dinámicos), 2.7 (variables de entorno), 3 (CI/CD), 5.1 y 5.2 (inyección en contenedores), 8.1 y 8.3 (detección) y 9.2 (revocar, rotar y borrar).
- Wiggins, A. (s. f., actualizado en 2017). *The Twelve-Factor App*, III. Config. <https://12factor.net/config> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261214165303/https://12factor.net/config)). Qué es configuración, la prueba de publicar el código y la recomendación de usar variables de entorno.
- GitHub (s. f.). *Secret scanning*. <https://docs.github.com/en/code-security/concepts/secret-security/about-secret-scanning> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260605162216/https://docs.github.com/en/code-security/concepts/secret-security/about-secret-scanning)). Alcance del escaneo, gratuidad en repositorios públicos, aviso a proveedores y rotar antes de limpiar.
- GitHub (s. f.). *Push protection*. <https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260604233612/https://docs.github.com/en/code-security/concepts/secret-security/about-push-protection)). Bloqueo antes de llegar al repositorio, salto con motivo y disponibilidad.
- GitHub (s. f.). *Removing sensitive data from a repository*. <https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository> (consultado el 2026-12-17). Revocar o rotar primero, límites de la reescritura y `git filter-repo`.
- Spring (s. f.). *Externalized Configuration* (Spring Boot 3.5 Reference). <https://docs.spring.io/spring-boot/3.5/reference/features/external-config.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260409081049/https://docs.spring.io/spring-boot/3.5/reference/features/external-config.html)). *Placeholders* `${...}`, prefijo `optional:` y árboles de configuración con `configtree:`.
- Spring (s. f.). *ConfigData API* (Spring Cloud Vault 4.3 Reference). <https://docs.spring.io/spring-cloud-vault/reference/4.3/config-data.html> (consultado el 2026-12-17). Importar secretos de Vault con `spring.config.import`.
- Docker (s. f.). *Build secrets*. <https://docs.docker.com/build/building/secrets/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261109094525/https://docs.docker.com/build/building/secrets/)). Por qué no usar argumentos ni variables de entorno y `RUN --mount=type=secret`.
- Docker (s. f.). *Manage secrets securely in Docker Compose*. <https://docs.docker.com/compose/how-tos/use-secrets/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261212012802/https://docs.docker.com/compose/how-tos/use-secrets/)). Secretos montados en `/run/secrets/<nombre>`.
- Amazon Web Services (s. f.). *What is AWS Secrets Manager?* <https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261211173621/https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html)). Consulta en tiempo de ejecución y rotación programada.
- HashiCorp (s. f.). *Database secrets engine*. <https://developer.hashicorp.com/vault/docs/secrets/databases> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261112120517/https://developer.hashicorp.com/vault/docs/secrets/databases)). Credenciales dinámicas por rol y únicas por servicio.
- Gitleaks (s. f.). *gitleaks* (README). <https://github.com/gitleaks/gitleaks> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261217051059/https://github.com/gitleaks/gitleaks)). Modos de escaneo, *hook* para pre-commit y estado de mantenimiento.
- Microsoft (s. f.). *Configuration in ASP.NET Core* (ASP.NET Core 8.0). <https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-8.0> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261115115222/https://learn.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-8.0)). Proveedor *Key-per-file* y `AddKeyPerFile`.

Última revisión: 2026-12-19
