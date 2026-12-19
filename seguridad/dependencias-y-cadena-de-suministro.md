# Dependencias y cadena de suministro

<!-- cspell:words Dependabot SBOM SolarWinds Log4Shell Log4j Gson gson errorprone prone Gradle gradle gradlew kts mavenCentral MavenRepo compileJava compileClasspath sha256 PGP OSV CVE NVD FIPS checkout markdownlint DavidAnson calidad yml SHA tags tag commit-message ecosystem errata vale Shai Hulud kotlin -->

> **Tipo de página:** explicación. Te ayuda a entender por qué el código de terceros que usas es parte de tu superficie de ataque y qué prácticas reducen el riesgo de que llegue algo vulnerable o alterado; no es una guía completa de una herramienta concreta.

## El problema

El servicio de pedidos declara diez dependencias en `build.gradle.kts`. Al compilar, Gradle descarga muchas más, porque cada biblioteca trae las suyas, y el ejemplo de abajo lo muestra con una sola. Todo ese código corre con los mismos permisos que el tuyo: lee las mismas variables de entorno, abre las mismas conexiones y ve los mismos datos.

Tres cosas pueden salir mal sin que nadie de tu equipo escriba una línea de código malicioso:

- **Una dependencia tiene una vulnerabilidad conocida** y tú no actualizas. OWASP recuerda el caso de Log4Shell (CVE-2021-44228), una vulnerabilidad de ejecución remota de código en Apache Log4j que OWASP describe como *zero-day*.
- **Una dependencia se publica alterada.** Alguien obtiene acceso a la cuenta del autor o al repositorio de paquetes y publica una versión con código malicioso. OWASP menciona a Shai-Hulud, un gusano que se propagó solo por npm y llegó a más de 500 versiones de paquetes antes de que npm lo detuviera.
- **Tu proceso de construcción usa algo que cambió por debajo.** Una acción de GitHub referida por una etiqueta como `v4` puede apuntar mañana a otro código, porque GitHub advierte que una etiqueta se puede mover o borrar si alguien obtiene acceso al repositorio de la acción.

## La idea central

La **cadena de suministro de software** es todo lo que hay entre el autor de un componente y tu producción: los repositorios de paquetes, las herramientas de construcción, el CI y las dependencias de tus dependencias. El OWASP Top 10 de 2025 la incluye como categoría propia, A03:2025 *Software Supply Chain Failures*.

Las defensas se agrupan en tres preguntas:

1. **¿Qué uso?** Saber qué componentes tienes, incluidas las dependencias transitivas. OWASP pide llevar el registro de las dependencias directas y de las de ellas, y mantener un inventario del software (*Software Bill of Materials*, SBOM).
2. **¿Está al día?** Recibir aviso cuando sale una versión nueva o una corrección de seguridad, y aplicarla con el mismo flujo de revisión que cualquier otro cambio.
3. **¿Es lo que creo que es?** Fijar versiones exactas y verificar que lo descargado coincide con lo esperado, con sumas de verificación (*checksums*) o firmas.

## Cómo se estructura

| Práctica | Qué hace | En un proyecto Java con GitHub |
| --- | --- | --- |
| Actualizaciones de versión | PRs automáticos cuando sale una versión nueva | Dependabot con `dependabot.yml` |
| Actualizaciones de seguridad | PRs automáticos para dependencias con vulnerabilidades conocidas | Dependabot *security updates* |
| Verificación de dependencias | Falla la construcción si un artefacto no coincide con su suma de verificación | `gradle/verification-metadata.xml` |
| Acciones fijadas por SHA | El CI ejecuta siempre el mismo código de cada acción | `uses: acción@<SHA completo> # vX.Y.Z` |
| Permisos mínimos en el CI | Un paso comprometido tiene menos que robar | `permissions: contents: read` |
| Quitar lo que no usas | Menos componentes, menos superficie | Revisar dependencias en cada cambio grande |

GitHub distingue dos tipos de actualizaciones de Dependabot. Las **de versión** abren PRs para mantener las dependencias al día aunque no tengan vulnerabilidades. Las **de seguridad** abren PRs para las que sí las tienen. Por defecto, Dependabot espera 3 días antes de proponer una versión nueva en las actualizaciones de versión, y esa espera no se aplica a las de seguridad. Esos días le dan tiempo a la comunidad para detectar una versión alterada antes de que llegue a tu rama.

