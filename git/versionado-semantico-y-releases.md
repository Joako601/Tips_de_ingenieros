# Versionado semántico y *releases*

<!-- cspell:words Lacan Prelanzamiento Segun definirla javac prelanzamiento prelanzamientos println -->

> **Tipo de página:** explicación. Te ayuda a entender qué promete cada número de una versión, cómo se ordenan las versiones previas y cómo se arma una *release* con su registro de cambios; no es una guía de una herramienta de publicación concreta.

## El problema

La biblioteca de utilidades que comparten tres servicios pasa de 2.3.1 a 2.4.0. Un equipo actualiza confiado porque "solo subió el número de en medio", y su compilación falla: alguien quitó un método que nadie creía usado. Otro equipo fijó la dependencia en una versión exacta para no correr riesgos y lleva un año sin recibir correcciones de seguridad. Y cuando alguien pregunta qué cambió entre la 2.3.1 y la 2.4.0, la respuesta es un `git log` con cuarenta líneas, la mitad de ellas "wip" y "fix typo".

Los tres problemas tienen la misma raíz: el número de versión no comunica nada que se pueda verificar, y no hay un registro de cambios pensado para quien actualiza.

## La idea central

El **versionado semántico** (SemVer) convierte el número de versión en una promesa sobre la compatibilidad de la API pública. Dada una versión `MAYOR.MENOR.PARCHE`, la especificación indica incrementar:

- **MAYOR** cuando haces cambios incompatibles en la API.
- **MENOR** cuando agregas funcionalidad compatible con lo anterior.
- **PARCHE** cuando corriges errores de forma compatible.

La promesa solo funciona si la API pública está declarada, sea en documentación o en el propio código: la especificación pide definirla, y dice que la versión 1.0.0 es la que la establece.

Una ***release*** es publicar una versión concreta: un punto fijo del código, con su número, una etiqueta en el repositorio y un registro de qué cambió.

## Cómo se estructura

### Las reglas que más se olvidan

- **Lo publicado no se modifica.** Si hace falta corregir algo, se publica una versión nueva (punto 3 de la especificación).
- **0.y.z es desarrollo inicial.** Cualquier cosa puede cambiar en cualquier momento y la API no se considera estable (punto 4). La especificación sugiere empezar en 0.1.0 y, si el software ya se usa en producción, probablemente ya debería estar en 1.0.0.
- **Deprecar es un cambio menor; quitar es mayor.** Al marcar algo como obsoleto se incrementa MENOR (punto 7), y las preguntas frecuentes recomiendan quitarlo después en una versión MAYOR, dando tiempo a los usuarios de migrar. Eso es justo lo que le faltó al cambio del ejemplo de arriba.
- **Subir un número reinicia los de la derecha.** De 2.3.1 se pasa a 3.0.0 o a 2.4.0, nunca a 3.3.1 (puntos 7 y 8).
- **Si se publicó un cambio incompatible como menor por error**, la especificación recomienda corregirlo publicando otra versión menor que restaure la compatibilidad, no reescribir la publicada.

### Versiones previas y metadatos

Después del número pueden ir dos sufijos:

- **Prelanzamiento**, tras un guion: `1.0.0-alpha`, `1.0.0-rc.1`. Indica que la versión es inestable y tiene **menor** precedencia que la versión normal asociada (punto 9).
- **Metadatos de compilación**, tras un signo `+`: `1.0.0+20261221`. Se **ignoran** al determinar la precedencia (punto 10): `1.0.0` y `1.0.0+20261221` valen lo mismo.

La precedencia (punto 11) compara MAYOR, MENOR y PARCHE como números. Si son iguales, una versión con prelanzamiento va antes que la normal. Entre dos prelanzamientos, se comparan los identificadores separados por puntos de izquierda a derecha: los numéricos como números, los alfanuméricos en orden ASCII, un numérico va antes que un alfanumérico, y si todos coinciden gana el que tiene más identificadores. La especificación da este orden de ejemplo:

```text
1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta < 1.0.0-beta.2 < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0
```

Nota que `beta.2` va antes que `beta.11` porque se comparan como números, no como texto.

Sobre la `v` de las etiquetas, las preguntas frecuentes aclaran que `v1.2.3` no es una versión semántica, pero que anteponer `v` es una forma común de marcar un número de versión, por ejemplo en una etiqueta de Git.

### De los commits a la versión

Si los mensajes siguen [Conventional Commits](conventional-commits.md), la siguiente versión se puede calcular: cualquier cambio marcado como incompatible sube MAYOR, si no, cualquier `feat` sube MENOR, y si no, cualquier `fix` sube PARCHE. Esa página tiene la tabla completa; el ejemplo de esta la aplica.

### El registro de cambios

*Keep a Changelog* define un registro de cambios como un archivo con una lista curada y en orden cronológico de los cambios relevantes de cada versión, escrito para personas. Propone:

