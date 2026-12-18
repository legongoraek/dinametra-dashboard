# Flujo de Git y despliegues

El sitio se despliega en Vercel (`https://dinametra-crypto-dashboard.vercel.app/`), que publica cada push a `main` y crea vistas previas por pull request.

- Mantén commits coherentes y enfocados.
- Antes de fusionar, ejecuta `npm test -- --watch=false` y `npm run build`.
- No reescribas commits ya publicados ni uses force push.
- `netlify.toml` solo mantiene la redirección 301 del dominio antiguo de Netlify; no lo uses para configurar el sitio.
