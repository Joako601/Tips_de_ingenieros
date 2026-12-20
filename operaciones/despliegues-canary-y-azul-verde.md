# Despliegues canary y azul-verde

<!-- cspell:words canary canarios canario Sato Warner Davidovič Hidalgo Beyer Duftler Despliegue DespliegueCanary ETAPAS PETICIONES ETAPA MUESTRA MINIMA MARGEN TASA ESTABLE petCanary errCanary petControl errControl enCanary probabilidadDeError tasaDeErrorNueva azar floorMod nextInt nextDouble printf javac rollback Canarying canarying Danilo martinfowler println -->

> **Tipo de página:** explicación. Te ayuda a entender cómo se pasa una versión nueva a producción sin exponer a todos los usuarios a la vez y cómo se vuelve atrás si algo falla; no es una guía de una herramienta de despliegue concreta.

## El problema

La forma más simple de desplegar es detener la versión vieja y arrancar la nueva en todas las instancias. Tiene dos problemas. Mientras dura el cambio, el servicio no responde. Y si la versión nueva tiene un defecto que las pruebas no vieron, lo ven todos los usuarios al mismo tiempo, y volver atrás exige otro despliegue completo en el peor momento.

[CI/CD y *feature flags*](ci-cd-y-feature-flags.md) separa desplegar de lanzar una función. Esta página trata la parte anterior: cómo llega el binario nuevo a producción.

## La idea central

Dos técnicas reducen el riesgo de ese paso, cada una por un camino distinto:

- **Azul-verde** (*blue-green*). Martin Fowler la describe como tener dos entornos de producción lo más parecidos posible. Uno, el azul, atiende el tráfico; en el otro, el verde, se despliega y se prueba la versión nueva. Cuando está lista, el *router* pasa todas las peticiones al verde. Volver atrás es mover el *router* otra vez al azul.
- **Canary.** Danilo Sato, en el sitio de Fowler, la define como entregar la versión nueva primero a un grupo pequeño de usuarios y después al resto. Según el mismo artículo, el nombre viene de los mineros que bajaban a las minas de carbón con un canario en una jaula. Si el grupo pequeño muestra problemas, se devuelve su tráfico a la versión anterior.

El libro de trabajo de SRE de Google define el *canarying* como un despliegue parcial y limitado en el tiempo de un cambio, **junto con su evaluación**. La parte que recibe el cambio es el canario y el resto es el grupo de control. Lo que hace útil al canario es comparar las señales de los dos grupos al mismo tiempo, no solo mirar si el canario sigue vivo.

## Cómo se estructura

```mermaid
flowchart LR
    U[Usuarios] --> R{Router}
    R -->|95 %| V1[v1 estable]
    R -->|5 %| V2[v2 canario]
    V1 --> M[Métricas por versión]
    V2 --> M
    M --> D{¿v2 peor que v1?}
    D -->|no| S[Subir el porcentaje]
    D -->|sí| A[Devolver todo a v1]
```

| | Azul-verde | Canary |
| --- | --- | --- |
| Quién ve la versión nueva primero | Todos a la vez, después de probarla en el entorno inactivo | Un porcentaje pequeño, que crece por etapas |
| Recursos | Dos entornos completos durante el cambio | Unas pocas instancias más |
| Vuelta atrás | Mover el *router* al entorno anterior | Devolver el tráfico del canario a la versión estable |
| Qué detecta | Fallos que aparecen al probar el entorno verde antes del cambio | Fallos que solo aparecen con tráfico real, medidos contra el grupo de control |

Cuatro decisiones definen un canario:

1. **Quién entra.** Sato menciona una muestra al azar, empleados internos primero, o usuarios elegidos por perfil o por región. Conviene que un mismo usuario caiga siempre del mismo lado, para que no alterne entre versiones en cada petición.
2. **Qué métricas comparar.** El libro de SRE pide ordenarlas por qué tan bien indican problemas que el usuario percibe: tasa de errores y latencia antes que uso de CPU. Son las mismas señales de [SLI, SLO y alertas](slos-y-alertas.md).
3. **Cuánto y por cuánto tiempo.** Según el mismo libro, el canario debe ser lo bastante grande y durar lo suficiente para representar al despliegue completo, y recomienda correr un solo canario a la vez.
4. **Cuándo abortar.** Una regla escrita antes de empezar, con un margen que tolere el ruido normal de las métricas.