- Una sección `[Unreleased]` arriba, donde se acumulan los cambios hasta la siguiente *release*.
- Cada versión con su fecha y los cambios agrupados en `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed` y `Security`.
- No volcar el `git log`: el sitio dice que usar las diferencias del historial de commits como registro de cambios es mala idea, porque están llenas de ruido.

```markdown
## [Unreleased]

## [2.4.0] - 2026-12-21

### Added
- Filtro por fecha en `buscarPedidos`.

### Deprecated
- `nombreCompleto`; usa `nombre` y `apellidos`. Se quitará en 3.0.0.
```

Los mensajes de Conventional Commits sirven de materia prima para ese registro, pero alguien tiene que decidir qué le importa a quien actualiza.

## Cuándo no usarlo

- **Aplicaciones que nadie consume como dependencia**, como un sitio web o un servicio desplegado. Sin una API pública que otros fijen en una versión, MAYOR.MENOR.PARCHE no promete nada; un número de *build* o la fecha identifican igual de bien lo que está en producción.
- **APIs HTTP versionadas en la URL.** `/v2/pedidos` es una decisión de compatibilidad distinta, que trata [versionado y compatibilidad](../apis/versionado-y-compatibilidad.md). El número SemVer del servicio puede existir aparte.
- **Si nadie va a respetar las reglas.** Un MENOR que rompe compatibilidad es peor que no usar SemVer, porque quien actualiza confía en la promesa.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Quien depende de ti sabe qué actualizaciones puede tomar sin revisar | Hay que decidir qué es la API pública y documentarla |
| Rangos de dependencias que reciben correcciones automáticamente | Cada cambio incompatible exige una versión mayor y un plan de migración |
| Versiones calculables a partir de los commits | Disciplina en los mensajes, o la versión calculada sale mal |
| Un registro de cambios que responde "¿qué cambió?" | Curarlo en cada *release* en vez de copiar el historial |

## Confusiones frecuentes

- **"Las versiones se ordenan como texto."** No: `1.10.0` es mayor que `1.9.0`, y `beta.11` mayor que `beta.2`. Ordenarlas como cadenas da resultados incorrectos.
- **"En 0.y.z subir el MENOR es cambio compatible."** En desarrollo inicial la especificación no garantiza nada, así que conviene tratar cualquier actualización de una dependencia 0.y.z como posiblemente incompatible.
- **"El `+metadatos` hace única a la versión."** Para la precedencia, `1.0.0+a` y `1.0.0+b` son iguales. Si son artefactos distintos, deberían tener versiones distintas.
- **"Si cambié poco código, es un parche."** Lo que decide es el efecto en la API pública, no el tamaño del diff: renombrar un método público es una línea y es MAYOR.

## Ejemplo

