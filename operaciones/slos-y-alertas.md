# SLI, SLO y alertas

<!-- cspell:words SLI SLIs SLO SLOs SLA SLAs Beyer Petoff Murphy Rensin Kawahara Thorne Thurgood Lenton Quinito Tolchanov Trdin Newton-King Chubby Micrometer Actuator Prometheus promtool expr burn rate page ticket throughput percentil percentiles nueves cubeta balanceador doceava Rapido PedidosConsumoRapido PedidosConsumoLento histogram quantile Grafana observabilidad prometheus accionable -->

> **Tipo de página:** explicación. Te ayuda a decidir qué medir de un servicio, cuánto fallo tolerar y cuándo despertar a alguien; no es una guía de configuración de Prometheus.

## El problema

La API de pedidos tiene alertas por CPU, memoria y conexiones a la base de datos. Una noche suena el teléfono de guardia porque la CPU pasó del 80 %, y ningún cliente nota nada. Otra noche, el 2 % de los `POST /pedidos` falla durante horas y no salta ninguna alerta, porque ninguna máquina parece estar mal.

De día hay otra discusión. Producto quiere lanzar todos los días; quien hace guardia pide frenar hasta que el servicio se estabilice. Sin un número acordado, gana quien insiste más.

## La idea central

El capítulo 4 del libro *Site Reliability Engineering* de Google, "Service Level Objectives", define tres términos:

- **SLI** (*service level indicator*, indicador de nivel de servicio): una medida cuantitativa, definida con cuidado, de un aspecto del servicio. Para la disponibilidad, el libro propone la proporción de peticiones bien formadas que tienen éxito.
- **SLO** (*service level objective*, objetivo de nivel de servicio): el valor o rango que debe cumplir un SLI. Por ejemplo, "el 99,9 % de los `POST /pedidos` de los últimos 30 días responde sin un error 5xx".
- **SLA** (*service level agreement*, acuerdo de nivel de servicio): un contrato con los usuarios, explícito o implícito, que incluye consecuencias por cumplir o incumplir los SLO que contiene. El libro da una prueba: si no hay una consecuencia explícita, como una devolución de dinero, casi seguro estás ante un SLO.

**100 % no es el objetivo.** El capítulo 3, "Embracing Risk", da tres razones. Cada mejora adicional de fiabilidad puede costar hasta cien veces más que la anterior. Las personas que trabajan en reducir riesgo no construyen funciones. Y el usuario no lo percibe: con un teléfono que funciona el 99 % del tiempo, no distingue entre 99,99 % y 99,999 %.

**El presupuesto de error** (*error budget*) es lo que queda entre el SLO y el 100 %. Con un SLO de 99,9 %, el 0,1 % de las peticiones del periodo puede fallar. El capítulo 3 lo usa para resolver la discusión del principio: mientras el servicio cumpla su SLO, los [lanzamientos](ci-cd-y-feature-flags.md) siguen; si el presupuesto se agota, se detienen temporalmente y el esfuerzo va a la estabilidad. Para el libro, su ventaja principal es que da a producto y al equipo de SRE, que se ocupa de la fiabilidad, un incentivo común.

## Cómo se estructura

**1. Elige pocos SLI, vistos desde el usuario.** El capítulo 4 advierte que no conviene convertir en SLI cada métrica que puedes medir; unos pocos indicadores representativos bastan. Para un servicio que atiende peticiones de usuarios, los habituales son disponibilidad, latencia y rendimiento (*throughput*).

**2. Mide la latencia con percentiles.** El promedio oculta la cola. El libro pone el caso de una mediana de 50 ms con un 5 % de peticiones veinte veces más lentas, que un promedio no deja ver. Sus ejemplos de SLO de latencia tienen la forma "el 99 % de las llamadas termina en menos de 100 ms".

**3. Fija el objetivo con criterio, no con el dato de hoy.** El mismo capítulo recomienda no copiar el rendimiento actual, mantener un SLO interno más estricto que el que se publica, tener tan pocos SLO como sea posible y empezar con un objetivo flexible que se ajusta con el tiempo.

**4. Alerta por el SLO, no por cada causa.** La [página de observabilidad](logs-metricas-y-trazas.md) ya explica la diferencia entre síntomas y causas, y las cuatro señales doradas. Para alertas, el capítulo 6, "Monitoring Distributed Systems", añade dos reglas: cada aviso debe pedir una acción, y esa acción debe requerir criterio humano; si una respuesta mecánica alcanza, no debería despertar a nadie. Un SLO incumplido es un síntoma con número.

