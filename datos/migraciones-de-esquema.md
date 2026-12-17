# Migraciones de esquema

<!-- cspell:words Flyway Redgate Sadalage Ambler Danilo Sato ParallelChange checksum checksums flyway direccion envio Envio sincronizar trg plpgsql COALESCE VARCHAR classpath evodb Pramod flywaydb nullable refactorizaciones -->

> **Tipo de página:** explicación. Te ayuda a entender cómo versionar los cambios de esquema y cómo cambiar una tabla sin detener la aplicación mientras conviven dos versiones; no es una guía de configuración de Flyway.

## El problema

El código de la aplicación vive en Git, pasa por revisión y se despliega igual en todos los entornos. El esquema de la base de datos, en muchos equipos, no: alguien ejecuta un `ALTER TABLE` a mano en producción, otra persona olvida hacerlo en el entorno de pruebas y nadie sabe con certeza en qué estado está cada base.

Hay un segundo problema, más sutil. Supón que decides renombrar `pedidos.direccion` a `direccion_envio`. En un despliegue gradual, durante unos minutos conviven instancias con el código viejo y con el nuevo contra la misma base. Si renombras la columna, las instancias viejas fallan en cada consulta. Si no la renombras, fallan las nuevas.

## La idea central

**Migraciones versionadas.** Cada cambio de esquema es un archivo SQL con número de versión, guardado en el repositorio junto al código. Una herramienta, como Flyway, aplica en orden los que faltan y anota cuáles ya aplicó. Pramod Sadalage y Martin Fowler, en *Evolutionary Database Design*, describen este enfoque: todo cambio en la base, incluidos los datos de referencia y las correcciones de datos, se representa como un *script* de migración con un número de secuencia.

**Expandir y contraer.** Un cambio que rompe la compatibilidad se divide en pasos que sí la mantienen. Danilo Sato lo describe en 2014 como *parallel change* (cambio en paralelo), también llamado *expand and contract*, con tres fases:

1. **Expandir:** agregas lo nuevo junto a lo viejo, de modo que el esquema sirva a las dos versiones.
2. **Migrar:** pasas a los clientes, poco a poco, de lo viejo a lo nuevo.
3. **Contraer:** cuando nadie usa lo viejo, lo eliminas.

Sato afirma que la mayoría de las refactorizaciones de bases de datos siguen este patrón, y llama a la fase de migración "el período de transición" entre el esquema original y el nuevo. Scott Ambler y Pramod Sadalage, en *Refactoring Databases* (2006), llaman a ese lapso *transition period* o *deprecation period*: el tiempo en que la base mantiene en paralelo el esquema original y el nuevo, antes de retirar el original.

## Cómo se estructura

**Archivos.** Flyway reconoce un nombre formado por prefijo, versión, separador, descripción y sufijo. Con los valores por defecto queda `V2__agregar_direccion_envio.sql`: prefijo `V`, dos guiones bajos como separador y `.sql` al final. En Spring Boot basta con agregar la dependencia `org.flywaydb:flyway-database-postgresql` y poner los archivos en `src/main/resources/db/migration`, que corresponde a la ubicación por defecto `classpath:db/migration`. Spring Boot llama a `Flyway.migrate()` al arrancar y hace que el `EntityManagerFactory` de JPA espere a que termine.

**Tabla de historial.** Flyway crea en el esquema una tabla, por defecto `flyway_schema_history`, donde registra qué migraciones aplicó, cuándo, quién, si tuvieron éxito y el *checksum* (suma de verificación) de cada archivo. Las migraciones versionadas se aplican una sola vez y en orden. Por defecto, cada una corre en su propia transacción.

**No se edita una migración ya aplicada.** La documentación de Flyway dice que el *checksum* sirve para detectar cambios accidentales y recomienda, en los entornos permanentes, agregar una migración nueva en lugar de editar una aplicada. Antes de migrar, Flyway valida por defecto (`validateOnMigrate` vale `true`): si el *checksum* de un archivo local no coincide con el registrado, se detiene. La razón de fondo es nuestra lectura: las bases que ya aplicaron la versión vieja no van a ejecutar la nueva, así que editarla deja entornos que dicen estar en la misma versión con esquemas distintos.

