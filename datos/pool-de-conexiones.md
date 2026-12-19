# Pool de conexiones

<!-- cspell:words HikariCP Hikari HikariConfig HikariDataSource HikariPool getHikariPoolMXBean MXBean postmaster SCRAM scram TLSv slf4j nop jcl postgresql DriverManager PoolDeConexiones CONSULTAS USUARIO CLAVE crearPool tamano esperaMaximaMs consultar imprimir newVirtualThreadPerTaskExecutor printf getActiveConnections getIdleConnections getThreadsAwaitingConnection pg_sleep minimumIdle maximumPoolSize connectionTimeout idleTimeout maxLifetime keepaliveTime javac Wooldridge Jdbc jdbc datasource hikari zaxxer postgres milisegundos springframework subsecciones subsección configurarlo -->

> **Tipo de página:** explicación. Te ayuda a entender por qué una aplicación reutiliza conexiones a la base de datos, cómo se dimensiona el *pool* y qué pasa cuando se agota; no es una guía de configuración de un *pool* concreto.

## El problema

Cada petición al servicio de pedidos hace dos o tres consultas. La forma directa de escribirlo es abrir una conexión con `DriverManager.getConnection`, consultar y cerrarla. Funciona en las pruebas y se vuelve lento con tráfico real, porque abrir una conexión es mucho más caro que la consulta: hay que establecer TCP, negociar TLS, autenticar al usuario y, en PostgreSQL, arrancar un proceso nuevo en el servidor. La documentación de PostgreSQL describe ese modelo de "un proceso por usuario", en el que un proceso supervisor arranca un proceso nuevo cada vez que alguien pide una conexión.

El otro extremo también falla. Si cada hilo de la aplicación tiene su propia conexión permanente, diez instancias con 200 hilos cada una piden 2000 conexiones, y PostgreSQL acepta por defecto 100 (`max_connections`). Además, PostgreSQL reserva memoria compartida en proporción a ese límite, así que subirlo tiene costo aunque las conexiones estén ociosas.

## La idea central

Un ***pool* de conexiones** abre un número fijo de conexiones al arrancar y las presta. El código pide una conexión, la usa y la "cierra"; ese `close()` no corta nada, devuelve la conexión al *pool* para el siguiente que la necesite. Si todas están prestadas, quien pide espera en una cola hasta que alguna vuelva o hasta que se acabe un tiempo máximo.

La pregunta que importa es cuántas conexiones. La página *About Pool Sizing* del proyecto HikariCP sostiene que la pregunta no es qué tan grande sino qué tan pequeño: una base de datos tiene unos pocos núcleos y discos, y más conexiones que eso solo agregan cambios de contexto y competencia por bloqueos. Cita un video de Oracle en el que bajar el *pool* de 2048 a 96 conexiones redujo el tiempo de respuesta de unos 100 ms a unos 2 ms, y propone como punto de partida para medir la fórmula que atribuye al proyecto PostgreSQL:

```text
conexiones = (núcleos × 2) + discos efectivos
```

El objetivo que plantea es un *pool* pequeño con hilos esperando turno, en vez de un *pool* grande con la base saturada.

## Cómo se estructura

En el ecosistema Java el *pool* más usado es HikariCP, y Spring Boot lo trae con `spring-boot-starter-jdbc` (y por lo tanto con `spring-boot-starter-data-jpa`). Sus parámetros principales, con los valores por defecto de su documentación:

| Parámetro | Por defecto | Qué controla |
| --- | --- | --- |
| `maximumPoolSize` | 10 | Cuántas conexiones como máximo, prestadas o libres |
| `minimumIdle` | Igual a `maximumPoolSize` | Cuántas conexiones libres mantener; HikariCP recomienda no tocarlo y dejar el *pool* de tamaño fijo |
| `connectionTimeout` | 30 000 ms | Cuánto espera quien pide una conexión antes de recibir un error |
| `idleTimeout` | 600 000 ms | Cuándo cerrar conexiones ociosas; solo aplica si `minimumIdle` es menor que el máximo |
| `maxLifetime` | 1 800 000 ms | Cuánto vive una conexión; debe ser unos segundos menor que cualquier límite que imponga la base o la red |
| `keepaliveTime` | 120 000 ms | Cada cuánto se comprueba que una conexión libre sigue viva |

En Spring Boot se configuran con el prefijo `spring.datasource.hikari`, por ejemplo `spring.datasource.hikari.maximum-pool-size=10`.

Tres reglas de dimensionamiento:

