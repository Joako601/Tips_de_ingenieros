# Replicación y particionado

<!-- cspell:words Kleppmann PACELC Rebalanceo Síncrona mezclarlos milisegundos particion pkey quórums rebalancear rebalanceo regclass síncrona síncronas tableoid timestamptz -->

> **Tipo de página:** explicación. Te ayuda a distinguir copiar los datos en varios servidores de repartirlos entre varios, y a reconocer qué problema resuelve cada uno; no es una guía para configurar réplicas o *sharding* en una base concreta.

## El problema

La base del servicio de pedidos vive en un solo servidor. Con el tiempo aparecen tres problemas distintos, y conviene no mezclarlos. El primero es que si ese servidor se cae, el servicio se cae con él. El segundo es que el tráfico de lectura (catálogo, historial, reportes) satura una máquina que también tiene que atender las escrituras. El tercero es que la tabla de pedidos crece tanto que borrar los pedidos de hace cinco años tarda horas y deja la tabla llena de espacio muerto, o que los datos ya no caben bien en un servidor.

"Agregar más servidores" responde a los tres, pero de dos formas que no se parecen: tener **copias** de los mismos datos en varios lugares, o **repartir** los datos para que cada lugar tenga una parte.

## La idea central

- **Replicación** es mantener una copia de los mismos datos en varios servidores. Sirve para seguir funcionando si uno se cae y para repartir las lecturas. No reduce el volumen que cada servidor guarda: cada réplica tiene todo.
- **Particionado** es dividir lo que lógicamente es una tabla grande en piezas físicas más pequeñas, según el valor de una columna llamada **clave de partición**. Si las piezas quedan en el mismo servidor, el beneficio es de mantenimiento y de consultas que tocan una sola pieza. Si quedan en servidores distintos, se le suele llamar ***sharding***, y es lo que permite que el volumen total supere lo que cabe en uno.

Las dos se combinan: lo habitual en sistemas grandes es particionar los datos y replicar cada partición.

## Cómo se estructura

### Replicación con un líder

La forma más común es la de un **líder** (o primario) que recibe todas las escrituras y varias **réplicas** (o seguidores) que reciben los cambios del líder y los aplican en el mismo orden. En PostgreSQL esto es la replicación por *streaming*: el primario envía su registro de cambios (WAL) a los servidores en espera, y con *hot standby* esos servidores aceptan consultas de solo lectura.

La decisión que define el comportamiento es cuándo se le confirma la escritura al cliente:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant L as Líder
    participant R as Réplica
    C->>L: INSERT pedido
    L->>L: escribe en su WAL
    alt asíncrona (por defecto en PostgreSQL)
        L-->>C: confirmado
        L->>R: envía el cambio
    else síncrona
        L->>R: envía el cambio
        R-->>L: guardado en disco
        L-->>C: confirmado
    end
