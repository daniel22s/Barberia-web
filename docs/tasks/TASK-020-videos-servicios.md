# TASK-020 — Videos reales en servicios

Los videos entregados por el dueño se muestran en las tarjetas de VÉKTRA BASIC (archivo Web Vektraa), VÉKTRA EXPERIENCE, Ondulación y Alisado. Cada tarjeta utiliza un fotograma real como portada. Las demás conservan sus imágenes.

## Resultados reales y pendientes

- Se actualizó el catálogo, su esquema, el campo opcional de Pages CMS y el componente de tarjeta. Los videos se sirven en MP4 con controles nativos, sin audio ni reproducción automática.
- `npm run check` pasó con Node 22.23.4: tipos, lint, compilación y 44 pruebas.
- Chromium a 375 y 1280 px verificó cuatro videos reproducibles, cinco imágenes, cero solicitudes iniciales de MP4 y ausencia de desbordamiento.
- Lighthouse móvil local: rendimiento 98, accesibilidad 100, buenas prácticas 100 y SEO 100.
- La integración a main queda pendiente de revisión del dueño.

### Ajuste tras revisar la beta

- Los videos ocupan todo el ancho de sus tarjetas y conservan la proporción original. Se reproducen en bucle y en silencio al entrar en pantalla, y se pausan al salir. El visitante puede pausar o reproducir manualmente. Con movimiento reducido se presenta el fotograma hasta que el visitante pulse reproducir.
- Volvieron a pasar tipos, lint, compilación y pruebas. Chromium a 375 y 1280 px verificó el encuadre, el inicio automático y las pausas. También se probó reproducción manual con movimiento reducido.
- Lighthouse móvil local en la última ejecución: rendimiento 84, accesibilidad 100, buenas prácticas 100 y SEO 100.

### Tamaño de video en celular

- En pantallas de menos de 640 px, los videos quedan centrados a un máximo de 300 px de alto y 45 % de la altura visible. Conservan su encuadre original. Fuera de ese tamaño se mantiene el video a ancho de tarjeta.
- Tipos, lint, compilación y pruebas correctos. Chromium verificó el tamaño y la proporción a 320, 375, 390 y 1280 px sin desbordamiento.
- Lighthouse móvil local: rendimiento 100, accesibilidad 100, buenas prácticas 100 y SEO 100.

### Fotogramas en servicios y clips en resultados

- El catálogo utiliza un fotograma real para cada uno de los cuatro servicios. Los videos pasan a Resultados reales, junto a los dos trabajos previos. Cada clip se carga al reproducirlo.
- La portada se inicia automáticamente en silencio, se pausa fuera de pantalla y respeta la preferencia de movimiento reducido. En celular conserva la proporción original y queda limitada a 300 px de alto.
- Tipos, lint, compilación y pruebas correctos. Chromium a 375 y 1280 px verificó reproducción de portada, encuadre compacto, cuatro fotos reales en servicios, reproducción manual de los cuatro resultados y los enlaces previos.
- Lighthouse móvil local: rendimiento 100, accesibilidad 100, buenas prácticas 100 y SEO 100.
