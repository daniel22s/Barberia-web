# TASK-018 — Identidad en la pestaña

## Aprobación y alcance
Solicitud directa del dueño el 2026-11-28: mejorar el favicon y mostrar primero «VEKTRA HAIR STUDIO» en el título. Se conserva después la descripción local. Sin cambiar nombre comercial del contenido ni dependencias.

## Resultados reales y pendientes
En ejecución. Icono SVG geométrico V con acento, fondo salvia y letra microcemento, generado junto con PNG por el pipeline existente. Título desde logoTexto/logoSubtexto del contenido, mayúsculas sin diacríticos según texto solicitado. URLs de favicon versionadas para renovar caché.

- `npm run check` (Node 22.23.4): tipos, lint y build correctos; 44/44 pruebas.
- Lighthouse móvil local con Wrangler en puerto 4338: Performance 100, Accessibility 100, Best Practices 100, SEO 100.
- Navegador local: título nuevo comprobado; vistas a 375 y 1280 revisadas. Capturas en docs/diseno/resultados/task-016.
- Archivos cambiados: Base.astro, recursos-seo.mjs y registro de TASK-018.
- Pendiente revisión del Arquitecto e integración/publicación. No se fusionó main. La web pública muestra un selector de servicios ausente en este checkout: sincronizar antes de desplegar para conservarlo.

## Selección final y autorización
El dueño selecciona diseño 08 y autoriza integración a main y producción el 2026-11-28. Logo VÉK/TRA de dos líneas, tipografía serif con contornos vectoriales, subtítulo HAIR STUDIO; favicon VÉ. Se integró origin/main 23f6907 para conservar selector de servicios. SVG optimizado por pipeline Astro; favicon generado con Sharp y colores de paleta. Sin dependencias nuevas del proyecto.

- Verificación final: `npm run check`, tipos/lint/build correctos y 44/44 pruebas; Lighthouse móvil {'performance': 100, 'accessibility': 100, 'best-practices': 100, 'seo': 100, 'agentic-browsing': 100}. Vistas 375 y 1280 revisadas; capturas task-018. Archivos: Logo.astro, Base.astro, recursos-seo.mjs, logo.svg, isotipo.svg y documentación.