```

- **Asíncrona.** El líder confirma sin esperar a la réplica. Es lo que hace PostgreSQL por defecto, y su documentación dice que el retraso entre el primario y la réplica suele ser menor a un segundo. El costo es que si el líder se cae justo después de confirmar, las últimas transacciones pueden no haber llegado a ninguna réplica y se pierden al promover una.
- **Síncrona.** El líder espera a que al menos una réplica confirme que guardó el cambio. La documentación de PostgreSQL señala que la espera mínima de cada escritura es el viaje de ida y vuelta entre los dos servidores, y que si la réplica síncrona se cae, las confirmaciones pueden quedarse esperando indefinidamente. El parámetro `synchronous_commit` decide hasta dónde se espera: con `on` basta que la réplica lo tenga en disco, con `remote_write` basta que lo haya recibido y escrito aunque no lo haya forzado a disco, y con `remote_apply` se espera a que el cambio sea visible para las consultas en la réplica.

Con réplicas asíncronas aparece el **retraso de replicación**: un cliente que escribe en el líder y lee enseguida de una réplica puede no ver su propio cambio. Martin Kleppmann describe en el capítulo 5 de *Designing Data-Intensive Applications* las garantías que se suelen pedir para mitigarlo, como leer tus propias escrituras (leer del líder lo que el usuario acaba de modificar) o lecturas monótonas (que el mismo usuario lea siempre de la misma réplica para no "retroceder en el tiempo"). [CAP, PACELC y consistencia eventual](../sistemas-distribuidos/cap-pacelc-y-consistencia-eventual.md) trata esas garantías en general.

Hay otros dos diseños, con varios líderes o sin líder (cualquier réplica acepta escrituras y se usan quórums), que Kleppmann describe en el mismo capítulo. Ganan disponibilidad a cambio de resolver escrituras en conflicto.

### Particionado dentro de un servidor

PostgreSQL ofrece particionado declarativo con tres formas:

| Forma | Cómo asigna cada fila | Uso típico |
| --- | --- | --- |
| Por rango (`RANGE`) | Según el intervalo en que cae la clave, como un mes de `creado_en` | Datos por fecha que se archivan o borran por periodos |
| Por lista (`LIST`) | Según una lista de valores, como el país | Pocos valores conocidos con datos separados |
| Por *hash* (`HASH`) | Según el residuo del *hash* de la clave entre un módulo | Repartir parejo cuando no hay un orden natural |

La documentación de PostgreSQL destaca dos ganancias. Una es la **poda de particiones** (*partition pruning*): si la consulta filtra por la clave de partición, el planificador descarta las particiones que no pueden tener filas que coincidan. La otra es que borrar datos viejos puede ser quitar una partición entera (`DROP TABLE` o `DETACH PARTITION`) en vez de un `DELETE` masivo. También marca una restricción que sorprende: una clave primaria o única en una tabla particionada tiene que incluir todas las columnas de la clave de partición, porque cada partición solo puede comprobar unicidad dentro de sí misma.

### Particionado entre servidores (*sharding*)

Cuando cada partición vive en un servidor distinto, el capítulo 6 de Kleppmann plantea las preguntas que hay que responder:

- **Rango o *hash*.** Por rango, las consultas por intervalos son eficientes, pero un patrón como "todos escriben en el día de hoy" carga una sola partición (un punto caliente). Por *hash*, la carga se reparte, pero una consulta por rango tiene que preguntar a todas.
- **Claves calientes.** Aun con *hash*, una clave muy popular (la cuenta de una celebridad) cae siempre en la misma partición.
- **Índices secundarios.** Buscar por una columna que no es la clave obliga a preguntar a todas las particiones (índice local en cada una) o a mantener un índice global particionado aparte, que se actualiza con retraso.
- **Rebalanceo.** Agregar servidores implica mover datos. Kleppmann advierte contra asignar con `hash(clave) % N`, porque al cambiar N se mueve casi todo; lo usual es crear muchas más particiones que servidores y mover particiones completas.

## Cuándo no usarlo

- **Réplicas para leer antes de medir.** Si la base está lenta por consultas sin índice o por el problema N+1, una réplica copia el problema. Revisa primero [índices](indices.md) y [ORM y el problema N+1](orm-y-problema-n-mas-1.md).
- **Réplicas de lectura en flujos que leen lo que acaban de escribir**, como confirmar un pedido y mostrarlo, sin una regla para mandar esa lectura al líder.
- **Particionar una tabla pequeña.** Si cabe holgada en memoria, las particiones agregan planificación y restricciones sin beneficio. La documentación de PostgreSQL sugiere considerarlo cuando la tabla excede la memoria física del servidor.
- ***Sharding* como primer paso para crecer.** Un servidor más grande, réplicas de lectura y particionado local resuelven mucho antes de tener que repartir datos entre servidores y aceptar consultas y transacciones entre particiones.

## Qué se gana y qué se pierde

| | Se gana | Se pierde |
| --- | --- | --- |
| Replicación asíncrona | Tolerancia a caídas, lecturas repartidas, escrituras sin esperar a la red | Lecturas viejas en réplicas y posible pérdida de las últimas escrituras al cambiar de líder |
| Replicación síncrona | Ninguna escritura confirmada se pierde si cae el líder | Cada escritura espera la red; si la réplica síncrona no responde, las escrituras se detienen |
| Particionado local | Poda de particiones y borrado barato de datos viejos | Clave primaria atada a la clave de partición; consultas sin la clave revisan todo |
| *Sharding* | Volumen y escrituras que superan un servidor | Consultas, índices y transacciones entre particiones, y rebalanceo |

## Confusiones frecuentes

- **"Una réplica es un respaldo."** Una réplica copia también los errores: un `DELETE` sin `WHERE` llega a todas las réplicas en milisegundos. Los respaldos con historia siguen siendo necesarios.
- **"Particionar y replicar son lo mismo."** Replicar copia todo en cada nodo; particionar divide los datos y cada nodo tiene una parte.
- **"Con particiones todas las consultas son más rápidas."** Solo las que filtran por la clave de partición. El ejemplo muestra que una consulta por otra columna recorre las cuatro.
- **"Replicación síncrona significa que todas las réplicas están al día."** En PostgreSQL basta que confirmen las réplicas configuradas como síncronas; las demás siguen siendo asíncronas, y aun la síncrona con `synchronous_commit = on` puede tener el cambio en disco sin haberlo aplicado todavía a sus consultas.

## Ejemplo

SQL contra PostgreSQL 16.15. Comprobado: ejecutado con `psql`. La tabla `pedidos` se particiona por *hash* de `cliente_id` en cuatro particiones, de modo que todos los pedidos de un cliente quedan juntos.

```sql
DROP TABLE IF EXISTS pedidos;

