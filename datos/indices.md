# Índices en bases de datos

<!-- cspell:words Winand Markus Seq Bitmap Heap Cond Backward CONCURRENTLY INCLUDE columnList Jakarta HasIndex creacion Creacion idx cubriente Fetches Pérez milisegundos postgres nullable Multicolumn -->

> **Tipo de página:** explicación. Te ayuda a decidir qué índice necesita una consulta frecuente y a comprobarlo con el plan de ejecución; no es una referencia de todos los tipos de índice de PostgreSQL.

## El problema

La pantalla "Mis pedidos" muestra los pedidos de un cliente desde una fecha, los más recientes primero. Con mil pedidos de prueba responde al instante. Con un millón, cada consulta lee la tabla completa para quedarse con veinte filas.

La reacción habitual es agregar un índice por cada columna que aparece en un `WHERE`. Eso trae dos problemas. Un índice con las columnas en el orden equivocado casi no ayuda a la consulta. Y cada índice que agregas hace más lento cada `INSERT` y ocupa espacio, aunque ninguna consulta lo use.

## La idea central

Un **índice** es una estructura aparte de la tabla. Guarda una copia de las columnas indexadas, ordenada, y junto a cada valor un puntero a la fila. Crear un índice no cambia los datos de la tabla. Markus Winand lo compara con una guía telefónica: como está ordenada, encuentras un apellido sin leerla entera.

El tipo de índice por defecto en PostgreSQL es el **B-tree** (árbol B). Winand lo describe en dos partes:

- **Las hojas** (*leaf nodes*) guardan las entradas del índice en orden. Están unidas en una lista doblemente enlazada, así que se pueden recorrer hacia adelante o hacia atrás. Los datos de la tabla, en cambio, están en un *heap*: un montón sin orden.
- **El árbol** de nodos rama encima de las hojas permite llegar a la hoja correcta en pocos saltos. Está balanceado: la distancia de la raíz a cualquier hoja es la misma. Su profundidad crece muy despacio; Winand señala que índices con millones de entradas suelen tener cuatro o cinco niveles.

Según Winand, una búsqueda por índice tiene tres pasos: bajar por el árbol, seguir la cadena de hojas mientras haya coincidencias y leer la fila de la tabla por cada coincidencia. El primero está acotado por la profundidad. Los otros dos son los que pueden salir caros, porque dependen de cuántas entradas coinciden. La documentación de PostgreSQL indica que el planificador considera un B-tree para comparaciones con `=`, `<`, `<=`, `>` y `>=`, para construcciones equivalentes como `BETWEEN` e `IN`, para `IS NULL` y para `LIKE 'abc%'` anclado al inicio (con un matiz de *collation*). Además, un B-tree entrega las filas ya ordenadas, lo que puede ahorrar el paso de ordenar un `ORDER BY`.

## Cómo se estructura

**El orden de las columnas de un índice compuesto.** Un índice sobre `(cliente_id, fecha_creacion)` está ordenado por cliente y, dentro de cada cliente, por fecha. Es la guía telefónica ordenada por apellido y luego por nombre: sirve para buscar "Pérez" o "Pérez, Ana", pero no para buscar a todas las "Ana".

La documentación de PostgreSQL da la regla exacta. Las condiciones de igualdad sobre las primeras columnas, más una condición de desigualdad sobre la primera columna sin igualdad, limitan la parte del índice que se lee. Las condiciones sobre columnas más a la derecha se comprueban dentro del índice y ahorran visitas a la tabla, pero no reducen la parte del índice que se recorre. A esto se le suele llamar regla del **prefijo izquierdo**.

De ahí sale una guía práctica: primero las columnas que la consulta compara por igualdad, después la del rango o el orden. El índice `(cliente_id, fecha_creacion)` sirve a `WHERE cliente_id = ?`, a `WHERE cliente_id = ? AND fecha_creacion >= ?` y al `ORDER BY fecha_creacion` dentro de un cliente. No sirve bien a `WHERE fecha_creacion >= ?` sin cliente.

PostgreSQL 18 agregó el *skip scan*: el motor puede usar un índice compuesto aunque falte la condición sobre la primera columna, repitiendo la búsqueda por cada valor de esa columna. La documentación aclara que el planificador lo elige, en general, solo cuando la primera columna tiene pocos valores distintos. Con muchos valores distintos, prefiere leer la tabla.

