# Totalplay — Calculadora de Valor (Vercel)

Calculadora interactiva de valor para reclutamiento con IA, con envío de PDF por correo. Diseñada para uso interno del equipo de ventas Totalplay (powered by Beecker AI Agents).

## Estructura

```
totalplay-vercel/
├── index.html              ← la calculadora (estática)
├── api/
│   └── send-pdf.js         ← Vercel Serverless Function: envía el PDF por email
├── package.json
├── vercel.json
└── README.md
```

## Antes de desplegar — 3 cosas que tienes que hacer

### 1. Crear cuenta en Resend (proveedor de email transaccional)

Ve a https://resend.com y crea una cuenta gratuita (free tier: 3,000 emails/mes, 100/día — más que suficiente para uso interno de ventas).

Una vez dentro, en **API Keys → Create API Key**, copia el valor (algo como `re_XXXXXXXXX...`). Lo vas a pegar en Vercel en el siguiente paso.

### 2. (Recomendado) Verificar tu dominio en Resend

Para que los emails salgan de `calculadora@totalplay.com.mx` y no de la dirección genérica de pruebas:

En Resend → **Domains → Add Domain** → escribe `totalplay.com.mx`. Resend te da tres registros DNS (TXT, MX, DKIM) que tu equipo de IT debe agregar al DNS de Totalplay. Tarda 5–60 minutos en verificarse.

**Mientras se verifica**, puedes usar `onboarding@resend.dev` como remitente para hacer pruebas (solo entrega a la dirección de email con la que creaste la cuenta Resend).

### 3. Configurar variables de entorno en Vercel

En el dashboard de Vercel, dentro del proyecto: **Settings → Environment Variables**. Agrega tres:

| Nombre | Valor de ejemplo | Notas |
|---|---|---|
| `RESEND_API_KEY` | `re_XXXXXXXXX...` | Del paso 1 |
| `FROM_EMAIL` | `Totalplay <calculadora@totalplay.com.mx>` | Tu dominio verificado (o `onboarding@resend.dev` para pruebas) |
| `BCC_EMAIL` | `ventas@totalplay.com.mx` | Copia oculta para el equipo de ventas (opcional, dejar vacío para no copiar) |

Marca las tres para Production + Preview + Development.

## Despliegue

### Opción A — desde la línea de comandos

```bash
cd totalplay-vercel
npm i -g vercel        # solo la primera vez
vercel login           # solo la primera vez
vercel                 # despliegue preview
vercel --prod          # despliegue a producción
```

Vercel detecta automáticamente que es un proyecto sin framework (HTML estático + API) y publica `index.html` en la raíz y `api/send-pdf.js` en `/api/send-pdf`.

### Opción B — desde la web

1. Comprime la carpeta `totalplay-vercel` en un .zip
2. En Vercel → **Add New… → Project → Import** y arrastra el zip
3. Configura las variables de entorno antes del primer deploy (ver paso 3 arriba)
4. Click **Deploy**

### Opción C — desde GitHub

1. Sube esta carpeta a un repo (público o privado) de tu organización
2. En Vercel → **Import Project** y selecciona el repo
3. Configura las env vars
4. Cada `git push` despliega automáticamente

## Probar en local

```bash
cd totalplay-vercel
vercel dev
```

Abre `http://localhost:3000`. El botón **Descargar PDF** funciona offline; el botón **Enviar por correo** llama a la función real con tus variables de entorno locales (configuralas en `.env.local`).

## Acceso restringido (recomendado para uso interno)

Como es una herramienta interna, ponla detrás de SSO con **Vercel Authentication** (Settings → Deployment Protection → Vercel Authentication → Standard Protection). Solo miembros de tu team Vercel podrán acceder. Es gratis y se activa en un click.

Si quieres SSO con el Microsoft 365 / Google Workspace de Totalplay, agrega **Vercel SAML SSO** (plan Enterprise) o pon la URL detrás de **Cloudflare Access** (free hasta 50 usuarios).

## Cómo agregar logging / CRM más adelante

La función `api/send-pdf.js` es el cuello de botella natural: cada envío pasa por ahí. Para registrar quién envió qué a quién, agrega después del envío exitoso de Resend:

```javascript
// Ejemplo: log a Vercel KV o webhook a HubSpot/Salesforce
await fetch("https://api.hubapi.com/crm/v3/objects/contacts", {
  method: "POST",
  headers: { "Authorization": `Bearer ${process.env.HUBSPOT_TOKEN}`, "Content-Type": "application/json" },
  body: JSON.stringify({ properties: { email, firstname: name, company, totalplay_estimated_value: totalFormatted } })
});
```

## Costos esperados

- **Vercel**: free tier (Hobby) — suficiente para uso interno. Pasa a Pro ($20/mes) si necesitas SAML o más analytics.
- **Resend**: free hasta 3,000 emails/mes. Plan pago: $20/mes para 50,000 emails.
- **Dominio**: el que ya usa Totalplay; no se gasta nada adicional, solo se agregan registros DNS.

Total realista para uso interno de ventas: **$0/mes**.

## Soporte

El código está hecho para ser modificable por un dev de tu equipo. Las piezas críticas:

- **Calcular**: función `calculate()` en `index.html` (sección `<script>`)
- **PDF**: función `buildPdf()` + `drawBrief()` en `index.html`
- **Email**: `api/send-pdf.js`

Buena suerte.
