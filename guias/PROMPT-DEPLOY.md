# Prompt: tu app en AWS en una sesión

Abre Claude Code en la carpeta de tu proyecto (Next.js, Astro, Nuxt, SvelteKit o un sitio
estático), con la skill `nube-del-cliente` instalada, y pega esto. Cambia solo el bloque del cliente.

```
Usa la skill nube-del-cliente.

CLIENTE
- Nombre: Clínica Sonrisa Perfecta
- Qué hace la app: agenda de citas para la recepción
- ¿Cobro mensualidad o entrego y me voy?: entrego y me voy
- ¿Datos sensibles?: sí, datos de pacientes
- Correo del dueño de la cuenta para las alertas: (lo pongo cuando me lo pidas)

LO QUE QUIERO
1. Confirma que Amplify Gen 3 es el stack correcto y dime por qué en dos líneas.
2. Prepara la cuenta en el modo que corresponda, con alerta de presupuesto de $25.
3. Agrega el backend: login con correo y contraseña, y una tabla con RLS para lo que hace la app.
4. Pruébalo en local (registro, entrada, una alta y un curl anónimo que debe fallar).
5. Publica a preview y dame la URL. Antes de producción, detente y pregúntame.
6. Deja ENTREGA.md y NUBE-LOG.md.

Reglas: una pregunta a la vez; nunca me pidas tarjetas, contraseñas del root ni access keys;
detente antes de producción, de borrar algo o de cambiar el plan.
```

**Antes de pegarlo:**
- `aws --version` (v2 al día) y `aws amplifygen3 help` responden.
- `aws login` hecho (o el usuario que te creó tu cliente).
- Node 24 o más nuevo. Docker abierto si quieres probar en local.
