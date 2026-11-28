# TASK-016 — Identidad en la pestaña

## Aprobación y alcance
Solicitud directa del dueño el 2026-11-28: mejorar el favicon y mostrar primero «VEKTRA HAIR STUDIO» en el título. Se conserva después la descripción local. Sin cambiar nombre comercial del contenido ni dependencias.

## Resultados reales y pendientes
En ejecución. Icono SVG geométrico V con acento, fondo salvia y letra microcemento, generado junto con PNG por el pipeline existente. Título desde logoTexto/logoSubtexto del contenido, mayúsculas sin diacríticos según texto solicitado. URLs de favicon versionadas para renovar caché.

- `npm run check` (Node 22.23.4): tipos, lint y build correctos; 44/44 pruebas.
- Lighthouse móvil local con Wrangler en puerto 4338: Performance 100, Accessibility 100, Best Practices 100, SEO 100.
- Navegador local: título nuevo comprobado; vistas a 375 y 1280 revisadas. Capturas en docs/diseno/resultados/task-016.
- Archivos cambiados: Base.astro, recursos-seo.mjs y registro de TASK-016.
- Pendiente revisión del Arquitecto e integración/publicación. No se fusionó main. La web pública muestra un selector de servicios ausente en este checkout: sincronizar antes de desplegar para conservarlo.