**Leer `EXPLAIN` y `EXPLAIN ANALYZE`.** `EXPLAIN` muestra el plan que el planificador eligió, con estimaciones. Cada nodo lleva `cost=inicio..total` en unidades arbitrarias (no milisegundos), las filas estimadas (`rows`) y el ancho medio de fila en bytes (`width`).

`EXPLAIN ANALYZE` **ejecuta** la consulta y agrega lo que pasó: `actual time` en milisegundos, las filas reales y `loops`, el número de veces que corrió el nodo. Tiempo y filas son promedios por ejecución: para obtener el total, multiplica cada valor por `loops`. Como ejecuta de verdad, un `EXPLAIN ANALYZE` sobre un `UPDATE` o un `DELETE` modifica datos; la documentación recomienda envolverlo en `BEGIN` y `ROLLBACK`. Desde PostgreSQL 18, `ANALYZE` incluye la opción `BUFFERS`: `shared hit` son bloques encontrados en memoria y `read`, bloques leídos fuera de ella.

| Nodo | Qué hace | Cuándo lo elige el planificador |
| --- | --- | --- |
| `Seq Scan` | Lee toda la tabla y descarta lo que no cumple el `Filter` | No hay índice útil o la consulta devuelve buena parte de la tabla |
| `Index Scan` | Recorre el índice y lee la fila de la tabla por cada entrada, en el orden del índice | Pocas filas, o el orden del índice coincide con el `ORDER BY` |
| `Index Only Scan` | Responde con el índice; `Heap Fetches` cuenta las filas que aun así tuvo que buscar en la tabla | Todas las columnas de la consulta están en el índice y las páginas de la tabla están marcadas como visibles |
| `Bitmap Index Scan` + `Bitmap Heap Scan` | Junta en un mapa de bits las ubicaciones de las filas y después lee la tabla en orden físico | Muchas filas, o varias condiciones que combinan índices |

Además del nombre del nodo, mira estas líneas:

- **`Index Cond` frente a `Filter`.** `Index Cond` es lo que se resolvió con el índice; `Filter` se aplicó fila por fila después. `Rows Removed by Filter` dice cuántas filas se leyeron para nada.
- **Un nodo `Sort`.** Indica que el índice no entregó el orden pedido. El `Bitmap Heap Scan` lee la tabla en orden físico, así que pierde el orden del índice: si la consulta tiene `ORDER BY`, necesita un `Sort` encima.

**Lo que cuesta cada índice.** La documentación de PostgreSQL es directa: una vez creado, el sistema tiene que mantener el índice sincronizado con la tabla, y eso agrega trabajo a cada modificación. Winand llama al número de índices el factor dominante en el rendimiento de un `INSERT`: la sentencia no tiene `WHERE`, así que no aprovecha ningún índice y los paga todos.

- **`INSERT` y `DELETE`** actualizan todos los índices de la tabla.
- **`UPDATE`**, explica Winand, solo necesita tocar los índices que contienen columnas modificadas. PostgreSQL tiene su propio matiz: si la actualización no modifica columnas indexadas y la fila nueva cabe en la misma página, se hace como *HOT* (*heap-only tuple*), sin entradas nuevas en los índices. Si no se cumple, la nueva versión de la fila necesita entradas en los índices. Cada columna que indexas reduce los casos HOT.
- **Espacio.** El índice copia las columnas indexadas. Un índice cubriente con `INCLUDE` copia además otras columnas para permitir un `Index Only Scan`, y la documentación advierte que esas copias agrandan el índice.
- **Crearlo.** `CREATE INDEX` bloquea las escrituras sobre la tabla hasta terminar. `CREATE INDEX CONCURRENTLY` no las bloquea, pero tarda más, no puede correr dentro de un bloque de [transacción](transacciones-y-acid.md) y, si falla, deja un índice inválido que no sirve para consultas y sigue costando en cada escritura.

## Cuándo no usarlo

