# Flujo de Git y despliegues

## SonarQube y Black Duck SCA obligatorios

Codex y Claude Code deben comprobar ambos controles en cada tarea de desarrollo, auditoría o revisión de PR. Antes de aprobar cambios de código, dependencias, configuración o infraestructura, ejecuta las integraciones autorizadas o consulta sus informes para la revisión exacta evaluada.

- **SonarQube**. Verifica el Quality Gate, los problemas nuevos de fiabilidad, seguridad y mantenibilidad, los puntos de seguridad por revisar, la cobertura y la duplicación disponibles.
- **Black Duck SCA**. Verifica las dependencias directas y transitivas, las vulnerabilidades conocidas y el cumplimiento de las políticas de licencias del proyecto.
- Registra por herramienta el commit o revisión, el resultado y una referencia verificable al informe. Distingue problemas previos de los introducidos, corrige los hallazgos del cambio dentro del alcance autorizado y vuelve a validar la revisión final.
- Si un control falla, informa **FALLIDO**. Si falta acceso, integración o evidencia vigente, informa **NO VERIFICADO**, explica el bloqueo y deja la aprobación pendiente. Las herramientas alternativas solo aportan evidencia complementaria. No omitas controles, rebajes umbrales ni publiques código privado en servicios no autorizados.
- Para cambios exclusivamente de texto sin impacto ejecutable, documenta el alcance y respeta los controles exigidos por el repositorio. No declares aprobados análisis que no se ejecutaron.

El sitio se despliega en Vercel (`https://dinametra-crypto-dashboard.vercel.app/`), que publica cada push a `main` y crea vistas previas por pull request.

- Mantén commits coherentes y enfocados.
- Antes de fusionar, ejecuta `npm test -- --watch=false` y `npm run build`.
- No reescribas commits ya publicados ni uses force push.
- `netlify.toml` solo mantiene la redirección 301 del dominio antiguo de Netlify; no lo uses para configurar el sitio.
