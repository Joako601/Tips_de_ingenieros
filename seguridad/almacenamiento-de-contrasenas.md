# Almacenamiento de contraseñas

<!-- cspell:words OWASP bcrypt Argon2 Argon2id argon2 argon2id scrypt PBKDF2 HMAC Bouncy BouncyCastle bcprov jcl Delegating DelegatingPasswordEncoder PasswordEncoder BCryptPasswordEncoder Argon2PasswordEncoder PasswordEncoderFactories upgradeEncoding defaultsForSpringSecurity MiB KiB idForEncode recalcularlo recalcula recalcular hashes hash codificador Almacen Contrasenas contrasena caballo bateria grapa println nanoTime javac Spring FIPS diap Wgov Gwjpuq Czttkzi Keiu Qnwfvdns Stvd milisegundos precalculadas truncarla springframework paraleliza -->

> **Tipo de página:** explicación. Te ayuda a entender cómo guardar contraseñas para que una filtración de la base de datos no entregue las contraseñas de tus usuarios; no es una guía de configuración de Spring Security.

## El problema

La tabla `usuarios` de la tienda tiene una columna `contrasena`. Algún día alguien va a leer esa tabla sin permiso: un respaldo olvidado en un *bucket* público, una [inyección SQL](validacion-e-inyeccion.md) o un empleado con demasiado acceso. Lo que encuentre depende de cómo se guardó la columna:

- **En texto plano**, tiene todas las contraseñas, y como la gente las repite, también tiene acceso a sus correos y bancos.
- **Cifradas**, tiene un problema por resolver: la clave de cifrado vive en algún servidor de la misma empresa, y quien entró a la base puede llegar a ella.
- **Con un *hash* rápido** como SHA-256, cada intento de adivinar cuesta tan poco que una tarjeta gráfica prueba miles de millones por segundo, y dos usuarios con la misma contraseña quedan con el mismo valor.

## La idea central

Una contraseña se guarda con una **función de *hash* lenta y con sal**, diseñada para eso. La guía de OWASP lo resume así: las contraseñas se procesan con un *hash* (una función de un solo sentido), no se cifran, porque el servidor nunca necesita recuperar la contraseña original, solo comprobar que la que llega da el mismo resultado.

Tres propiedades hacen la diferencia frente a un *hash* común:

- **Sal (*salt*).** Un valor aleatorio, único por contraseña, que entra al cálculo. Dos usuarios con la misma contraseña obtienen *hashes* distintos, y las tablas precalculadas dejan de servir. OWASP aclara que las implementaciones actuales generan y guardan la sal por su cuenta, dentro del mismo texto del *hash*.
- **Factor de trabajo.** Un parámetro que hace que cada cálculo cueste lo que tú decides. Si verificar tarda 50 milisegundos, el usuario no lo nota, pero un atacante que quiere probar mil millones de contraseñas tarda años.
- **Costo de memoria.** Argon2id y scrypt además exigen mucha memoria por cálculo, lo que encarece los ataques con hardware especializado que paraleliza miles de intentos.

## Cómo se estructura

OWASP ordena los algoritmos así, con estos mínimos:

| Algoritmo | Cuándo | Configuración mínima de OWASP |
| --- | --- | --- |
| Argon2id | Primera opción | 19 MiB de memoria, 2 iteraciones, paralelismo 1 |
| scrypt | Si no tienes Argon2id | N = 2^17, bloque de 8, paralelismo 1 |
| bcrypt | Sistemas existentes | Factor de trabajo 10 o más; entrada de hasta 72 bytes |
| PBKDF2 | Si necesitas cumplir FIPS-140 | 600 000 iteraciones con HMAC-SHA256 |

El texto guardado lleva todo lo necesario para verificar después: algoritmo, versión, parámetros, sal y resultado. Un *hash* de Argon2id se ve así:

```text
$argon2id$v=19$m=19456,t=2,p=1$diap1b1WgovOdNCPuvFR1A$7MFYKvVn/ndwgXxabQbS8qhjn/y1x7jhwnRpLrww/2g
```

Como los parámetros viajan con el *hash*, puedes subir el costo sin romper las contraseñas viejas. OWASP describe la estrategia habitual: esperar a que el usuario vuelva a iniciar sesión, porque en ese momento tienes la contraseña en claro, verificarla con el *hash* viejo y guardar uno nuevo con el costo actual.

En Spring Security eso lo resuelve `DelegatingPasswordEncoder`. Cada *hash* guardado empieza con un prefijo `{id}` que indica qué codificador lo generó (`{bcrypt}`, `{argon2}`); el codificador verifica con el que corresponda y genera los nuevos con el que elijas. La documentación de Spring recomienda ajustar el factor de trabajo para que verificar tarde alrededor de un segundo en tu servidor, y aclara que sus valores por defecto son solo un punto de partida.

