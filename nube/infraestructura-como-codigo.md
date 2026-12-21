# Infraestructura como código

<!-- cspell:words facturacion hashicorp pais rapidito -->

> **Tipo de página:** explicación. Te ayuda a entender por qué se define la infraestructura en archivos versionados y cómo funciona el ciclo declarar, planear y aplicar; no es un tutorial de Terraform ni de un proveedor de nube.

## El problema

El *bucket* de S3 donde se guardan las facturas lo creó alguien desde la consola de AWS hace dos años. Tiene el versionado activado, cifrado y una regla que borra los archivos temporales, pero nadie sabe exactamente qué casillas marcó. Ahora hay que crear el mismo *bucket* para un segundo país. Alguien lo hace a mano, olvida el versionado, y se entera el día que un archivo se sobrescribe sin copia.

Lo mismo pasa con las redes, los permisos y las bases de datos: la infraestructura configurada a mano no se puede revisar, no se puede repetir con exactitud y nadie sabe qué cambió ni cuándo.

## La idea central

Martin Fowler define la **infraestructura como código** como el enfoque de definir la infraestructura de cómputo y de red a través de código fuente, que se puede tratar como cualquier otro sistema de software: guardarlo en control de versiones y probarlo.

Herramientas como Terraform usan archivos **declarativos**. La documentación de Terraform lo explica así: los archivos describen el estado final de la infraestructura, no los pasos para llegar a él. Tú escribes "quiero un *bucket* con versionado"; la herramienta averigua qué tiene que crear, cambiar o borrar.

## Cómo se estructura

El flujo de trabajo que describe Terraform tiene tres pasos:

```mermaid
flowchart LR
    W[Escribir: archivos .tf en el repositorio] --> P[Planear: terraform plan muestra qué cambiaría]
    P -->|revisión y aprobación| A[Aplicar: terraform apply ejecuta en orden de dependencias]
    A --> E[(Estado: registro de lo que existe)]
    E --> P
```

1. **Escribir.** Se definen los recursos, que pueden ser de varios proveedores a la vez.
2. **Planear.** Terraform genera un plan de ejecución con lo que va a crear, actualizar o destruir.
3. **Aplicar.** Tras la aprobación, ejecuta los cambios respetando las dependencias entre recursos.

Terraform guarda un **archivo de estado** con la infraestructura real que administra, y lo compara con la configuración para decidir qué cambios hacen falta. Por eso el estado se guarda en un lugar compartido y protegido, no en la laptop de una persona.

Fowler recoge, del libro de Kief Morris, las prácticas que acompañan la idea:

- **Archivos de definición** para toda la configuración, y ningún cambio manual en servidores vivos.
- **Sistemas que se documentan solos**: el código es más preciso que un documento de pasos.
- **Versionar todo**, para que cada cambio quede registrado y se pueda auditar.
- **Probar de forma continua**, con *pipelines* que entreguen los cambios de infraestructura como los de la aplicación.
- **Cambios pequeños** en lugar de lotes, porque son más fáciles de depurar y de revertir.
- **Mantener los servicios disponibles** durante los cambios, con técnicas como el [despliegue azul-verde](../operaciones/despliegues-canary-y-azul-verde.md).

## Cuándo no usarlo

- **Para un experimento de una tarde** que vas a borrar al terminar. Escribir el código y manejar el estado cuesta más que hacer clic.
- **Mezclado con cambios a mano en los mismos recursos.** Si alguien modifica desde la consola lo que administra Terraform, el estado y la realidad se separan, y el siguiente `apply` puede deshacer ese cambio sin aviso. Si se adopta, todo cambio a esos recursos pasa por el código.
- **Para configurar lo que corre dentro del servidor** cuando ya hay una imagen de [contenedor](contenedores.md) que lo resuelve. La infraestructura como código crea la plataforma; la imagen define la aplicación.

## Qué se gana y qué se pierde

| Se gana | Se pierde |
| --- | --- |
| Entornos repetibles: el segundo país es el mismo código con otras variables | Hay que aprender el lenguaje y el modelo de la herramienta |
| Cambios de infraestructura revisados en PR antes de aplicarse | Un archivo de estado que hay que guardar, compartir y proteger |
| Historial de quién cambió qué y cuándo | Tentación de arreglar "rapidito" desde la consola y desalinear el estado |

## Confusiones frecuentes

- **"Es lo mismo que un *script* de Bash con la CLI de AWS."** Un *script* imperativo repite sus pasos cada vez y falla si el recurso ya existe. Una herramienta declarativa compara lo que hay con lo que se pide y solo aplica la diferencia.
- **"El plan es un trámite."** Es la revisión: un plan que dice "destruir y recrear" una base de datos se detecta ahí, no después.
- **"El estado es un detalle interno."** Si el estado se pierde o dos personas aplican a la vez con copias distintas, la herramienta deja de saber qué administra.
- **"Con infraestructura como código ya no hace falta saber de redes."** La herramienta ejecuta lo que se declara; si la declaración abre un puerto a internet, lo abre.

## Ejemplo

Terraform con el proveedor de AWS. **No ejecutado:** el entorno donde se escribió esta página no tiene Terraform ni credenciales de AWS, así que el código no se pasó por `terraform validate` ni por `plan`. Declara el *bucket* de facturas con versionado, cifrado y bloqueo de acceso público, parametrizado por país.

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

variable "pais" {
  description = "Código del país, por ejemplo mx o co"
  type        = string
}

resource "aws_s3_bucket" "facturas" {
  bucket = "facturas-${var.pais}-ejemplo"

  tags = {
    servicio = "facturacion"
    pais     = var.pais
  }
}

resource "aws_s3_bucket_versioning" "facturas" {
  bucket = aws_s3_bucket.facturas.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "facturas" {
  bucket = aws_s3_bucket.facturas.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "AES256"
    }
  }
}

resource "aws_s3_bucket_public_access_block" "facturas" {
  bucket                  = aws_s3_bucket.facturas.id
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}
```

Crear el *bucket* del segundo país es correr el mismo código con otra variable (`terraform plan -var pais=co`), y lo que antes eran casillas en la consola ahora son líneas que se revisan en un PR. Las tres configuraciones del *bucket* se declaran como recursos separados que apuntan a él, así que Terraform sabe que debe crear primero el *bucket* y después lo demás.

## Referencias

- Fowler, M. (2016). *InfrastructureAsCode*. <https://martinfowler.com/bliki/InfrastructureAsCode.html> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261116120017/https://martinfowler.com/bliki/InfrastructureAsCode.html)). Definición y prácticas tomadas del libro de Kief Morris.
- HashiCorp (s. f.). *What is Terraform?*. HashiCorp Developer. <https://developer.hashicorp.com/terraform/intro> (consultado el 2026-12-21; [copia archivada](https://web.archive.org/web/20261208211435/https://developer.hashicorp.com/terraform/intro)). Configuración declarativa, flujo escribir, planear y aplicar, y propósito del archivo de estado.

Última revisión: 2026-12-21
