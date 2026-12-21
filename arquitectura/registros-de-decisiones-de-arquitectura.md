# Registros de decisiones de arquitectura (ADR)

<!-- cspell:words Cognitect Nygard deshacerla idempotente idempotentes reinicios relevador -->

> **Tipo de página:** explicación. Te ayuda a entender para qué sirve dejar por escrito una decisión de arquitectura y qué debe llevar el registro; no es una comparación de plantillas o herramientas.

## El problema

Una persona nueva en el equipo pregunta por qué los eventos de pedidos pasan por una tabla `outbox` en vez de publicarse directo en la cola. Nadie recuerda bien. Quien lo decidió se fue hace un año, la discusión fue en una llamada, y el único rastro es un mensaje de chat que dice "vamos con outbox". La persona nueva tiene dos opciones malas: aceptar la decisión sin entenderla, aunque las condiciones ya hayan cambiado, o deshacerla sin saber qué problema resolvía.

Michael Nygard describe ese dilema en el artículo donde propuso los ADR: sin la justificación, un desarrollador que llega después solo puede aceptar ciegamente o cambiar ciegamente.

## La idea central

Un **registro de decisión de arquitectura** (*Architecture Decision Record*, ADR) es un archivo de texto corto que captura una decisión significativa, las fuerzas que llevaron a ella y sus consecuencias. Nygard lo plantea con un formato parecido al de los patrones de Alexander, y con un límite claro: una o dos páginas, para que alguien lo lea y lo mantenga.

"Significativa", según Nygard, quiere decir que afecta la estructura, las características no funcionales, las dependencias, las interfaces o las técnicas de construcción: elegir una base de datos, adoptar un patrón como [outbox](../sistemas-distribuidos/outbox-y-eventos.md), partir un monolito, fijar una estrategia de versionado de la API. Elegir el nombre de una variable no lo es.

## Cómo se estructura

Nygard propone cinco secciones:

| Sección | Qué contiene |
| --- | --- |
| Título | Una frase nominal corta que nombra la decisión |
| Contexto | Las fuerzas en juego (técnicas, políticas, sociales y del proyecto), descritas como hechos, incluidas las tensiones entre ellas |
| Decisión | La respuesta a esas fuerzas, en voz activa y oraciones completas, que suele empezar con "Vamos a..." |
| Estado | Propuesta, aceptada, obsoleta o reemplazada, con referencia al ADR que la reemplaza |
| Consecuencias | Cómo queda el contexto después de aplicarla: lo positivo, lo negativo y lo neutral |

Además de las secciones, tres reglas de manejo del mismo artículo:

- **Numeración secuencial**, sin reutilizar números.
- **En el repositorio del proyecto**, junto al código, en un formato de texto ligero como Markdown. Nygard propone la ruta `doc/arch/adr-NNN.md`.
- **No se borran.** Si una decisión se revierte, el ADR viejo se conserva marcado como reemplazado y se escribe uno nuevo. Así queda claro qué se decidió, cuándo y por qué dejó de valer.

```mermaid
stateDiagram-v2
    [*] --> Propuesta
    Propuesta --> Aceptada
    Aceptada --> Obsoleta
    Aceptada --> Reemplazada: un ADR nuevo la sustituye
```

El ADR se puede revisar como cualquier cambio de código: se abre un PR con el archivo en estado "Propuesta", se discute en la [revisión de código](../git/code-review.md) y al fusionarlo pasa a "Aceptada".

## Cuándo no usarlo

- **Para decisiones fáciles de revertir y de alcance local**, como una biblioteca de utilidades interna de un módulo. El costo de escribirlo supera el de rehacerla.
- **Como documentación del sistema.** Un ADR explica una decisión en un momento; no describe cómo funciona el sistema hoy. Para eso hacen falta otros documentos.
- **Escrito después para justificar algo ya hecho**, sin contexto real ni alternativas. Un registro así no ayuda a quien llega después a evaluar si la decisión sigue vigente.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Quien llega después entiende por qué el sistema es como es | Tiempo para escribir y revisar cada registro |
| Decisiones discutidas antes de implementarlas, por escrito | Disciplina para marcar los registros reemplazados |
| Historia de decisiones versionada con el código | Un archivo más que puede quedar desactualizado si nadie lo cuida |

## Confusiones frecuentes

- **"Un ADR es un documento de diseño."** Un documento de diseño describe una solución completa. Un ADR registra una sola decisión y su porqué, en una o dos páginas.
- **"Si cambiamos de opinión, editamos el ADR."** Se escribe uno nuevo que reemplaza al anterior. El viejo queda como registro de lo que se pensó.
- **"El contexto es la opinión del equipo."** Nygard pide describir las fuerzas como hechos, sin juicio. La opinión va en la decisión, y sus costos en las consecuencias.
- **"Las consecuencias son las ventajas."** Incluyen lo negativo y lo neutral. Un ADR sin costos no le dice a nadie cuándo dejaría de convenir.

## Ejemplo

Un ADR en Markdown, siguiendo las secciones de Nygard. Es un documento, no código, así que no hay nada que compilar.

```markdown
# ADR 0007: Publicar los eventos de pedidos con el patrón outbox

Fecha: 2026-12-21

## Estado

Aceptada. Reemplaza a [ADR 0004](0004-publicar-eventos-directo-en-la-cola.md).

## Contexto

El servicio de pedidos guarda el pedido en PostgreSQL y publica `PedidoConfirmado` en RabbitMQ.
Hoy publica justo después del `commit`. En noviembre hubo 37 pedidos guardados cuyo evento no
se publicó porque el proceso se reinició entre el `commit` y el envío; inventario no apartó
esos productos. RabbitMQ y PostgreSQL no comparten una transacción. El equipo tiene experiencia
con PostgreSQL y ninguna con transacciones distribuidas.

## Decisión

Vamos a guardar cada evento en una tabla `outbox_eventos` dentro de la misma transacción que
el pedido. Un proceso relevador leerá los eventos pendientes cada segundo, los publicará en
RabbitMQ y los marcará como enviados.

## Consecuencias

- Un pedido guardado siempre deja su evento guardado; ya no se pierden por reinicios.
- El evento puede publicarse más de una vez si el relevador falla después de enviar y antes de
  marcar. Los consumidores deben ser idempotentes; inventario ya lo es, correo no.
- La publicación se retrasa hasta un segundo más.
- Hay un proceso más que desplegar y vigilar, y una tabla que limpiar.
```

El contexto da hechos verificables (cuántos pedidos, cuándo, qué no comparten) en vez de "la publicación es poco confiable". La decisión es una sola y en voz activa. Las consecuencias incluyen el costo que crea (duplicados) y la tarea que deja pendiente (hacer idempotente el consumidor de correo), que es lo que alguien necesitaría saber para revisarla dentro de un año.

## Referencias

- Nygard, M. (2011). *Documenting Architecture Decisions*. Cognitect. <https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261216105233/https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)). Problema de aceptar o cambiar a ciegas, qué decisiones son significativas, las cinco secciones, numeración, ubicación en el repositorio, decisiones reemplazadas y extensión de una o dos páginas.

Última revisión: 2026-12-21