- **Un índice por columna "por si acaso".** Cada uno cobra en todas las escrituras. La documentación recomienda eliminar los índices que se usan poco o nada. Tampoco agregues uno que repite el prefijo de otro: si existe `(cliente_id, fecha_creacion)`, un índice solo sobre `cliente_id` es redundante, porque las búsquedas por cliente ya usan el compuesto. Winand recomienda evitar índices redundantes.
- **Índices compuestos largos.** La documentación de PostgreSQL dice que conviene usarlos con moderación y que más de tres columnas rara vez ayudan, salvo en tablas con un uso muy específico.
- **Consultas que devuelven buena parte de la tabla.** Ahí leer la tabla entera puede ser lo más eficiente, como señala Winand, y el planificador no usará el índice aunque exista.
- **Cargas masivas.** Para importar muchos datos en una tabla que nadie consulta en ese momento, Winand sugiere quitar los índices durante la carga y crearlos después.

## Qué se gana y qué se pierde

| Opción | Se gana | Se pierde |
| --- | --- | --- |
| Solo la clave primaria | Escrituras rápidas y poco espacio | Cada búsqueda por otra columna lee la tabla entera |
| Índice compuesto pensado para la consulta frecuente | Lee pocas páginas y entrega el orden sin `Sort` | Espacio y trabajo extra en cada escritura |
| Índice cubriente con `INCLUDE` | `Index Only Scan`, sin visitar la tabla | Índice más grande; solo rinde si la tabla cambia poco |
| Un índice por columna | Parece cubrir cualquier consulta | Multiplica el costo de las escrituras y casi nunca sirve tan bien como un compuesto |

## Confusiones frecuentes

- **"Si el plan usa un índice, la consulta está optimizada."** En el ejemplo de abajo, un `Index Scan` con las columnas en el orden equivocado lee 993 bloques; con el orden correcto, 25. Winand insiste en que la lentitud de un índice suele venir de recorrer muchas hojas y de ir a la tabla, no del árbol.
- **"Importa el orden de las condiciones en el `WHERE`."** Importa el orden de las columnas en el índice. Al escribir `fecha_creacion >= ? AND cliente_id = ?` en lugar del orden inverso, PostgreSQL 18 eligió el mismo plan.
- **"Para un `ORDER BY ... DESC` hace falta un índice `DESC`."** Un B-tree se puede recorrer hacia atrás, y el plan lo muestra como `Index Scan Backward`. `ASC` y `DESC` en la definición importan cuando el `ORDER BY` mezcla direcciones, como `cliente_id ASC, fecha_creacion DESC`.
- **"`@Index` en la entidad crea el índice en producción."** La especificación de Jakarta Persistence dice que los índices de `@Table` solo se usan si la generación del esquema está activa. Si el esquema lo manejan migraciones SQL, el índice va en una migración; la anotación solo documenta la intención.

## Ejemplo

Tabla `pedidos` con un millón de filas, diez mil clientes y fechas aleatorias en dos años, en PostgreSQL 18.7 (imagen `postgres:18`). La consulta frecuente pide los pedidos de un cliente desde una fecha:

```sql
SELECT id, fecha_creacion, total FROM pedidos
WHERE cliente_id = 4242 AND fecha_creacion >= '2025-07-01'
ORDER BY fecha_creacion DESC;
```

Resultados de `EXPLAIN ANALYZE` en una ejecución; la consulta devuelve 22 filas:

| Índice además de la clave primaria | Plan | Bloques leídos | Tiempo |
| --- | --- | --- | --- |
| Ninguno | `Parallel Seq Scan` + `Sort` | 8 758 | 37,4 ms |
| `(fecha_creacion, cliente_id)` | `Index Scan Backward` | 993 | 10,5 ms |
| `(cliente_id, fecha_creacion)` | `Bitmap Heap Scan` + `Sort` | 25 | 0,12 ms |
| `(cliente_id, fecha_creacion)` y `LIMIT 20` | `Index Scan Backward`, sin `Sort` | 26 | 0,47 ms |

Sin índice, cada uno de los tres procesos paralelos descarta unas 333 000 filas (`Rows Removed by Filter: 333326` con `loops=3`). Con el orden equivocado, la fecha limita el recorrido y el cliente se comprueba entrada por entrada en todo el rango desde julio. Con el orden correcto, el índice va directo a las entradas de ese cliente. Con `LIMIT 20`, el planificador recorre el índice hacia atrás y se detiene en la fila 20, sin ordenar nada.

