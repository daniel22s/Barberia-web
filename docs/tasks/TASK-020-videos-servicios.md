# TASK-020 — Videos reales en servicios

Los videos entregados por el dueño se muestran en las tarjetas de VÉKTRA BASIC (archivo Web Vektraa), VÉKTRA EXPERIENCE, Ondulación y Alisado. Cada tarjeta utiliza un fotograma real como portada. Las demás conservan sus imágenes.

## Resultados reales y pendientes

- Se actualizó el catálogo, su esquema, el campo opcional de Pages CMS y el componente de tarjeta. Los videos se sirven en MP4 con controles nativos, sin audio ni reproducción automática.
- `npm run check` pasó con Node 22.23.4: tipos, lint, compilación y 44 pruebas.
- Chromium a 375 y 1280 px verificó cuatro videos reproducibles, cinco imágenes, cero solicitudes iniciales de MP4 y ausencia de desbordamiento.
- Lighthouse móvil local: rendimiento 98, accesibilidad 100, buenas prácticas 100 y SEO 100.
- La integración a main queda pendiente de revisión del dueño.
