# Entrega · <Nombre del proyecto> para <Cliente>

Fecha de entrega: <dd-mmm-aaaa> · Preparado por: <Agencia>

## 1. Dónde vive

| | |
|---|---|
| Sitio en producción | https://<app>.amplify.app (y https://www.<dominio> si aplica) |
| Sitio de pruebas (preview) | https://preview-…--<app>.amplify.app |
| Servicio | AWS Amplify Gen 3: hosting, base de datos Postgres y login |
| Región | us-east-1 (Virginia) |
| Código | <repositorio> |

## 2. De quién es la cuenta

| | |
|---|---|
| Cuenta de AWS | <ID de 12 dígitos> |
| Dueño legal y de la tarjeta | <Cliente / Agencia> |
| Usuario root (MFA) | Lo guarda: <nombre> |
| Acceso de la agencia | Usuario `agencia-<nombre>` con la política `AmplifyGen3ServiceAccess` |

## 3. Lo que cuesta

| Concepto | Al mes (USD) |
|---|---|
| Plan de Amplify (<Basic/Pro/Pro Plus>) | $<0/20/45> |
| Archivos en S3 | ~$<…> |
| Correo (SMTP: <proveedor>) | ~$<…> |
| Dominio (anual / 12) | ~$<…> |
| **Total esperado** | **~$<…>** |

Alerta de presupuesto: `tope-mensual`, $<monto>, avisa a <correo> al 80 % real y al 100 % proyectado.

## 4. Lo que tienes que saber

- **Si el sitio deja de responder** y estás en el plan Basic: probablemente se pasó el límite del
  mes (1 M requests o 100 GB) o el backend se pausó por 7 días sin uso. Avísanos o corre
  `aws amplifygen3 backend resume`.
- **Usuarios:** se registran en <URL>; los correos de acceso salen de <remitente>.
- **Respaldos:** <Pro: recuperación a cualquier punto de los últimos 7 días / Basic: sin respaldo
  automático; exportamos la base cada <frecuencia>>.
- **Datos personales:** viven en la cuenta de <dueño>, región us-east-1.

## 5. Cuando la agencia se vaya

- [ ] Borrar el usuario `agencia-<nombre>` en IAM → Usuarios.
- [ ] Cambiar las claves del SMTP.
- [ ] Revisar en Billing que no haya otros servicios activos.

## 6. Bitácora

Cada cambio que hicimos en la nube está en `NUBE-LOG.md`.
