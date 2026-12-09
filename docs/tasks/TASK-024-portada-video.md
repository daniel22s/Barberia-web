# TASK-024 — Portada visible mientras carga el video

## Aprobación y alcance
El dueño reporta el 2026-12-09 un recuadro vacío en la portada. Corregir la superposición del reproductor sobre la imagen y la reanudación automática al regresar a la portada. Mantener contenido y controles existentes, sin dependencias nuevas.

## Resultados reales y pendientes
- Diagnóstico público: foto disponible (naturalWidth 576) y MP4 HTTP 200; reproductor detenido con readyState 1 y tiempo 0. El video absoluto y su fondo opaco ocultan la foto antes de tener un fotograma. No se atribuye a codec o red sin evidencia.
- Portada.astro: video transparente hasta loadeddata/playing, vuelve a mostrar foto si falla o se vacía. Reanuda solo si fue pausado por salir de pantalla o por movimiento reducido; conserva la pausa manual tras iniciar.
- Pendientes: comprobaciones y publicación.

- `npm run check` (Node 22.23.4): tipos, lint, compilación y 44 pruebas correctos. Lighthouse móvil local: Performance 100 / Accessibility 100 / Best Practices 100 / SEO 100.
- Navegador integrado: respaldo visible a 375 y 1280 px; fixture temporal con source inexistente conserva foto (naturalWidth 576, video opacity 0). Capturas en task-024. Fixture solo en dist ignorado, eliminado por el build final.
- Sin JavaScript se conserva video nativo y poster: la transparencia solo se activa desde el script.
- Limitación: el navegador integrado se quedó en readyState 1/tiempo 0 tanto en producción previa como en local; no se declara reproducción audiovisual validada ni causa de codec confirmada. El intento de instalar una herramienta externa de diagnóstico falló por timeout de descarga; ninguna dependencia se añadió al proyecto.

- Producción: main 989b5c4, build cliente a8d78152-ff7a-46a4-86de-aab870498854, versión b2af43d1, tráfico 100% y Listo confirmados en panel. Foto visible en dominio, captura produccion.jpg. También hay build de otra cuenta, pero cliente sí tiene despliegue automático correcto; la consulta inicial se adelantó a su finalización. Reproducción audiovisual sigue pendiente de confirmar en navegador del usuario.
