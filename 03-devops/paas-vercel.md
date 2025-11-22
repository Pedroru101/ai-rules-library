# Reglas DevOps: PaaS (Vercel / Netlify)

## Stack: Vercel | Netlify | Serverless Functions | Edge Network

---

## ESTRUCTURA

```
raiz/
  public/                   # Assets estáticos (imágenes, fuentes)
  api/                      # (Opcional) Serverless Functions (Standalone)
  vercel.json               # (O Vercel) Configuración headers/redirects
  netlify.toml              # (O Netlify) Build settings & plugins
  .env.example              # Variables públicas requeridas
```

---

## REGLAS OBLIGATORIAS

### Mentalidad Serverless (Stateless)

- **Sistema de Archivos**: Prohibido escribir archivos en runtime (`fs.writeFile`). Usar almacenamiento externo (S3, Supabase Storage, Cloudinary).
- **Persistencia**: No usar variables globales para guardar estado entre peticiones. Usar Redis (Upstash) o BD externa.
- **Timeouts**: Procesos backend deben durar <10s (Vercel Free) o <60s (Pro). Para tareas largas, usar Colas (Inngest/Trigger.dev).

### Configuración & Build

- **Archivo Config**: `vercel.json` o `netlify.toml` obligatorio para definir headers (CORS, Cache-Control) y redirects.
- **Build Command**: Debe ser explícito (`npm run build`).
- **Output Directory**: Verificar framework (`dist` para Vite, `.next` para Next.js).
- **Environment**: Las variables se configuran en el Dashboard del proveedor, NO en `.env` en producción.

### Optimización (Cold Starts)

- Importaciones ligeras: Evitar librerías pesadas en API Routes.
- **Edge Functions**: Preferir Edge (Vercel) para lógica simple (redirecciones, auth básica) por menor latencia.

### Cache Control

- Configurar headers `Cache-Control` en `vercel.json` para assets estáticos (`max-age=31536000, immutable`).
- `stale-while-revalidate` para contenido dinámico pero cacheable.

---

## PROHIBIDO

- Usar bases de datos basadas en archivos (SQLite, JSON db) localmente.
- `cron` jobs nativos del SO (usar Vercel Cron / Netlify Scheduled Functions).
- Websockets nativos (usar Pusher o Server-Sent Events).
- Hardcodear API URLs (usar variables de entorno relativas o absolutas).
- Dependencias `devDependencies` en producción (usar `--omit=dev`).

---

## CHECKLIST

- [ ] vercel.json / netlify.toml creado
- [ ] Sin escritura en disco (fs)
- [ ] Variables de entorno en Dashboard
- [ ] Build command verificado
- [ ] Assets optimizados
- [ ] Sin SQLite local

---

## EJEMPLO (vercel.json)

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" },
        { "key": "X-Frame-Options", "value": "DENY" }
      ]
    }
  ],
  "rewrites": [
    { "source": "/api/:path*", "destination": "https://api.mi-backend.com/:path*" }
  ]
}
```