Con el mismo índice, pedir solo `fecha_creacion` del cliente dio un `Index Only Scan` con `Heap Fetches: 0` (medido justo después de un `VACUUM`). Buscar solo por fecha, sin cliente, volvió al `Parallel Seq Scan`: diez mil clientes son demasiados valores para un *skip scan*. En cambio, con un índice `(estado, fecha_creacion)` y cuatro estados, la misma búsqueda usó el índice con `Index Searches: 5`: descendió cinco veces por el índice en lugar de una.

El costo, cargando 500 000 pedidos con valores aleatorios en tablas vacías (tres ejecuciones; la tabla ocupa 34 MB):

| Índices además de la clave primaria | Tiempo de carga | Tamaño de los índices |
| --- | --- | --- |
| 0 | 1,6 a 2,0 s | 11 MB |
| 1: `(cliente_id, fecha_creacion)` | 3,3 s | 30 MB |
| 3: el anterior, `(fecha_creacion)` y `(estado, fecha_creacion)` | 6,9 a 7,7 s | 64 a 66 MB |

El índice se crea en una migración SQL. `CONCURRENTLY` evita bloquear las escrituras de una tabla en uso; revisa cómo tu herramienta de migraciones ejecuta un script fuera de una transacción:

```sql
CREATE INDEX CONCURRENTLY idx_pedidos_cliente_fecha
    ON pedidos (cliente_id, fecha_creacion);
```

En Java 21 con JPA (Spring Boot 3), la entidad declara el mismo índice. `columnList` usa nombres de columna, no de atributo. El fragmento es ilustrativo y no está compilado: omite los `import` y el resto de la entidad.

```java
@Entity
@Table(name = "pedidos", indexes = @Index(
        name = "idx_pedidos_cliente_fecha",
        columnList = "cliente_id, fecha_creacion"))
class PedidoEntity {
    @Id
    private Long id;
    @Column(name = "cliente_id", nullable = false)
    private Long clienteId;
    @Column(name = "fecha_creacion", nullable = false)
    private OffsetDateTime fechaCreacion;
}
```

Este índice también sirve a la carga de pedidos por cliente que aparece en [ORM y el problema N+1](orm-y-problema-n-mas-1.md), y la [paginación por cursor](../apis/paginacion.md) de los pedidos de un cliente necesita uno de esta forma, con el `id` al final como desempate. En C# con .NET 8 y EF Core, el equivalente es `modelBuilder.Entity<Pedido>().HasIndex(p => new { p.ClienteId, p.FechaCreacion })`.

## Referencias