1. **Suma todas las instancias.** El límite que importa es el de la base: 6 instancias con `maximumPoolSize=10` piden 60 conexiones de las 100 que da PostgreSQL por defecto, y quedan 40 para migraciones, tareas programadas y la consola de quien investiga un incidente.
2. **Evita el bloqueo del *pool*.** Si un hilo necesita dos conexiones a la vez (por ejemplo, una transacción que llama a otro método que abre la suya), un *pool* chico puede quedar con todos los hilos esperando la segunda conexión. La página de HikariCP da el mínimo para evitarlo: `tamaño = hilos × (conexiones por hilo − 1) + 1`.
3. **Mide antes de subir el número.** Si las peticiones esperan conexión, la causa suele ser una consulta lenta o una transacción que retiene la conexión mientras llama a otro servicio, no un *pool* chico.

## Cuándo no usarlo

- **En un proceso de una sola consulta**, como un *script* de migración o una función que corre una vez y termina. El *pool* solo agrega arranque y configuración.
- **Detrás de un *pool* externo que ya reparte las conexiones**, como PgBouncer en modo transacción. Ahí el *pool* de la aplicación debe ser pequeño, y conviene revisar en la documentación de ese intermediario qué funciones de la sesión no conserva.
- **Para limitar la concurrencia de la aplicación en general.** El *pool* limita las consultas simultáneas a la base; si lo que necesitas es limitar llamadas a otro servicio, eso lo hace un semáforo o un *bulkhead*, como en [*timeouts*, reintentos y *circuit breaker*](../sistemas-distribuidos/timeouts-reintentos-y-circuit-breaker.md).

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Cada consulta se ahorra abrir una conexión | Conexiones abiertas aunque no haya tráfico |
| Un techo claro de conexiones contra la base | Una cola más donde las peticiones pueden esperar |
| Con tráfico alto, la base trabaja con pocas conexiones en vez de saturarse | Parámetros que hay que ajustar según la base y la red, y revisar al escalar |

## Confusiones frecuentes

- **"Más conexiones, más rendimiento."** Pasado cierto punto es al revés, según la página de HikariCP: la base reparte los mismos núcleos entre más conexiones y cada una avanza más lento.
- **"Con hilos virtuales necesito un *pool* más grande."** Los hilos virtuales permiten tener miles de tareas esperando, pero la base sigue teniendo los mismos núcleos. [Hilos virtuales](../concurrencia/hilos-virtuales.md) explica que el *pool* de conexiones es justo el límite que ordena esa espera.
- **"`close()` cierra la conexión."** Con un *pool*, `close()` la devuelve. Olvidar llamarlo, o llamarlo fuera de un `try`-with-resources, deja la conexión prestada para siempre, y tras unas cuantas fugas el *pool* se queda sin conexiones.
- **"Si espera 30 segundos, al menos no falla."** Con el `connectionTimeout` por defecto, una petición puede quedarse medio minuto esperando conexión mientras el cliente ya abandonó. Bajarlo hace que el error llegue pronto, lo que permite responder un `503` en vez de acumular hilos colgados.

## Ejemplo

Java 21 con HikariCP 6.3.3 y el *driver* de PostgreSQL 42.7.11 (las versiones que fija Spring Boot 3.5.16), contra PostgreSQL 16.15 en la misma máquina, con TLS 1.3 y autenticación SCRAM. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces.