Este mismo repositorio aplica dos de estas prácticas. Su `.github/dependabot.yml` revisa cada semana las acciones de GitHub:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
    commit-message:
      prefix: ci
      include: scope
```

Y sus *workflows* fijan cada acción por el SHA completo del *commit*, con la versión en un comentario para que una persona la lea:

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

GitHub recomienda fijar las acciones a un SHA de *commit* y comprobar que el SHA venga del repositorio de la acción y no de un *fork*. Dependabot sigue actualizando esas referencias, pero GitHub aclara que no genera alertas de vulnerabilidad para acciones fijadas por SHA, así que las actualizaciones de versión son las que te mantienen al día.

## Cuándo no usarlo

- **Verificación de dependencias en un experimento de una tarde.** Mantener `verification-metadata.xml` cuesta una revisión en cada actualización; en un proyecto que no va a producción no compensa.
- **Fusionar los PRs de Dependabot sin CI.** Un PR automático que nadie revisa y que no pasa por pruebas convierte la herramienta en una vía directa para meter cambios a tu rama principal.
- **Fijar por SHA sin nada que actualice.** Un SHA congela el código, con sus vulnerabilidades. Si fijas acciones o versiones, deja a Dependabot o una herramienta similar a cargo de proponer los cambios.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Te enteras de las vulnerabilidades conocidas con un PR listo | Un flujo constante de PRs que hay que revisar |
| Un artefacto alterado rompe la construcción en vez de llegar a producción | Cada actualización exige regenerar y revisar las sumas de verificación |
| El CI ejecuta exactamente el código que revisaste | Las versiones fijadas no se actualizan solas |

## Confusiones frecuentes

- **"Solo importan las dependencias que declaro."** En el ejemplo de abajo se declara una sola, Gson, y Gradle descarga también `error_prone_annotations` y dos POM padre. Las transitivas tienen el mismo acceso que las directas.
- **"La última versión siempre es la más segura."** Una versión publicada hace una hora puede ser justamente la alterada. Por eso Dependabot espera 3 días en las actualizaciones de versión y no en las de seguridad, que corrigen un problema ya conocido.
- **"Generar el archivo de verificación ya me protege."** La documentación de Gradle advierte que generarlo confía en lo que haya en los repositorios en ese momento, que hay que revisar el archivo generado y que no reemplaza la verificación manual de las dependencias críticas. Si el artefacto ya estaba alterado al generarlo, su suma queda registrada como buena.
- **"Una etiqueta de versión es tan fija como un SHA."** Una etiqueta es un nombre que el dueño del repositorio puede mover. El SHA identifica el contenido.

## Ejemplo

Un proyecto Gradle mínimo con una dependencia, para ver qué registra la verificación de dependencias y qué pasa cuando un artefacto no coincide. Comprobado: Gradle 8.14.3 con OpenJDK 21.0.13, descargando de Maven Central.

`build.gradle.kts`:

```kotlin
plugins {
    java
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("com.google.code.gson:gson:2.13.2")
}
```

Se generan las sumas SHA-256 de todo lo que resuelve la compilación:

```text
gradle --write-verification-metadata sha256 compileJava
```

El archivo `gradle/verification-metadata.xml` que generó Gradle, completo:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<verification-metadata xmlns="https://schema.gradle.org/dependency-verification" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="https://schema.gradle.org/dependency-verification https://schema.gradle.org/dependency-verification/dependency-verification-1.3.xsd">
   <configuration>
      <verify-metadata>true</verify-metadata>
      <verify-signatures>false</verify-signatures>
   </configuration>
   <components>
      <component group="com.google.code.gson" name="gson" version="2.13.2">
         <artifact name="gson-2.13.2.jar">
            <sha256 value="dd0ce1b55a3ed2080cb70f9c655850cda86c206862310009dcb5e5c95265a5e0" origin="Generated by Gradle"/>
         </artifact>
         <artifact name="gson-2.13.2.pom">
            <sha256 value="3aa06aa7c0f9af092961a42d09578e4324be146348a0ee6ed47857f7c2677b76" origin="Generated by Gradle"/>
         </artifact>
      </component>
      <component group="com.google.code.gson" name="gson-parent" version="2.13.2">
         <artifact name="gson-parent-2.13.2.pom">
            <sha256 value="83ab528a9d50fd76aeb8ad6f727b3ee9cb766586255774ed16ca8c4c76d9dacd" origin="Generated by Gradle"/>
         </artifact>
      </component>
      <component group="com.google.errorprone" name="error_prone_annotations" version="2.41.0">
         <artifact name="error_prone_annotations-2.41.0.jar">
            <sha256 value="a56e782b5b50811ac204073a355a21d915a2107fce13ec711331ad036f660fcc" origin="Generated by Gradle"/>
         </artifact>
         <artifact name="error_prone_annotations-2.41.0.pom">
            <sha256 value="a151df1e2e0b48618d8b06a180748a29b3abb39b1b2396f6a1c879a727488c6e" origin="Generated by Gradle"/>
         </artifact>
      </component>
      <component group="com.google.errorprone" name="error_prone_parent" version="2.41.0">
         <artifact name="error_prone_parent-2.41.0.pom">
            <sha256 value="c538388d760a5c1c98dcf06f6ed3cfe5f11a651827db5cbd2ed8288c795cad42" origin="Generated by Gradle"/>
         </artifact>
      </component>
   </components>
</verification-metadata>
```

