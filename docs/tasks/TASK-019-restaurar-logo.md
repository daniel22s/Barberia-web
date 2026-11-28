# TASK-019 — Restaurar logo horizontal

## Aprobación y alcance
El dueño solicita el 2026-11-28 restaurar el logo anterior y publicarlo en main/producción. Se retira el SVG apilado para recuperar la marca horizontal desde negocio.json y el tamaño anterior de Logo.astro. Se conservan título de pestaña, favicon y selector.

## Resultados reales y pendientes
En ejecución. Archivos: Logo.astro, retirada de logo.svg y documentación. Sin dependencias nuevas.

- `npm run check` con Node 22.23.4: tipos, lint, compilación correctos, 44/44 pruebas. Lighthouse móvil local con Wrangler puerto 4340: Performance 100 / Accessibility 100 / Best Practices 100 / SEO 100. Revisión 375 y 1280 correcta, capturas guardadas. Se autoriza envío a main y publicación automática.

- Publicación verificada en https://vektrahairstudio.com/: main 9d6d352, marca horizontal de texto en cabecera y pie, captura móvil de producción guardada.
