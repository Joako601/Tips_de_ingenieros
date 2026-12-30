# Contenedores

<!-- cspell:words WORKDIR compilacion javac temurin -->

> **Tipo de página:** explicación. Te ayuda a entender qué es un contenedor, en qué se diferencia de una máquina virtual y cómo se arma una imagen razonable para una aplicación Java; no es un curso de Docker.

## El problema

El servicio funciona en la laptop de quien lo escribió, con JDK 21, y falla en el servidor de pruebas, que tiene JDK 17 y otra versión de una biblioteca del sistema. El documento de "cómo instalarlo" tiene doce pasos y nadie lo ha seguido completo en meses. Cada servidor nuevo es una tarde de ajustes.

Una máquina virtual por servicio resuelve el aislamiento, pero cada una carga un sistema operativo completo, tarda minutos en arrancar y pesa gigabytes.

## La idea central

Un **contenedor** es un proceso aislado que lleva consigo todo lo que la aplicación necesita para correr: el binario, sus bibliotecas y sus archivos. La documentación de Docker lo resume en cuatro rasgos: es autocontenido (no depende de lo instalado en el servidor), aislado (afecta poco al servidor y a los demás contenedores), independiente (se maneja por separado) y portátil (corre igual en la laptop, en un centro de datos o en la nube).

La diferencia con una máquina virtual es el *kernel*: cada máquina virtual trae su propio sistema operativo con su *kernel*, mientras que los contenedores de un servidor comparten el *kernel* del servidor. Por eso arrancan en segundos y caben más en la misma máquina.

Un contenedor se crea a partir de una **imagen**: un paquete inmutable, por capas, que se construye una vez con un `Dockerfile` y se ejecuta igual en todos los entornos.

## Cómo se estructura

```mermaid
flowchart LR
    D[Dockerfile] -->|docker build| I[Imagen versionada]
    I -->|docker push| R[(Registro)]
    R -->|docker run| C1[Contenedor en pruebas]
    R -->|docker run| C2[Contenedor en producción]
```

La guía de buenas prácticas de Docker para construir imágenes recomienda, entre otras cosas:

- **Construcciones de varias etapas.** Una etapa compila con todas las herramientas; la imagen final copia solo el resultado. El compilador no llega a producción.
- **Una imagen base pequeña y de confianza**, como las imágenes oficiales, y distinta para compilar y para ejecutar.
- **Fijar la versión de la imagen base.** Una etiqueta puede cambiar con el tiempo; fijar el *digest* (`imagen@sha256:...`) garantiza usar siempre la misma, a cambio de actualizarlo a mano o con Dependabot. Reconstruir seguido trae los parches de seguridad.
- **Un `.dockerignore`** para no mandar al *build* archivos que la imagen no necesita.
- **Contenedores efímeros**, que se pueden detener, destruir y recrear sin configuración manual.
- **Un proceso o una responsabilidad por contenedor** como regla general, no como ley.
- **Correr sin privilegios**, cambiando a un usuario sin permisos de *root* con `USER`, con un UID y GID fijos.
- **Ordenar las instrucciones pensando en la caché**: lo que cambia poco va primero, para que un cambio en el código no repita los pasos anteriores.

En Java hay un detalle propio: la página del comando `java` documenta que, en Linux, la JVM detecta por defecto (`UseContainerSupport`) la memoria y los procesadores asignados al contenedor, en vez de los del servidor completo.

## Cuándo no usarlo

- **Un único servicio en un único servidor que ya administras sin problemas.** El contenedor agrega una capa más (imágenes, registro, red de Docker) sin resolver algo que te duela.
- **Para aislar código en el que no confías.** Los contenedores comparten el *kernel*; si el aislamiento es una frontera de seguridad fuerte, una máquina virtual la da mejor.
- **Como sustituto de una configuración reproducible.** Una imagen construida a mano con `docker commit` es tan difícil de reproducir como un servidor configurado a mano. El `Dockerfile` en el repositorio es lo que hace reproducible la imagen.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| El mismo artefacto en desarrollo, pruebas y producción | Imágenes que hay que reconstruir para recibir parches |
| Arranque en segundos y más servicios por servidor | Un aislamiento más débil que el de una máquina virtual |
| Dependencias del sistema declaradas en el repositorio | Otra herramienta que aprender, con su red, volúmenes y registro |