Las dos técnicas comparten una condición con la base de datos: durante el cambio conviven dos versiones del código contra el mismo esquema. Fowler propone separar el despliegue de los cambios de esquema del de la aplicación: primero un esquema que sirva a las dos versiones, después el código nuevo, y al final se quita lo que solo usaba la vieja. Es la técnica de expandir y contraer de [migraciones de esquema](../datos/migraciones-de-esquema.md).

## Cuándo no usarlo

- **Software que se instala en el dispositivo del usuario.** Sato advierte que en ese caso controlas menos cuándo llega la actualización, así que no puedes devolver a los usuarios a la versión anterior moviendo tráfico.
- **Un servicio con poco tráfico.** Con unas decenas de peticiones por hora, un canario del 5 % no junta en un día los datos suficientes para distinguir un defecto del ruido. Ahí suele servir más un azul-verde con buenas pruebas de humo.
- **Cambios que no se pueden repartir por usuario**, como una migración de datos que reescribe una tabla entera. El canario de la aplicación no protege contra eso; ese cambio necesita su propio plan de vuelta atrás.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Un defecto afecta a pocos usuarios antes de detectarse | Dos versiones vivas a la vez, con su compatibilidad que cuidar |
| La vuelta atrás es mover tráfico, no desplegar otra vez | Métricas separadas por versión y reglas para comparar |
| La decisión de promover se apoya en datos de producción | Despliegues más largos, por las etapas de observación |

## Confusiones frecuentes

- **"Si el canario no se cae, está bien."** El libro de SRE pide comparar contra el grupo de control. Un canario que responde pero falla el 4 % de las peticiones sigue vivo, y solo la comparación lo delata.
- **"Una diferencia en la primera etapa ya es una señal."** Con pocas peticiones, las tasas varían por azar. En el ejemplo de abajo, la versión sin defectos marca 0,78 % de errores contra 0,41 % en una etapa; por eso la regla tiene un margen y una muestra mínima.
- **"Azul-verde no necesita compatibilidad con la base."** Fowler la señala justo como la parte difícil: el entorno azul tiene que poder volver a atender con el esquema que dejó el verde.
- **"Volver atrás deshace todo."** Mover el tráfico deshace el código, no los datos que la versión nueva ya escribió. Los mensajes enviados y los registros creados durante el canario siguen ahí.

## Ejemplo

Simulación en Java 21 de un canario por etapas (5 %, 25 % y 50 % de los usuarios) con una regla de aborto: se revierte si la versión nueva supera en más de un punto porcentual la tasa de errores del grupo de control, siempre que el canario haya recibido al menos 500 peticiones. Corre dos veces, con una versión sin defectos y con una que falla el 4 % de las peticiones. El generador aleatorio usa una semilla fija para que la salida sea la misma en cada ejecución. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado.