- Winand, M. (2012). *SQL Performance Explained*. ISBN 978-3-9503078-2-5. Cap. 1, *Anatomy of an Index*. Versión en línea del autor: <https://use-the-index-luke.com/sql/anatomy/the-leaf-nodes> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20260801131308/https://use-the-index-luke.com/sql/anatomy/the-leaf-nodes)), <https://use-the-index-luke.com/sql/anatomy/the-tree> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261204000420/https://use-the-index-luke.com/sql/anatomy/the-tree)) y <https://use-the-index-luke.com/sql/anatomy/slow-indexes> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261202101829/https://use-the-index-luke.com/sql/anatomy/slow-indexes)). Hojas en lista doblemente enlazada, árbol balanceado de cuatro o cinco niveles y los tres pasos de una búsqueda.
- Winand, M. (2012). *SQL Performance Explained*. Cap. 2, *The Where Clause*, sección *Concatenated Indexes*. Versión en línea del autor: <https://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261209213201/https://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys)). Orden de las columnas, analogía de la guía telefónica y cuándo leer la tabla entera es lo más eficiente.
- Winand, M. (2012). *SQL Performance Explained*. Cap. 8, *Modifying Data*. Versión en línea del autor: <https://use-the-index-luke.com/sql/dml/insert> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261206082523/https://use-the-index-luke.com/sql/dml/insert)) y <https://use-the-index-luke.com/sql/dml/update> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261207093544/https://use-the-index-luke.com/sql/dml/update)). Número de índices como factor dominante del `INSERT`, índices redundantes, cargas masivas y `UPDATE` que solo toca los índices de las columnas modificadas.
- PostgreSQL Global Development Group (s. f.). *Introduction* (sección 11.1). <https://www.postgresql.org/docs/current/indexes-intro.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261207071637/https://www.postgresql.org/docs/current/indexes-intro.html)). Costo de mantener los índices, eliminar los que no se usan y bloqueo de escrituras al crear un índice.
- PostgreSQL Global Development Group (s. f.). *Index Types* (sección 11.2.1, *B-Tree*). <https://www.postgresql.org/docs/current/indexes-types.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261206131502/https://www.postgresql.org/docs/current/indexes-types.html)). Operadores que usan un B-tree y B-tree como tipo por defecto.
- PostgreSQL Global Development Group (s. f.). *Multicolumn Indexes* (sección 11.3). <https://www.postgresql.org/docs/current/indexes-multicolumn.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261208120118/https://www.postgresql.org/docs/current/indexes-multicolumn.html)). Regla de las columnas iniciales, *skip scan* y recomendación de no pasar de tres columnas.
- PostgreSQL Global Development Group (s. f.). *Indexes and ORDER BY* (sección 11.4) y *Combining Multiple Indexes* (sección 11.5). <https://www.postgresql.org/docs/current/indexes-ordering.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261102092931/https://www.postgresql.org/docs/current/indexes-ordering.html)) y <https://www.postgresql.org/docs/current/indexes-bitmap-scans.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261202075109/https://www.postgresql.org/docs/current/indexes-bitmap-scans.html)). Recorrido hacia atrás, `ORDER BY` con `LIMIT`, direcciones mezcladas y pérdida del orden del índice en el `Bitmap Heap Scan`.
- PostgreSQL Global Development Group (s. f.). *Index-Only Scans and Covering Indexes* (sección 11.9). <https://www.postgresql.org/docs/current/indexes-index-only-scans.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261119044109/https://www.postgresql.org/docs/current/indexes-index-only-scans.html)). Requisitos del `Index Only Scan`, mapa de visibilidad e `INCLUDE`.
- PostgreSQL Global Development Group (s. f.). *Using EXPLAIN* (secciones 14.1.1 y 14.1.2). <https://www.postgresql.org/docs/current/using-explain.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261204094124/https://www.postgresql.org/docs/current/using-explain.html)). Costos, `rows`, `width`, `ANALYZE` con `loops`, `BEGIN`/`ROLLBACK`, `BUFFERS`, `Rows Removed by Filter` e `Index Searches`.
- PostgreSQL Global Development Group (s. f.). *CREATE INDEX*. <https://www.postgresql.org/docs/current/sql-createindex.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261207212109/https://www.postgresql.org/docs/current/sql-createindex.html)). `CONCURRENTLY`: no bloquea escrituras, no corre en un bloque de transacción y deja un índice inválido si falla.
- PostgreSQL Global Development Group (s. f.). *Heap-Only Tuples (HOT)* (sección 66.7). <https://www.postgresql.org/docs/current/storage-hot.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261204083931/https://www.postgresql.org/docs/current/storage-hot.html)). Condiciones para una actualización HOT.
- PostgreSQL Global Development Group (2025). *Release 18* (secciones E.7.3.1.2 y E.7.3.2.3). <https://www.postgresql.org/docs/current/release-18.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261119015324/https://www.postgresql.org/docs/current/release-18.html)). *Skip scan* en B-tree, `BUFFERS` incluido en `EXPLAIN ANALYZE` y número de búsquedas por nodo de índice.
- Eclipse Foundation (2022). *Jakarta Persistence 3.1 API*, anotaciones `Index` y `Table`. <https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/Index.html> y <https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/Table.html> (consultados el 2026-12-17). Sintaxis de `columnList` con nombres de columna y `indexes` usado solo si la generación del esquema está activa.
- Microsoft (s. f.). *Indexes (EF Core)*. <https://learn.microsoft.com/en-us/ef/core/modeling/indexes> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261114184619/https://learn.microsoft.com/en-us/ef/core/modeling/indexes)). Índice compuesto con `HasIndex`.

Última revisión: 2026-12-17
