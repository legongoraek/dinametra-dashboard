# Crypto Market Dashboard - Prueba Técnica Dinametra

Dashboard interactivo desarrollado como prueba técnica Front-End para Dinametra.

La aplicación permite visualizar información del mercado de criptomonedas usando la API pública de CoinGecko. Incluye filtros dinámicos, cards de resumen, gráficos interactivos, tabla paginada, manejo de estados de carga/error y diseño responsivo.

## Sitio publicado

La aplicación está desplegada públicamente en Vercel:

https://dinametra-crypto-dashboard.vercel.app/

La dirección anterior en Netlify (`dinametra-dashboard.netlify.app`) redirige con 301 a la nueva.

---

## Flujo de despliegues

Vercel despliega automáticamente cada push a `main` y genera una vista previa por cada pull request. Antes de fusionar se ejecutan las pruebas y el build de producción (`npm test -- --watch=false` y `npm run build`); el workflow `seo-geo-verify` los repite en CI.

`netlify.toml` solo se conserva para que el sitio antiguo de Netlify redirija al nuevo dominio.