**5. Alerta por la velocidad de consumo.** El capítulo "Alerting on SLOs" de *The Site Reliability Workbook* (capítulo 5) define la **tasa de consumo** (*burn rate*) como la velocidad a la que el servicio gasta su presupuesto de error, en relación con el SLO. Con una tasa de 1 el presupuesto dura exactamente el periodo. Con un SLO de 99,9 % en 30 días, una tasa de 10 lo agota en 3 días y una de 1000, en unos 43 minutos.

La parte del presupuesto que se consume es la tasa multiplicada por la duración de la ventana de alerta y dividida por la duración del periodo. El capítulo recomienda, para un SLO de 99,9 % en 30 días, empezar con estos umbrales:

| Presupuesto consumido | Ventana larga | Ventana corta | Tasa de consumo | Aviso |
| --- | --- | --- | --- | --- |
| 2 % | 1 hora | 5 minutos | 14,4 | Aviso urgente (*page*) |
| 5 % | 6 horas | 30 minutos | 6 | Aviso urgente |
| 10 % | 3 días | 6 horas | 1 | *Ticket*, que se atiende el siguiente día hábil |

Cada fila combina dos ventanas. La larga evita avisar por picos que apenas tocan el presupuesto. La corta, de una doceava parte de la larga según la guía del capítulo, hace que la alerta deje de sonar pocos minutos después de que el problema se resuelve. Y varias tasas cubren lo que una sola deja pasar: el capítulo muestra que una alerta única por tasa 36 en una hora nunca avisa de una tasa 35, que agota el presupuesto de 30 días en unas 20,5 horas.

## Cuándo no usarlo

- **Servicios con muy poco tráfico.** Con pocas peticiones, un solo fallo mueve mucho la proporción. El capítulo del *workbook* propone generar tráfico artificial, agrupar servicios pequeños, hacer el producto más tolerante a un fallo aislado (con reintentos, por ejemplo) o, como decisión de producto, bajar el SLO o alargar la ventana.
- **Un SLO que nunca cambia una decisión.** El capítulo 4 sugiere quitar el SLO que nunca ayuda a decidir una prioridad. Si nadie va a frenar un lanzamiento cuando se agote el presupuesto, el número solo decora un panel.
- **Como sustituto de mirar las causas.** El SLO avisa de que el usuario sufre; para saber por qué, siguen haciendo falta las métricas, trazas y registros de la [página de observabilidad](logs-metricas-y-trazas.md).

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Un criterio medible para elegir entre lanzar y estabilizar | Tiempo para acordar SLI y SLO con producto, y para revisarlos |
| Avisos que corresponden a lo que nota el usuario | Las alertas por causa ya no despiertan a nadie y alguien tiene que mirarlas de día |
| Menos avisos inútiles: cada uno pide una acción | Reglas de alerta más difíciles de leer y de probar |

## Confusiones frecuentes

- **"SLA y SLO son lo mismo."** El capítulo 4 reconoce que mucha gente dice SLA cuando habla de un SLO. La diferencia es la consecuencia pactada: el SLA la tiene, el SLO no.
- **"Más nueves siempre es mejor."** Cada nueve cuesta mucho más que el anterior y gasta trabajo que podría ir a funciones que el usuario sí nota.
- **"Si el promedio de latencia está bien, el servicio está bien."** El promedio esconde a los usuarios que esperan veinte veces más. Usa percentiles; [percentiles de latencia](../rendimiento/percentiles-de-latencia.md) explica por qué y cómo crece la cola con el *fan-out*.
- **"Alerta cuando la tasa de errores supere el SLO durante diez minutos."** Es el primer enfoque que analiza el *workbook*, y su defecto es la precisión: con un SLO de 99,9 % podrías recibir hasta 144 avisos al día, no atender ninguno y aun así cumplir el SLO.
- **"Superar el SLO de sobra no tiene costo."** Los usuarios se apoyan en lo que el servicio ofrece de verdad, no en lo que promete. El capítulo 4 cuenta que el servicio de bloqueos Chubby de Google se volvió tan fiable que otros equipos dependían de él como si nunca fallara; el equipo de SRE empezó a provocar caídas planificadas cuando un trimestre pasaba sin fallos reales.