## Cuándo no usarlo

- **Para claves de API o *tokens* generados por tu sistema.** Si el valor es aleatorio y largo (por ejemplo 32 bytes de `SecureRandom`), nadie lo va a adivinar con un diccionario; un *hash* rápido como SHA-256 basta para guardarlo y no castiga cada petición con cientos de milisegundos.
- **Si puedes no guardar contraseñas.** Delegar el inicio de sesión a un proveedor de identidad con [OAuth y OpenID Connect](oauth-y-pkce.md) saca la tabla de contraseñas de tu base, y con ella el riesgo.
- **Para secretos que tu sistema necesita usar en claro**, como la contraseña de la base de datos. Esos no se procesan con un *hash*; se guardan en un gestor de secretos, como explica [manejo de secretos](manejo-de-secretos.md).

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Una base filtrada no entrega las contraseñas directamente | Cada inicio de sesión consume CPU y memoria a propósito |
| Contraseñas iguales quedan con *hashes* distintos | El *endpoint* de inicio de sesión se vuelve un blanco para agotar recursos, y necesita límites de intentos |
| Puedes subir el costo con el tiempo sin migraciones masivas | No puedes recuperar ni mostrar la contraseña; solo restablecerla |

## Confusiones frecuentes

- **"Cifrar la contraseña es lo mismo que procesarla con un *hash*."** Lo cifrado se descifra con la clave, y si la clave se filtra junto con la base, se filtran todas las contraseñas. OWASP reserva el cifrado para los casos raros en que el sistema necesita la contraseña original.
- **"SHA-256 con sal es suficiente."** La sal evita las tablas precalculadas, pero no hace lento el cálculo. Sin factor de trabajo, un atacante prueba contraseñas a la velocidad del hardware.
- **"Tengo que generar y guardar la sal en otra columna."** Con bcrypt, Argon2id o scrypt no: la biblioteca la genera y la incluye en el texto del *hash*. Una columna aparte es señal de un esquema hecho a mano.
- **"bcrypt acepta contraseñas de cualquier largo."** La mayoría de las implementaciones procesan como máximo 72 bytes, según OWASP. En el ejemplo de abajo, `BCryptPasswordEncoder` de Spring Security 6.5.11 rechaza una contraseña de 73 bytes con una excepción en vez de truncarla en silencio. Con Argon2id ese límite no existe.
- **"Los valores por defecto de la biblioteca ya cumplen."** `Argon2PasswordEncoder.defaultsForSpringSecurity_v5_8()` usa 16 MiB de memoria, por debajo de los 19 MiB que pide OWASP. Conviene escribir los parámetros de forma explícita, como en el ejemplo.

## Ejemplo

Java 21 con `spring-security-crypto` 6.5.11, `bcprov-jdk18on` 1.87 (Argon2 requiere Bouncy Castle) y `spring-jcl` 6.2.19, sin el resto de Spring. Comprobado: compilado con `javac` de OpenJDK 21.0.13 y ejecutado tres veces en una máquina con 4 núcleos Intel Xeon a 2,1 GHz.

```java
import java.util.Map;
import org.springframework.security.crypto.argon2.Argon2PasswordEncoder;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.DelegatingPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;

public class AlmacenDeContrasenas {

    public static void main(String[] args) {
        // Argon2id con el mínimo de OWASP: 19 MiB (19456 KiB), 2 iteraciones, paralelismo 1.
        // Argumentos: largo de la sal, largo del hash, paralelismo, memoria en KiB, iteraciones.
        PasswordEncoder argon2 = new Argon2PasswordEncoder(16, 32, 1, 19456, 2);

        // Los hashes nuevos se generan con Argon2id; los viejos con prefijo {bcrypt}
        // se siguen pudiendo verificar.
        PasswordEncoder codificador = new DelegatingPasswordEncoder("argon2", Map.of(
                "argon2", argon2,
                "bcrypt", new BCryptPasswordEncoder(12)));

        String contrasena = "caballo-correcto-bateria-grapa";

        String hash1 = codificador.encode(contrasena);
        String hash2 = codificador.encode(contrasena);
        System.out.println("Hash 1: " + hash1);
        System.out.println("Hash 2: " + hash2);
        System.out.println("¿Iguales? " + hash1.equals(hash2));
        System.out.println("Verifica la correcta: " + codificador.matches(contrasena, hash1));
        System.out.println("Verifica una incorrecta: " + codificador.matches("caballo-correcto", hash1));

        // Un usuario registrado hace años, con bcrypt.
        String hashViejo = "{bcrypt}" + new BCryptPasswordEncoder(12).encode(contrasena);
        System.out.println("Hash viejo: " + hashViejo);
        System.out.println("Verifica el viejo: " + codificador.matches(contrasena, hashViejo));
        System.out.println("¿Conviene recalcularlo? " + codificador.upgradeEncoding(hashViejo));
        System.out.println("¿Y el nuevo? " + codificador.upgradeEncoding(hash1));

        // bcrypt solo procesa los primeros 72 bytes de la contraseña.
        String larga = "a".repeat(73);
        try {
            new BCryptPasswordEncoder().encode(larga);
            System.out.println("bcrypt aceptó 73 bytes");
        } catch (IllegalArgumentException e) {
            System.out.println("bcrypt con 73 bytes: " + e.getMessage());
        }

        medir("bcrypt costo 10", new BCryptPasswordEncoder(10), contrasena);
        medir("bcrypt costo 12", new BCryptPasswordEncoder(12), contrasena);
        medir("Argon2id 19 MiB, t=2", argon2, contrasena);
    }

    static void medir(String nombre, PasswordEncoder codificador, String contrasena) {
        String hash = codificador.encode(contrasena);
        codificador.matches(contrasena, hash); // calentamiento
        long inicio = System.nanoTime();
        for (int i = 0; i < 5; i++) {
            codificador.matches(contrasena, hash);
        }
        long promedio = (System.nanoTime() - inicio) / 5 / 1_000_000;
        System.out.println(nombre + ": " + promedio + " ms por verificación");
    }
}
```