**Migraciones repetibles.** Llevan el prefijo `R` y no tienen versión, por ejemplo `R__vista_pedidos_por_enviar.sql`. Flyway las vuelve a aplicar cada vez que cambia su *checksum*, siempre después de las versionadas pendientes y en orden alfabético de descripción. Sirven para vistas, funciones y procedimientos. La documentación aclara que es responsabilidad tuya que puedan ejecutarse muchas veces, normalmente con `CREATE OR REPLACE`.

**Expandir y contraer con dos versiones vivas.** Para el renombre, el período de transición queda así:

| Despliegue | Migración | Qué hace la aplicación |
| --- | --- | --- |
| 1. Expandir | Agrega `direccion_envio`, copia los datos y crea un disparador que sincroniza las dos columnas | Sigue usando `direccion`; nada cambia para ella |
| 2. Migrar | Ninguna | Lee y escribe `direccion_envio`; las instancias del despliegue 1 siguen funcionando gracias al disparador |
| 3. Contraer | Borra el disparador y la columna `direccion` y marca `direccion_envio` como `NOT NULL` | Igual que en el despliegue 2 |

Ambler y Sadalage usan un disparador (*trigger*) de este tipo como código de andamiaje (*scaffolding*) y le asignan la misma fecha de retiro que a la columna vieja. Al vencer el período de transición, se eliminan el esquema original y el andamiaje, y se vuelve a probar la base.

## Cuándo no usarlo

- **Expandir y contraer cuando no conviven versiones.** Si la aplicación se detiene para desplegar y nadie más lee esa tabla, un `ALTER TABLE ... RENAME COLUMN` en una sola migración alcanza.
- **Flyway con `ddl-auto` de Hibernate.** Si Hibernate también crea o altera tablas al arrancar, hay dos dueños del esquema. Deja a Flyway como único responsable.
- **Un relleno grande dentro de la misma migración que el `ALTER TABLE`.** En PostgreSQL, la mayoría de las formas de `ALTER TABLE` toman un bloqueo `ACCESS EXCLUSIVE`, y Flyway corre cada migración en una transacción. Ese bloqueo dura hasta que termina el `UPDATE`. En una tabla grande conviene rellenar por lotes, en un paso aparte.

## Qué se gana y qué se pierde

| Práctica | Se gana | Se pierde |
| --- | --- | --- |
| Migraciones versionadas | Esquema reproducible en cada entorno, revisado como el código | La disciplina de no editar lo aplicado; los errores se corrigen con otra migración |
| Migraciones repetibles | Vistas y funciones con un solo archivo fuente | Deben poder ejecutarse muchas veces sin efectos secundarios |
| Expandir y contraer | Despliegues sin tiempo fuera de servicio y vuelta atrás al despliegue anterior | Tres despliegues en lugar de uno, código de andamiaje y la obligación de contraer |

Sato advierte que, si nunca se ejecuta la fase de contraer, puedes terminar en un estado peor que el inicial. En el ejemplo de abajo, eso sería quedarte para siempre con dos columnas y un disparador.

## Confusiones frecuentes

- **"Si me equivoqué en `V2`, lo corrijo en el mismo archivo."** En tu base local puedes rehacerla. En cualquier base que ya la aplicó, Flyway rechaza el *checksum* distinto. El comando `repair` actualiza el historial, pero no cambia el esquema: sirve para registrar un cambio intencional, no para aplicarlo.
- **"Una migración repetible es una versionada que puedo editar."** Se vuelve a ejecutar completa, sobre una base que ya tiene la versión anterior del objeto. En PostgreSQL, `CREATE OR REPLACE VIEW` exige las mismas columnas en el mismo orden y solo permite agregar columnas al final.
- **"Expandir y contraer es lo mismo que un *feature flag*."** Son complementarios. Un [interruptor de funcionalidad](../operaciones/ci-cd-y-feature-flags.md) controla qué código corre; no deshace un cambio de esquema que ya borró una columna.
- **"El período de transición dura un despliegue."** Depende de quién más lee la tabla. Ambler y Sadalage hablan de períodos típicos de varios trimestres, si no años, cuando varias aplicaciones comparten la base; con una sola aplicación pueden bastar días.
- **"La transacción de la migración protege a la aplicación."** En PostgreSQL protege el cambio de esquema: en nuestra prueba, una migración que fallaba en su tercera sentencia no dejó la tabla que había creado ni un registro en el historial. Otros motores pueden comportarse distinto: compruébalo en el tuyo. La transacción no coordina a las instancias viejas y nuevas que leen la tabla al mismo tiempo; eso lo resuelve el período de transición. Para lo que sí garantiza una transacción, mira [transacciones y aislamiento](transacciones-y-acid.md).