```java
import java.util.List;
import java.util.Random;

public class DespliegueCanary {

    // Porcentaje de usuarios que ve la versión nueva en cada etapa de análisis.
    static final List<Integer> ETAPAS = List.of(5, 25, 50);
    static final int PETICIONES_POR_ETAPA = 20_000;
    static final int MUESTRA_MINIMA = 500;
    static final double TASA_DE_ERROR_ESTABLE = 0.005;
    // Se revierte si la versión nueva falla más de 1 punto porcentual por encima de la estable.
    static final double MARGEN = 0.01;

    record Grupo(int peticiones, int errores) {
        double tasa() {
            return (double) errores / peticiones;
        }
    }

    public static void main(String[] args) {
        desplegar("v2 sin defectos", 0.005);
        desplegar("v2 con un defecto que afecta al 4 % de las peticiones", 0.04);
    }

    static void desplegar(String nombre, double tasaDeErrorNueva) {
        System.out.println("== " + nombre);
        Random azar = new Random(42); // semilla fija: la salida es la misma en cada ejecución

        for (int porcentaje : ETAPAS) {
            int petCanary = 0, errCanary = 0, petControl = 0, errControl = 0;
            for (int i = 0; i < PETICIONES_POR_ETAPA; i++) {
                int usuario = azar.nextInt(100_000);
                // Cada usuario cae siempre en el mismo grupo, y al subir el porcentaje
                // los que ya estaban en la versión nueva se quedan en ella.
                boolean enCanary = Math.floorMod(usuario * 31 + 7, 100) < porcentaje;
                double probabilidadDeError = enCanary ? tasaDeErrorNueva : TASA_DE_ERROR_ESTABLE;
                boolean fallo = azar.nextDouble() < probabilidadDeError;
                if (enCanary) {
                    petCanary++;
                    if (fallo) errCanary++;
                } else {
                    petControl++;
                    if (fallo) errControl++;
                }
            }
            var canary = new Grupo(petCanary, errCanary);
            var control = new Grupo(petControl, errControl);
            System.out.printf("  %2d %%: nueva %.2f %% de errores (%d peticiones), estable %.2f %% (%d)%n",
                    porcentaje, canary.tasa() * 100, canary.peticiones(),
                    control.tasa() * 100, control.peticiones());

            if (canary.peticiones() < MUESTRA_MINIMA) {
                System.out.println("  -> muestra insuficiente: se repite la etapa antes de decidir");
                return;
            }
            if (canary.tasa() > control.tasa() + MARGEN) {
                System.out.println("  -> se revierte: todo el tráfico vuelve a la versión estable");
                return;
            }
        }
        System.out.println("  -> se promueve: la versión nueva recibe el 100 % del tráfico");
    }
}
```

Salida:

```text
== v2 sin defectos
   5 %: nueva 0.32 % de errores (950 peticiones), estable 0.60 % (19050)
  25 %: nueva 0.78 % de errores (5004 peticiones), estable 0.41 % (14996)
  50 %: nueva 0.52 % de errores (10025 peticiones), estable 0.44 % (9975)
  -> se promueve: la versión nueva recibe el 100 % del tráfico
== v2 con un defecto que afecta al 4 % de las peticiones
   5 %: nueva 3.68 % de errores (950 peticiones), estable 0.60 % (19050)
  -> se revierte: todo el tráfico vuelve a la versión estable
```

La versión con el defecto se detuvo en la primera etapa, con 950 peticiones, es decir, cerca del 5 % del tráfico de esa etapa; sin canario, el 4 % de error habría llegado a todos. La versión sin defectos muestra el ruido del que habla la sección anterior: en la etapa del 25 % su tasa casi duplica la del control aunque las dos versiones tienen la misma probabilidad real de fallar (0,5 %). Con un margen de cero, esa etapa habría revertido una versión sana. Una regla real mira más de una métrica, como la latencia además de los errores, pero las decisiones son las mismas: qué medir, cuánto margen tolerar y con qué muestra decidir.

## Referencias

- Fowler, M. (2010). *Blue Green Deployment*. martinfowler.com. <https://martinfowler.com/bliki/BlueGreenDeployment.html> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20261201022228/https://martinfowler.com/bliki/BlueGreenDeployment.html)). Dos entornos de producción, cambio en el *router*, vuelta atrás y cómo separar los cambios de esquema del despliegue de la aplicación.
- Sato, D. (2014). *Canary Release*. martinfowler.com. <https://martinfowler.com/bliki/CanaryRelease.html> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20261218161809/https://martinfowler.com/bliki/CanaryRelease.html)). Definición, formas de elegir a los usuarios, vuelta atrás y desventajas (varias versiones, esquema compartido, software instalado en el cliente).
- Warner, A. y Davidovič, Š., con Hidalgo, A., Beyer, B., Smith, K. y Duftler, M. (s. f.). *Canarying Releases*. En *The Site Reliability Workbook*, Google. <https://sre.google/workbook/canarying-releases/> (consultado el 2026-12-20; [copia archivada](https://web.archive.org/web/20261216090738/https://sre.google/workbook/canarying-releases/)). Secciones "What Is Canarying?", "Choosing a Canary Population and Duration" y "Metrics Should Indicate Problems".

Última revisión: 2026-12-20