Aparecen cuatro componentes aunque el proyecto declara uno: Gson, su POM padre, `error_prone_annotations` (que Gson usa) y el POM padre de esta última. Este archivo va al repositorio junto con el código, y desde ese momento Gradle lo aplica en cada construcción.

Para simular un artefacto alterado, se cambió el último carácter de la suma de `gson-2.13.2.jar` (de `e0` a `e1`) y se volvió a compilar con `gradle compileJava`:

```text
FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':compileJava'.
> Dependency verification failed for configuration ':compileClasspath'
  One artifact failed verification: gson-2.13.2.jar (com.google.code.gson:gson:2.13.2) from repository MavenRepo
  This can indicate that a dependency has been compromised. Please carefully verify the checksums.
```

En la vida real el cambio sería el inverso: la suma registrada sigue siendo la correcta y lo que cambia es el `.jar` que entrega el repositorio o una caché intermedia. El resultado es el mismo, la construcción se detiene antes de compilar con un artefacto que nadie revisó. Cuando una actualización legítima cambia una versión, se regeneran las sumas con el mismo comando y el cambio del archivo se revisa en el PR, igual que el de `build.gradle.kts`.

## Referencias

- GitHub (s. f.). *Dependabot version updates*. GitHub Docs. <https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-version-updates> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261203035345/https://docs.github.com/en/code-security/concepts/supply-chain-security/dependabot-version-updates)). Sección "About Dependabot version updates": diferencia entre actualizaciones de versión y de seguridad, y espera de 3 días por defecto.
- GitHub (s. f.). *Secure use reference*. GitHub Docs. <https://docs.github.com/en/actions/reference/security/secure-use> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261217054852/https://docs.github.com/en/actions/reference/security/secure-use)). Secciones "Using third-party actions" (fijar por SHA, riesgo de las etiquetas), "Keeping the actions in your workflows secure and up to date" (Dependabot no alerta sobre acciones fijadas por SHA) y el principio de mínimo privilegio para `GITHUB_TOKEN`.
- Gradle (s. f.). *Securing Dependencies*. Gradle User Manual. <https://docs.gradle.org/current/userguide/securing_dependencies.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261114152917/https://docs.gradle.org/current/userguide/securing_dependencies.html)). Secciones "Enabling Dependency Verification" y "Generating and Bootstrapping Verification Metadata", con la advertencia sobre revisar el archivo generado.
- OWASP (2025). *A03:2025 Software Supply Chain Failures*. OWASP Top 10:2025. <https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261120093604/https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/)). Descripción de la categoría, ejemplos (Log4Shell, Shai-Hulud) y la lista "How to Prevent".

Última revisión: 2026-12-19