## Ejemplo

Renombre de `pedidos.direccion` a `direccion_envio` con Spring Boot 3 y PostgreSQL. Comprobado: los tres archivos SQL y la migración repetible se aplicaron con la API de Flyway 11.7.2 (la versión que gestiona Spring Boot 3.5) sobre PostgreSQL 18.7 en Docker, simulando las escrituras de las dos versiones de la aplicación. `V1__crear_pedidos.sql` crea la tabla con `direccion VARCHAR(200) NOT NULL`.

`V2__expandir_direccion_envio.sql` agrega la columna, copia los datos y sincroniza las dos columnas mientras haya instancias de cualquier versión:

```sql
ALTER TABLE pedidos ADD COLUMN direccion_envio VARCHAR(200);

UPDATE pedidos SET direccion_envio = direccion WHERE direccion_envio IS NULL;

CREATE FUNCTION sincronizar_direccion() RETURNS trigger AS $$
BEGIN
    IF TG_OP = 'INSERT' THEN
        NEW.direccion_envio := COALESCE(NEW.direccion_envio, NEW.direccion);
        NEW.direccion := COALESCE(NEW.direccion, NEW.direccion_envio);
    ELSIF NEW.direccion IS DISTINCT FROM OLD.direccion THEN
        NEW.direccion_envio := NEW.direccion;
    ELSIF NEW.direccion_envio IS DISTINCT FROM OLD.direccion_envio THEN
        NEW.direccion := NEW.direccion_envio;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_sincronizar_direccion
    BEFORE INSERT OR UPDATE ON pedidos
    FOR EACH ROW EXECUTE FUNCTION sincronizar_direccion();
```

En el despliegue 2, la entidad cambia el nombre de la columna. El fragmento es ilustrativo: omite los `import` y el resto de la entidad.

```java
@Entity
@Table(name = "pedidos")
class PedidoEntity {
    @Id
    private Long id;

    @Column(name = "direccion_envio", nullable = false)
    private String direccionEnvio;
}
```

`V3__contraer_direccion.sql` va en el despliegue 3, cuando ya no queda ninguna instancia del despliegue 1 y no vas a volver a él:

```sql
DROP TRIGGER trg_sincronizar_direccion ON pedidos;
DROP FUNCTION sincronizar_direccion();

ALTER TABLE pedidos ALTER COLUMN direccion_envio SET NOT NULL;
ALTER TABLE pedidos DROP COLUMN direccion;
```

Resumen de lo que mostró la prueba:

```text
despliegue 2: app 1 inserta con direccion        -> direccion_envio queda igual
despliegue 2: app 2 inserta con direccion_envio  -> direccion queda igual (NOT NULL se cumple)
despliegue 2: actualizar cualquiera de las dos   -> la otra se actualiza
despliegue 3: app 1 inserta                      -> ERROR: column "direccion" does not exist
editar V2 ya aplicada y migrar                   -> Migration checksum mismatch for migration version 2
cambiar R__vista_pedidos_por_enviar.sql          -> se vuelve a aplicar con checksum nuevo
reordenar columnas de la vista en R__            -> ERROR: cannot change name of view column
```

El error del despliegue 3 es la razón por la que la contracción va en un despliegue aparte: si `V3` viajara junto con el código nuevo, las instancias viejas fallarían durante el despliegue gradual. En C# con .NET 8 el patrón es el mismo; cambia la herramienta, por ejemplo las migraciones de EF Core.

## Referencias