```java
import com.zaxxer.hikari.HikariConfig;
import com.zaxxer.hikari.HikariDataSource;
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.concurrent.Executors;

public class PoolDeConexiones {

    static final String URL = "jdbc:postgresql://127.0.0.1:5432/postgres";
    static final String USUARIO = "postgres";
    static final String CLAVE = "postgres";
    static final int CONSULTAS = 200;

    public static void main(String[] args) throws Exception {
        // 1. Sin pool: cada consulta abre y cierra su propia conexión.
        long inicio = System.nanoTime();
        for (int i = 0; i < CONSULTAS; i++) {
            try (Connection c = DriverManager.getConnection(URL, USUARIO, CLAVE)) {
                consultar(c);
            }
        }
        imprimir("Sin pool", inicio);

        // 2. Con pool: las conexiones se abren una vez y se reutilizan.
        try (HikariDataSource pool = crearPool(5, 30_000)) {
            inicio = System.nanoTime();
            for (int i = 0; i < CONSULTAS; i++) {
                try (Connection c = pool.getConnection()) { // close() la devuelve al pool
                    consultar(c);
                }
            }
            imprimir("Con pool de 5", inicio);
        }

        // 3. Pool agotado: 2 conexiones, 3 tareas que las retienen 2 segundos.
        try (HikariDataSource pool = crearPool(2, 1_000);
             var ejecutor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int tarea = 1; tarea <= 3; tarea++) {
                int n = tarea;
                ejecutor.submit(() -> {
                    long espera = System.nanoTime();
                    try (Connection c = pool.getConnection()) {
                        System.out.printf("Tarea %d obtuvo conexión en %d ms%n", n, ms(espera));
                        c.createStatement().execute("SELECT pg_sleep(2)");
                    } catch (SQLException e) {
                        System.out.printf("Tarea %d falló a los %d ms: %s%n", n, ms(espera), e.getMessage());
                    }
                    return null;
                });
                Thread.sleep(50); // para que el orden de llegada sea estable
            }
            Thread.sleep(300);
            var estado = pool.getHikariPoolMXBean();
            System.out.printf("Estado del pool: %d activas, %d libres, %d esperando%n",
                    estado.getActiveConnections(), estado.getIdleConnections(),
                    estado.getThreadsAwaitingConnection());
        }
    }

    static HikariDataSource crearPool(int tamano, long esperaMaximaMs) {
        HikariConfig config = new HikariConfig();
        config.setJdbcUrl(URL);
        config.setUsername(USUARIO);
        config.setPassword(CLAVE);
        config.setMaximumPoolSize(tamano); // sin minimumIdle: pool de tamaño fijo
        config.setConnectionTimeout(esperaMaximaMs);
        return new HikariDataSource(config);
    }

    static void consultar(Connection c) throws SQLException {
        try (var rs = c.createStatement().executeQuery("SELECT 1")) {
            rs.next();
        }
    }

    static void imprimir(String nombre, long inicio) {
        long total = ms(inicio);
        System.out.printf("%-14s %d consultas en %5d ms (%.2f ms cada una)%n",
                nombre + ":", CONSULTAS, total, (double) total / CONSULTAS);
    }

    static long ms(long desde) {
        return (System.nanoTime() - desde) / 1_000_000;
    }
}
```

Salida de la primera ejecución:

```text
Sin pool:      200 consultas en  2140 ms (10.70 ms cada una)
Con pool de 5: 200 consultas en    35 ms (0.18 ms cada una)
Tarea 1 obtuvo conexión en 0 ms
Tarea 2 obtuvo conexión en 11 ms
Estado del pool: 2 activas, 0 libres, 1 esperando
Tarea 3 falló a los 1008 ms: HikariPool-2 - Connection is not available, request timed out after 1000ms (total=2, active=2, idle=0, waiting=0)
```

En las tres ejecuciones, cada consulta sin *pool* tardó entre 9,84 y 10,70 ms y con *pool* entre 0,17 y 0,18 ms: casi todo el costo era abrir la conexión, y eso con la base en la misma máquina, sin latencia de red. La tercera parte muestra el agotamiento: la tarea 3 esperó en la cola (`1 esperando`) y recibió el error justo al cumplirse el `connectionTimeout` de un segundo. La tarea 2 tardó unos milisegundos porque HikariCP abre la primera conexión al construir el *pool* y completa las demás en segundo plano.

## Referencias

- PostgreSQL Global Development Group (s. f.). *19.3. Connections and Authentication*. PostgreSQL Documentation. <https://www.postgresql.org/docs/current/runtime-config-connection.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261214172645/https://www.postgresql.org/docs/current/runtime-config-connection.html)). Sección 19.3.1: `max_connections`, su valor por defecto y la memoria compartida que reserva.
- PostgreSQL Global Development Group (s. f.). *51.2. How Connections Are Established*. PostgreSQL Documentation. <https://www.postgresql.org/docs/current/connect-estab.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261214063755/https://www.postgresql.org/docs/current/connect-estab.html)). Modelo de un proceso por usuario y el proceso supervisor.
- Wooldridge, B. (s. f.). *About Pool Sizing*. HikariCP Wiki. <https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261119144637/https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing)). Secciones "Limited Resources", "The Formula", "Axiom: You want a small pool, saturated with threads waiting for connections" y "Pool-locking".
- Wooldridge, B. (s. f.). *HikariCP* (README). <https://github.com/brettwooldridge/HikariCP> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261118101430/https://github.com/brettwooldridge/HikariCP)). Sección "Configuration (knobs, baby!)", subsección "Frequently used": valores por defecto y recomendaciones de cada parámetro.

Última revisión: 2026-12-19