## Confusiones frecuentes

- **"Un contenedor es una máquina virtual ligera."** Es un proceso del servidor con aislamiento. No tiene *kernel* propio.
- **"La etiqueta `latest` es la última versión estable."** Es solo una etiqueta, que cambia cuando alguien la mueve. Para reproducir una imagen hay que fijar versión o *digest*.
- **"Dentro del contenedor puedo correr como *root*, total está aislado."** Si alguien escapa del contenedor, sale con los permisos de ese usuario. La guía de Docker recomienda un usuario sin privilegios.
- **"Puedo guardar datos dentro del contenedor."** El contenedor es efímero: al recrearlo se pierde lo que escribió. Los datos van en volúmenes o en servicios externos, como plantea la [app de doce factores](app-de-doce-factores.md).

## Ejemplo

Docker 29.10.1 con las imágenes oficiales `eclipse-temurin:21-jdk` y `eclipse-temurin:21-jre` (JDK 21.0.13). Comprobado: las dos imágenes se construyeron y se ejecutaron. La aplicación es el servidor HTTP de [la app de doce factores](app-de-doce-factores.md), un solo archivo `App.java`.

Con dos etapas: compila con el JDK y la imagen final solo lleva el JRE y el `.jar`, y corre con un usuario sin privilegios.

```dockerfile
# Etapa 1: compila con el JDK completo.
FROM eclipse-temurin:21-jdk AS compilacion
WORKDIR /src
COPY App.java .
RUN javac -d clases App.java \
    && jar --create --file app.jar --main-class App -C clases .

# Etapa 2: solo el JRE y el .jar; el compilador no llega a la imagen final.
FROM eclipse-temurin:21-jre
RUN groupadd --system --gid 10001 app \
    && useradd --system --uid 10001 --gid app --no-create-home app
WORKDIR /app
COPY --from=compilacion /src/app.jar .
USER 10001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

El `.dockerignore` deja pasar solo el código fuente:

```text
*
!App.java
```

Para comparar, la misma aplicación en una sola etapa:

```dockerfile
FROM eclipse-temurin:21-jdk
WORKDIR /src
COPY App.java .
RUN javac -d clases App.java && jar --create --file app.jar --main-class App -C clases .
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Construcción, tamaños y usuario con el que corre:

```console
$ docker build -t ejemplo-app:1.0 .
$ docker images --format '{{.Repository}}:{{.Tag}} {{.Size}}' ejemplo-app
ejemplo-app:una-etapa 724MB
ejemplo-app:1.0 457MB
$ docker run -d --name app1 -p 8081:8080 ejemplo-app:1.0
$ docker exec app1 id
uid=10001(app) gid=10001(app) groups=10001(app)
```

La imagen de dos etapas pesa 457 MB frente a 724 MB de la de una etapa, porque no lleva el compilador ni las herramientas del JDK, y su proceso corre como el usuario 10001, no como *root*. Las etiquetas `21-jdk` y `21-jre` se usan aquí por legibilidad; en un repositorio real se fijarían por *digest*, por ejemplo `eclipse-temurin:21-jre@sha256:29a2...` (el *digest* completo lo da `docker image inspect`).

## Referencias

- Docker (s. f.). *Building best practices*. Docker Docs. <https://docs.docker.com/build/building/best-practices/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219121115/https://docs.docker.com/build/building/best-practices/)). Secciones sobre construcciones de varias etapas, imagen base, reconstruir y fijar versiones por *digest*, `.dockerignore`, contenedores efímeros, paquetes innecesarios, desacoplar aplicaciones, `USER` y caché.
- Docker (s. f.). *What is a container?*. Docker Docs. <https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261119000346/https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)). Definición, los cuatro rasgos y la comparación con máquinas virtuales.
- Oracle (s. f.). *The java Command*. Java SE 21 Tools Reference. <https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261129140509/https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)). Opción `-XX:-UseContainerSupport`: detección automática de memoria y procesadores del contenedor en Linux.

Última revisión: 2026-12-21