- Redgate (s. f.). *Versioned migrations* (Flyway Documentation). <https://documentation.red-gate.com/fd/versioned-migrations-273973333.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261030083942/https://documentation.red-gate.com/fd/versioned-migrations-273973333.html)). Versión, descripción y *checksum*; aplicación única y en orden; no editar migraciones aplicadas.
- Redgate (s. f.). *Repeatable migrations* (Flyway Documentation). <https://documentation.red-gate.com/fd/repeatable-migrations-273973335.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261027124613/https://documentation.red-gate.com/fd/repeatable-migrations-273973335.html)). Nueva aplicación cuando cambia el *checksum*, orden y `CREATE OR REPLACE`.
- Redgate (2022). *Migrations* (Flyway Documentation). <https://documentation.red-gate.com/fd/migrations-184127470.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20241110224803/https://documentation.red-gate.com/fd/migrations-184127470.html)). Convención de nombres `V2__...` y `R__...`.
- Redgate (s. f.). *Migrations*, *Flyway schema history table*, *Flyway Table Setting*, *Validate* y *Flyway Validate On Migrate Setting* (Flyway Documentation). <https://documentation.red-gate.com/fd/migrations-271585107.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261205120714/https://documentation.red-gate.com/fd/migrations-271585107.html)), <https://documentation.red-gate.com/fd/flyway-schema-history-table-273973417.html> ([copia archivada](https://web.archive.org/web/20260816195141/https://documentation.red-gate.com/fd/flyway-schema-history-table-273973417.html)), <https://documentation.red-gate.com/fd/flyway-table-setting-277579042.html> ([copia archivada](https://web.archive.org/web/20260308173632/https://documentation.red-gate.com/fd/flyway-table-setting-277579042.html)), <https://documentation.red-gate.com/fd/validate-277578898.html> ([copia archivada](https://web.archive.org/web/20261027124613/https://documentation.red-gate.com/fd/validate-277578898.html)) y <https://documentation.red-gate.com/fd/flyway-validate-on-migrate-setting-277579048.html> (sin copia archivada), todas consultadas el 2026-12-17. Una transacción por migración, contenido y nombre por defecto de la tabla de historial, validación de *checksums* y `validateOnMigrate`.
- Spring (s. f.). *Database Initialization* (Spring Boot 3.5 Reference, How-to Guides). <https://docs.spring.io/spring-boot/3.5/how-to/data-initialization.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261023171743/https://docs.spring.io/spring-boot/3.5/how-to/data-initialization.html)). Sección *Execute Flyway Database Migrations on Startup*: dependencia por base de datos, `classpath:db/migration`, `spring.flyway.locations` y `Flyway.migrate()`; sección *Depend Upon an Initialized Database*: el `EntityManagerFactory` espera a Flyway.
- Sato, D. (2014). *ParallelChange*. <https://martinfowler.com/bliki/ParallelChange.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261216095318/https://martinfowler.com/bliki/ParallelChange.html)). Fases de expandir, migrar y contraer; refactorizaciones de bases de datos y período de transición; riesgo de no contraer.
- Ambler, S. W. y Sadalage, P. J. (2006). *Refactoring Databases: Evolutionary Database Design*. Addison-Wesley. ISBN 978-0-321-29353-4. Cap. 3, sección 3.3, *Deprecate the original database schema*, consultada en el extracto publicado por los autores: <https://www.red-gate.com/simple-talk/sql/database-administration/refactoring-databases-the-process/> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20191020092512/https://www.red-gate.com/simple-talk/sql/database-administration/refactoring-databases-the-process/)). Período de transición (*deprecation period*), disparador de sincronización como andamiaje, duración típica y retiro.
- Sadalage, P. y Fowler, M. (2003, reescrito en 2016). *Evolutionary Database Design*. <https://martinfowler.com/articles/evodb.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261214001101/https://martinfowler.com/articles/evodb.html)). Secciones *All database changes are migrations* y *Transition phase*.
- PostgreSQL Global Development Group (s. f.). *ALTER TABLE* y *CREATE VIEW*. <https://www.postgresql.org/docs/current/sql-altertable.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261214115738/https://www.postgresql.org/docs/current/sql-altertable.html)) y <https://www.postgresql.org/docs/current/sql-createview.html> (consultado el 2026-12-17; [copia archivada](https://web.archive.org/web/20261216164721/https://www.postgresql.org/docs/current/sql-createview.html)). Bloqueo `ACCESS EXCLUSIVE` y restricción de columnas de `CREATE OR REPLACE VIEW`.

Última revisión: 2026-12-17