CREATE TABLE pedidos (
    id         bigint      NOT NULL,
    cliente_id bigint      NOT NULL,
    creado_en  timestamptz NOT NULL,
    total      numeric(10, 2) NOT NULL,
    PRIMARY KEY (cliente_id, id)  -- la clave primaria debe incluir la clave de partición
) PARTITION BY HASH (cliente_id);

CREATE TABLE pedidos_p0 PARTITION OF pedidos FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE pedidos_p1 PARTITION OF pedidos FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE pedidos_p2 PARTITION OF pedidos FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE pedidos_p3 PARTITION OF pedidos FOR VALUES WITH (MODULUS 4, REMAINDER 3);

-- 100 000 pedidos de 5 000 clientes.
INSERT INTO pedidos (id, cliente_id, creado_en, total)
SELECT g, (g % 5000) + 1, now() - (g % 365) * interval '1 day', (g % 997) + 0.50
FROM generate_series(1, 100000) AS g;

ANALYZE pedidos;

-- ¿Cómo quedaron repartidas las filas?
SELECT tableoid::regclass AS particion, count(*) AS filas
FROM pedidos GROUP BY 1 ORDER BY 1;

-- Consulta por la clave de partición: el planificador descarta 3 de las 4 particiones.
EXPLAIN (COSTS OFF) SELECT * FROM pedidos WHERE cliente_id = 42;

-- Consulta por otra columna: tiene que revisar las 4 particiones.
EXPLAIN (COSTS OFF) SELECT count(*) FROM pedidos WHERE creado_en > now() - interval '7 days';
```

Salida:

```text
 particion  | filas
------------+-------
 pedidos_p0 | 24380
 pedidos_p1 | 25480
 pedidos_p2 | 25600
 pedidos_p3 | 24540

                 QUERY PLAN
--------------------------------------------
 Bitmap Heap Scan on pedidos_p2 pedidos
   Recheck Cond: (cliente_id = 42)
   ->  Bitmap Index Scan on pedidos_p2_pkey
         Index Cond: (cliente_id = 42)

                            QUERY PLAN
------------------------------------------------------------------
 Aggregate
   ->  Append
         ->  Seq Scan on pedidos_p0 pedidos_1
               Filter: (creado_en > (now() - '7 days'::interval))
         ->  Seq Scan on pedidos_p1 pedidos_2
               Filter: (creado_en > (now() - '7 days'::interval))
         ->  Seq Scan on pedidos_p2 pedidos_3
               Filter: (creado_en > (now() - '7 days'::interval))
         ->  Seq Scan on pedidos_p3 pedidos_4
               Filter: (creado_en > (now() - '7 days'::interval))
```

El *hash* repartió las filas casi parejo, entre 24 380 y 25 600 por partición. La consulta por `cliente_id` solo toca `pedidos_p2`, porque el planificador calcula en qué partición puede estar el cliente 42. La consulta por fecha no puede descartar ninguna y recorre las cuatro: aquí convendría particionar por rango de `creado_en` si ese fuera el acceso principal, lo que muestra que la clave de partición se elige por las consultas más frecuentes.

Si la clave primaria no incluye la clave de partición, PostgreSQL rechaza la tabla:

```sql
CREATE TABLE malo (id bigint PRIMARY KEY, cliente_id bigint NOT NULL) PARTITION BY HASH (cliente_id);
```

```text
ERROR:  unique constraint on partitioned table must include all partitioning columns
DETAIL:  PRIMARY KEY constraint on table "malo" lacks column "cliente_id" which is part of the partition key.
```

## Referencias

- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O'Reilly Media. ISBN 978-1-449-37332-0. Cap. 5 (*Replication*): líderes y seguidores, replicación síncrona y asíncrona, problemas del retraso de replicación, replicación con varios líderes y sin líder. Cap. 6 (*Partitioning*): particionado por rango y por *hash*, puntos calientes, índices secundarios locales y globales, y por qué no rebalancear con *hash* módulo N.
- PostgreSQL Global Development Group (s. f.). *26.2. Log-Shipping Standby Servers*. PostgreSQL Documentation. <https://www.postgresql.org/docs/current/warm-standby.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261217121939/https://www.postgresql.org/docs/current/warm-standby.html)). Sección 26.2.5 (*Streaming Replication*): asíncrona por defecto y retraso típico menor a un segundo; sección 26.2.8 (*Synchronous Replication*): espera mínima de un viaje de ida y vuelta y niveles de `synchronous_commit`.
- PostgreSQL Global Development Group (s. f.). *5.13. Table Partitioning*. PostgreSQL Documentation. <https://www.postgresql.org/docs/current/ddl-partitioning.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261219042411/https://www.postgresql.org/docs/current/ddl-partitioning.html)). Introducción de la sección 5.13: definición, beneficios y regla práctica del tamaño frente a la memoria física; sección 5.13.2: formas por rango, lista y *hash*; sección 5.13.2.3: limitación de claves primarias y únicas; sección 5.13.4: poda de particiones.

Última revisión: 2026-12-21