## Ejemplo

Dominio de pedidos con Java 21 y Spring Boot 3.5, con `spring-boot-starter-actuator` y `micrometer-registry-prometheus`. Actuator mide cada petición de Spring MVC con la métrica `http.server.requests`, que Prometheus recibe como `http_server_requests_seconds_*`. Estas propiedades exponen `/actuator/prometheus` y publican el histograma, con un límite de cubeta en 300 ms para el SLO de latencia:

```properties
management.endpoints.web.exposure.include=health,prometheus
management.metrics.distribution.percentiles-histogram.http.server.requests=true
management.metrics.distribution.slo.http.server.requests=300ms
```

Con un controlador que crea pedidos y lanza `IllegalStateException` cuando no hay inventario, tres `POST /pedidos` correctos y uno fallido producen, entre otras, estas series:

```text
http_server_requests_seconds_count{error="none",exception="none",method="POST",outcome="SUCCESS",status="201",uri="/pedidos"} 3
http_server_requests_seconds_count{error="IllegalStateException",exception="IllegalStateException",method="POST",outcome="SERVER_ERROR",status="500",uri="/pedidos"} 1
http_server_requests_seconds_bucket{error="none",exception="none",method="POST",outcome="SUCCESS",status="201",uri="/pedidos",le="0.3"} 3
```

Comprobado con JDK 21.0.13, Spring Boot 3.5.8 y Maven 3.9.11: la aplicación arrancó, recibió las cuatro peticiones y `/actuator/prometheus` devolvió esas series con esas etiquetas.

Los dos SLI, sobre una ventana de 30 días:

- **Disponibilidad:** proporción de `POST /pedidos` que no responde 5xx. SLO: 99,9 %. Un 400 por una petición mal formada no cuenta como fallo del servicio.
- **Latencia:** proporción de `POST /pedidos` que responde en 300 ms o menos, lo mismo que pedir que el percentil 99 no pase de 300 ms. SLO: 99 %.

Las reglas de Prometheus calculan la proporción de errores en cada ventana y la comparan con la tasa de consumo multiplicada por el presupuesto (0,001). La regla no está probada: no se cargó en un servidor Prometheus ni se validó con `promtool`. Se omiten las reglas de las ventanas de 30 minutos, 6 horas y 3 días, que siguen el mismo patrón que las de 5 minutos y 1 hora:

```yaml
groups:
  - name: slo-pedidos
    rules:
      - record: slo:pedidos_errores:ratio_rate5m
        expr: |
          sum(rate(http_server_requests_seconds_count{method="POST", uri="/pedidos", status=~"5.."}[5m]))
          /
          sum(rate(http_server_requests_seconds_count{method="POST", uri="/pedidos"}[5m]))
      - record: slo:pedidos_errores:ratio_rate1h
        expr: |
          sum(rate(http_server_requests_seconds_count{method="POST", uri="/pedidos", status=~"5.."}[1h]))
          /
          sum(rate(http_server_requests_seconds_count{method="POST", uri="/pedidos"}[1h]))
      - alert: PedidosConsumoRapido
        expr: |
          (slo:pedidos_errores:ratio_rate1h > (14.4 * 0.001) and slo:pedidos_errores:ratio_rate5m > (14.4 * 0.001))
          or
          (slo:pedidos_errores:ratio_rate6h > (6 * 0.001) and slo:pedidos_errores:ratio_rate30m > (6 * 0.001))
        labels:
          severity: page
      - alert: PedidosConsumoLento
        expr: slo:pedidos_errores:ratio_rate3d > 0.001 and slo:pedidos_errores:ratio_rate6h > 0.001
        labels:
          severity: ticket
```

El SLI de latencia usa la cubeta de 300 ms en lugar de los errores, y el percentil 99 para un panel sale de `histogram_quantile`:

```text
sum(rate(http_server_requests_seconds_bucket{method="POST", uri="/pedidos", le="0.3"}[5m]))
  / sum(rate(http_server_requests_seconds_count{method="POST", uri="/pedidos"}[5m]))

histogram_quantile(0.99, sum by (le) (rate(http_server_requests_seconds_bucket{method="POST", uri="/pedidos"}[5m])))
```

