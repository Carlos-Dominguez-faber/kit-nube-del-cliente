# Amplify Gen 3 contra Supabase + Vercel y Cloudflare

Revisado el 14 de diciembre de 2026 en las páginas oficiales de cada proveedor. Precios en dólares.

## Qué es cada uno

| | **AWS Amplify Gen 3** | **Supabase + Vercel** | **Cloudflare** |
|---|---|---|---|
| Base de datos | Postgres 17 administrado | Postgres | D1 (SQLite) |
| Login | Better Auth administrado (correo, Google, GitHub, magic link, passkey, 2FA, Cognito) | Supabase Auth | No trae (Access para equipos, o el tuyo) |
| API de datos | PostgREST + RLS (igual que Supabase) | PostgREST + RLS | La escribes tú (Workers) |
| Archivos | S3 (se conecta) | Supabase Storage | R2 |
| Tiempo real | No | Sí | Durable Objects (lo armas) |
| IA en la misma cuenta | Bedrock | Externa | Workers AI |
| Hosting | Next.js, Nuxt, Astro, SvelteKit con SSR | Vercel | Workers (Next.js vía OpenNext) |
| CLI | `aws amplifygen3` | `supabase` + `vercel` | `cf` / `wrangler` |
| Regiones | 9; ninguna en Latinoamérica (usa us-east-1) | Supabase tiene São Paulo | Red global |

## Lo gratis

| | Amplify Basic | Supabase Free + Vercel Hobby | Cloudflare Free |
|---|---|---|---|
| Proyectos | 25 apps, 2 backends por cuenta | 2 proyectos activos | 10 bases D1 |
| Base | ~1 GB por backend | 500 MB | 5 GB en total |
| Tráfico | 100 GB y 1 M requests al mes | Vercel 100 GB; Supabase 5 GB | Sin costo de salida; 100,000 requests al día |
| Correos de login | ~100 al día por cuenta y región | 2 por hora, solo a tu equipo | — |
| Se duerme | A los 5 min sin tráfico; se pausa a los 7 días | Se pausa a la semana | No |
| Uso comercial | Sí | **Vercel Hobby no** | Sí |
| Al pasarte | Deja de servir | Pausa o pide subir de plan | D1 falla hasta las 00:00 UTC |

**La capa gratuita de AWS** (cuentas creadas desde el 15-jul-2025): $100 de crédito más hasta $100
por explorar servicios, durante 6 meses o hasta gastarlo. El plan Basic de Amplify es aparte y no
gasta crédito.

## Cuándo vale la pena pagar

| | Amplify | Supabase + Vercel | Cloudflare |
|---|---|---|---|
| Plan | Pro $20 por cuenta (Pro Plus $45), sin cobro por asiento | Supabase Pro $25 (+$10 por proyecto); Vercel Pro $20 por asiento | Workers Paid $5 |
| Paga cuando… | Es producción (Basic no tiene excedente), quieres respaldo de 7 días o más de 2 backends | El cliente cobra con la app (Vercel Hobby no es comercial) o pasas 500 MB | Pasas 100,000 requests al día o 10 ms de CPU |
| Tope | Excedente apagado; tú pones el tope (máx. $300) | Spend cap en Supabase; Vercel $200 por defecto | Por uso, sin egress |

## Hasta dónde escala Amplify Gen 3

- 500 requests por segundo por backend (1,000 por BCU con 2 o más), 10,000 por cuenta.
- La base sube sola hasta 1 BCU en Basic, 4 en Pro y 16 en Pro Plus.
- SSR: 2 GB de memoria y 60 segundos por request. Lecturas de hasta 1,000 filas.
- Pro deja de servir pasando 3 M requests o 3 TB; Pro Plus, 30 M o 150 TB. Enterprise "próximamente".

## Correo (SMTP)

- **Amplify:** remitente compartido de ~100 al día. Tu SMTP en
  `backend.auth.platform.customEmail.smtp` (host, port, username, password con `${env:…}`, from) y
  ya no hay tope diario. Plantillas propias: `aws amplifygen3 templates scaffold`.
- **Supabase:** 2 por hora y solo a tu equipo. SMTP propio en el dashboard.
- **Cloudflare:** no trae login; si mandas correos, Email Sending o un proveedor externo.

## Cómo te conectas a AWS

```bash
brew install awscli            # o el instalador oficial; necesitas la v2 al día
aws login                      # abre el navegador con tu usuario de consola
aws sts get-caller-identity    # confirma en qué cuenta estás
aws amplifygen3 help
```

## Tú dueño o el cliente dueño

| | **A · Cuenta de la agencia** | **B · Cuenta del cliente** |
|---|---|---|
| Cómo | AWS Organizations, una cuenta miembro por cliente | El cliente abre su cuenta y te crea un usuario |
| Tarjeta | La tuya (facturación consolidada) | La del cliente |
| Gratis | Hasta 10 planes Basic por organización | Cada cuenta su Basic |
| Cobras | Mensualidad de hosting + mantenimiento | Proyecto (y soporte opcional) |
| Si el cliente se va | Migras tú: no hay "transferir app" | Borra tu usuario y listo |
| Úsalo para | Landings y apps sin datos sensibles | Salud, finanzas, menores, empresas grandes |