Salida de la primera ejecución (la sal cambia en cada una):

```text
Hash 1: {argon2}$argon2id$v=19$m=19456,t=2,p=1$diap1b1WgovOdNCPuvFR1A$7MFYKvVn/ndwgXxabQbS8qhjn/y1x7jhwnRpLrww/2g
Hash 2: {argon2}$argon2id$v=19$m=19456,t=2,p=1$GwjpuqCMPtCzttkzi/YibQ$VlBQsPY/VEbW8h9vjSkFcCUPtg+Y6eI4o4BGQvG0XY0
¿Iguales? false
Verifica la correcta: true
Verifica una incorrecta: false
Hash viejo: {bcrypt}$2a$12$hRUpi2UA3.LLfjKeiuVt/.pEn5HQnQnwfvdnsX9x3JtStvdKi.z.m
Verifica el viejo: true
¿Conviene recalcularlo? true
¿Y el nuevo? false
bcrypt con 73 bytes: password cannot be more than 72 bytes
bcrypt costo 10: 76 ms por verificación
bcrypt costo 12: 306 ms por verificación
Argon2id 19 MiB, t=2: 33 ms por verificación
```

En las tres ejecuciones, bcrypt con costo 10 tardó entre 74 y 76 ms por verificación, con costo 12 entre 300 y 306 ms, y Argon2id entre 32 y 33 ms. Cada punto de costo de bcrypt duplica el tiempo, y por eso pasar de 10 a 12 lo multiplica por cuatro. Que Argon2id tarde menos no lo hace más débil: su protección viene de exigir 19 MiB por intento, algo que una tarjeta gráfica no puede repetir miles de veces en paralelo. Esos tiempos quedan lejos del segundo que sugiere Spring; si tu servidor lo permite, sube la memoria o las iteraciones de Argon2id hasta acercarte a lo que tolera tu inicio de sesión.

`upgradeEncoding` en `true` es la señal para recalcular: después de un `matches` exitoso, guardas `codificador.encode(contrasena)` en lugar del *hash* viejo. En una aplicación con Spring Security completa no hace falta escribirlo: en el código fuente de `spring-security-core` 6.5.11, `DaoAuthenticationProvider` llama a `upgradeEncoding` después de una autenticación exitosa y, si da `true` y configuraste un `UserDetailsPasswordService`, le pasa el *hash* nuevo para que lo guarde.

## Referencias

- OWASP (s. f.). *Password Storage Cheat Sheet*. OWASP Cheat Sheet Series. <https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261214002128/https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)). Secciones "Hashing vs Encryption", "Salting", "Using Work Factors", "Password Hashing Algorithms" (parámetros de Argon2id, scrypt, bcrypt y PBKDF2) y "Upgrading Legacy Hashes".
- Spring (s. f.). *Password Storage*. Spring Security Reference. <https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html> (consultado el 2026-12-19; [copia archivada](https://web.archive.org/web/20261119013649/https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)). Secciones "DelegatingPasswordEncoder" (formato `{id}`), "BCryptPasswordEncoder" (costo por defecto 10 y ajuste a cerca de un segundo) y "Argon2PasswordEncoder" (requiere Bouncy Castle).

Última revisión: 2026-12-19