Esta métrica se mide dentro de la aplicación. Una petición que no llega a Spring, porque cayó el balanceador o la instancia, no cuenta como fallo. Si eso te preocupa, completa el SLI con mediciones desde fuera.

En C# con .NET 8, ASP.NET Core registra la duración de cada petición en la métrica `http.server.request.duration`; las reglas se arman igual, cambiando el nombre de la métrica y sus etiquetas.

## Referencias

- Beyer, B., Jones, C., Petoff, J. y Murphy, N. R. (eds.) (2016). *Site Reliability Engineering*. O'Reilly. Capítulo 3, *Embracing Risk*. <https://sre.google/sre-book/embracing-risk/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261201001451/https://sre.google/sre-book/embracing-risk/)). Costo de cada mejora de fiabilidad, el ejemplo del teléfono al 99 % y el presupuesto de error como regla para seguir o detener lanzamientos.
- Beyer, B., Jones, C., Petoff, J. y Murphy, N. R. (eds.) (2016). *Site Reliability Engineering*. O'Reilly. Capítulo 4, *Service Level Objectives*. <https://sre.google/sre-book/service-level-objectives/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261214153401/https://sre.google/sre-book/service-level-objectives/)). Definiciones de SLI, SLO y SLA, percentiles frente a promedios, consejos para fijar objetivos y el caso de Chubby.
- Beyer, B., Jones, C., Petoff, J. y Murphy, N. R. (eds.) (2016). *Site Reliability Engineering*. O'Reilly. Capítulo 6, *Monitoring Distributed Systems*. <https://sre.google/sre-book/monitoring-distributed-systems/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261216104634/https://sre.google/sre-book/monitoring-distributed-systems/)). Sección *Tying These Principles Together*: cada aviso debe ser accionable y requerir criterio humano.
- Thurgood, S., Frame, J., Lenton, A., Quinito, C., Tolchanov, A. y Trdin, N. (2018). *Alerting on SLOs*. En Beyer, B., Murphy, N. R., Rensin, D. K., Kawahara, K. y Thorne, S. (eds.), *The Site Reliability Workbook*. O'Reilly. ISBN 978-1-4920-2949-6. Capítulo 5. <https://sre.google/workbook/alerting-on-slos/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261006074338/https://sre.google/workbook/alerting-on-slos/)). Definición de tasa de consumo, los seis enfoques, la tabla de umbrales para 99,9 %, la guía de la ventana corta y los servicios con poco tráfico.
- Spring (s. f.). *Metrics* (Spring Boot 3.5 Reference). <https://docs.spring.io/spring-boot/3.5/reference/actuator/metrics.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260617182930/https://docs.spring.io/spring-boot/3.5/reference/actuator/metrics.html)). Nombre `http.server.requests`, endpoint `/actuator/prometheus` y propiedades `percentiles-histogram` y `slo`.
- Spring (s. f.). *Observability Support* (Spring Framework Reference). <https://docs.spring.io/spring-framework/reference/integration/observability.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261011153429/https://docs.spring.io/spring-framework/reference/integration/observability.html)). Etiquetas `method`, `outcome`, `status`, `uri` y `error` de las peticiones HTTP del servidor.
- Micrometer (s. f.). *Micrometer Prometheus*. <https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260901220020/https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html)). Series `_seconds_count`, `_seconds_sum`, `_seconds_max` y `_seconds_bucket` de un temporizador.
- Prometheus (s. f.). *Recording rules* y *Alerting rules*. <https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261212205545/https://prometheus.io/docs/prometheus/latest/configuration/recording_rules/)) y <https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261208141339/https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)). Formato de `record`, `alert`, `expr` y `labels`.
- Prometheus (s. f.). *Query functions*. <https://prometheus.io/docs/prometheus/latest/querying/functions/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261210215700/https://prometheus.io/docs/prometheus/latest/querying/functions/)). `histogram_quantile` con `sum by (le)`.
- Newton-King, J. (2024). *Introducing ASP.NET Core metrics and Grafana dashboards in .NET 8*. <https://devblogs.microsoft.com/dotnet/introducing-aspnetcore-metrics-and-grafana-dashboards-in-dotnet-8/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260616203202/https://devblogs.microsoft.com/dotnet/introducing-aspnetcore-metrics-and-grafana-dashboards-in-dotnet-8/)). Métrica `http.server.request.duration` de ASP.NET Core en .NET 8.

Última revisión: 2026-12-21