Java 21, sin bibliotecas. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado. La primera parte desordena la lista de ejemplo de la especificación (más una 0.9.12 y una versión con metadatos) y la ordena con un comparador que implementa el punto 11. La segunda calcula la versión que sigue a la 2.3.1 según los commits.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Random;
import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class Versiones {

    // MAYOR.MENOR.PARCHE, con prelanzamiento opcional (-...) y metadatos opcionales (+...).
    static final Pattern FORMATO = Pattern.compile(
            "(0|[1-9]\\d*)\\.(0|[1-9]\\d*)\\.(0|[1-9]\\d*)(?:-([0-9A-Za-z.-]+))?(?:\\+([0-9A-Za-z.-]+))?");

    record Version(int mayor, int menor, int parche, String pre, String meta) implements Comparable<Version> {

        static Version de(String texto) {
            Matcher m = FORMATO.matcher(texto);
            if (!m.matches()) {
                throw new IllegalArgumentException("No es una versión SemVer: " + texto);
            }
            return new Version(Integer.parseInt(m.group(1)), Integer.parseInt(m.group(2)),
                    Integer.parseInt(m.group(3)), m.group(4), m.group(5));
        }

        @Override
        public int compareTo(Version otra) {
            int c = Integer.compare(mayor, otra.mayor);
            if (c == 0) c = Integer.compare(menor, otra.menor);
            if (c == 0) c = Integer.compare(parche, otra.parche);
            if (c != 0) return c;
            // Una versión sin prelanzamiento va después que la misma con prelanzamiento.
            if (pre == null || otra.pre == null) {
                return pre == null ? (otra.pre == null ? 0 : 1) : -1;
            }
            // Los identificadores se comparan uno a uno; los metadatos (+...) no cuentan.
            String[] a = pre.split("\\.");
            String[] b = otra.pre.split("\\.");
            for (int i = 0; i < Math.min(a.length, b.length); i++) {
                c = compararIdentificador(a[i], b[i]);
                if (c != 0) return c;
            }
            return Integer.compare(a.length, b.length); // más identificadores, mayor precedencia
        }

        static int compararIdentificador(String x, String y) {
            boolean xNum = x.matches("\\d+");
            boolean yNum = y.matches("\\d+");
            if (xNum && yNum) return Long.compare(Long.parseLong(x), Long.parseLong(y));
            if (xNum) return -1; // los numéricos van antes que los alfanuméricos
            if (yNum) return 1;
            return x.compareTo(y); // orden ASCII
        }

        Version siguiente(String cambio) {
            return switch (cambio) {
                case "mayor" -> new Version(mayor + 1, 0, 0, null, null);
                case "menor" -> new Version(mayor, menor + 1, 0, null, null);
                case "parche" -> new Version(mayor, menor, parche + 1, null, null);
                default -> this;
            };
        }

        @Override
        public String toString() {
            return mayor + "." + menor + "." + parche + (pre == null ? "" : "-" + pre)
                    + (meta == null ? "" : "+" + meta);
        }
    }

    // Lee los mensajes de Conventional Commits y decide qué número sube.
    static String cambioSegun(List<String> commits) {
        String cambio = "ninguno";
        for (String commit : commits) {
            String encabezado = commit.lines().findFirst().orElse("");
            boolean rompe = encabezado.matches("^\\w+(\\([^)]*\\))?!:.*")
                    || commit.contains("\nBREAKING CHANGE:");
            if (rompe) return "mayor";
            if (encabezado.startsWith("feat")) cambio = "menor";
            else if (encabezado.startsWith("fix") && cambio.equals("ninguno")) cambio = "parche";
        }
        return cambio;
    }

    public static void main(String[] args) {
        // 1. El orden de precedencia del punto 11 de la especificación, desordenado a propósito.
        List<Version> versiones = new ArrayList<>();
        for (String v : List.of("1.0.0", "1.0.0-rc.1", "1.0.0-beta.11", "1.0.0-beta.2", "1.0.0-beta",
                "1.0.0-alpha.beta", "1.0.0-alpha.1", "1.0.0-alpha", "1.0.0+20261221", "0.9.12")) {
            versiones.add(Version.de(v));
        }
        Collections.shuffle(versiones, new Random(42));
        Collections.sort(versiones);
        System.out.println("Ordenadas: " + versiones);
        System.out.println("1.0.0 frente a 1.0.0+20261221: "
                + Version.de("1.0.0").compareTo(Version.de("1.0.0+20261221")));

        // 2. La siguiente versión a partir de los commits desde la última etiqueta.
        Version actual = Version.de("2.3.1");
        List<List<String>> lotes = List.of(
                List.of("docs(git): corrige un enlace", "fix(datos): cierra la conexión al fallar"),
                List.of("fix(apis): valida el encabezado", "feat(apis): agrega el filtro por fecha"),
                List.of("feat(apis)!: elimina el campo nombreCompleto"),
                List.of("refactor(datos): separa el repositorio\n\nBREAKING CHANGE: cambia la firma de guardar"));
        for (List<String> lote : lotes) {
            String cambio = cambioSegun(lote);
            System.out.printf("%s -> %s (%s)%n", actual, actual.siguiente(cambio), cambio);
        }
    }
}
```

Salida:

```text
Ordenadas: [0.9.12, 1.0.0-alpha, 1.0.0-alpha.1, 1.0.0-alpha.beta, 1.0.0-beta, 1.0.0-beta.2, 1.0.0-beta.11, 1.0.0-rc.1, 1.0.0+20261221, 1.0.0]
1.0.0 frente a 1.0.0+20261221: 0
2.3.1 -> 2.3.2 (parche)
2.3.1 -> 2.4.0 (menor)
2.3.1 -> 3.0.0 (mayor)
2.3.1 -> 3.0.0 (mayor)
```

El orden coincide con el del punto 11 de la especificación. `1.0.0+20261221` y `1.0.0` comparan como iguales (el `0` de la segunda línea), así que el ordenamiento, que es estable, los deja en el orden en que quedaron tras desordenar; cualquiera de los dos órdenes es correcto. En los commits, `docs` no cuenta para la versión, un `feat` gana a un `fix`, y tanto el `!` como el pie `BREAKING CHANGE:` suben la versión mayor aunque el tipo sea `refactor`. El cálculo no trata aparte el desarrollo inicial: para una versión 0.y.z habría que decidir si un cambio incompatible sube MAYOR o MENOR.

## Referencias

- Lacan, O. (s. f.). *Keep a Changelog* (versión 1.1.0). <https://keepachangelog.com/en/1.1.0/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261218075332/https://keepachangelog.com/en/1.1.0/)). Secciones "What is a changelog?", "Types of changes", "How can I reduce the effort required to maintain a changelog?" (sección `Unreleased`) y "Can changelogs be bad?", apartado "Commit log diffs".
- Preston-Werner, T. (s. f.). *Semantic Versioning 2.0.0*. <https://semver.org/> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261220160840/https://semver.org/)). Resumen; puntos 3 a 11 de la especificación; preguntas frecuentes sobre la fase 0.y.z, cuándo publicar 1.0.0, deprecaciones, cambios incompatibles publicados por error y el prefijo `v`.

Última revisión: 2026-12-21
