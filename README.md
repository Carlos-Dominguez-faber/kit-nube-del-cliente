# Kit Nube del Cliente

Regalo de la clase **«AWS ya hizo su Supabase»** de Imperio Agéntico (17 de diciembre de 2026).

Para que la próxima vez que un cliente te pregunte "¿y dónde vive esto?" tengas la respuesta, el
costo y la cuenta lista en una sesión de Claude Code.

| Qué | Para qué |
|---|---|
| **Calculadora** (`calculadora.html`) | Mueves visitas, usuarios, datos y número de clientes, y te dice cuánto cuesta al mes en Amplify, Supabase + Vercel y Cloudflare, cuál conviene y qué se rompe primero. También para 1 o 40 clientes |
| **Skill `nube-del-cliente`** | Claude decide el stack, arma la cuenta de AWS a tu nombre (Organizations) o a nombre del cliente (usuario para tu agencia), pone alerta de presupuesto, publica con Amplify Gen 3, conecta tu SMTP y deja `ENTREGA.md` |
| **Política IAM oficial** | `AmplifyGen3ServiceAccess`, lista para que tu cliente te dé acceso sin compartir su contraseña |
| **Plantilla de ENTREGA.md** | Lo que el cliente necesita saber: URLs, dueño, costo, alertas y cómo sacarte cuando te vayas |
| **Comparativa** (`guias/comparativa.md`) | Lo gratis, cuándo pagar, SMTP, CLI, hasta dónde escala y las dos formas de manejar cuentas |
| **Prompt de deploy** (`guias/PROMPT-DEPLOY.md`) | Copias, cambias el bloque del cliente y Claude lo publica |

## Instálalo

### En la app de escritorio (pestaña Code)

1. Botón **+** junto a la caja del prompt → **Plugins**.
2. **Add marketplace** y escribe `Carlos-Dominguez-faber/kit-nube-del-cliente`.
3. **Add plugin** en **nube-del-cliente**.

### En la terminal

```
/plugin marketplace add Carlos-Dominguez-faber/kit-nube-del-cliente
/plugin install nube-del-cliente@imperio-agentico-nube
```

### O pídeselo a Claude

```
Instala el plugin nube-del-cliente del marketplace Carlos-Dominguez-faber/kit-nube-del-cliente.
```

## Antes de usar la skill

```bash
brew install awscli          # Windows: el instalador oficial de AWS CLI v2
aws amplifygen3 help         # si no aparece, actualiza el CLI
aws login                    # tu usuario de consola de AWS
```

Node 24 o más nuevo. Docker abierto si quieres probar el backend en tu compu.

## Lo que la skill nunca hace

Pedirte tarjetas, la contraseña del root, códigos de MFA o access keys. Y se detiene a preguntarte
antes de publicar a producción, borrar algo, crear una cuenta o cambiar el plan.

## Licencia

MIT. Úsalo con tus clientes.
