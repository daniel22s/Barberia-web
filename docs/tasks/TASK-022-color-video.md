# TASK-022 — Color del video de Alisado

El clip original usa HDR HLG con primarias BT.2020. La versión web anterior reducía la profundidad de bits pero seguía marcada como HDR, y su miniatura no tenía una conversión equivalente. El nuevo MP4 aplica mapeo de tonos a SDR BT.709 y la miniatura se extrae de ese mismo MP4. Se usa un nombre nuevo para evitar servir la versión anterior desde caché.

## Resultados reales

- Pasaron tipos, lint, compilación y las 44 pruebas existentes.
- Chromium móvil verificó la carga bajo interacción y comparó la miniatura con el fotograma en reproducción. La diferencia media fue de 1,54 niveles RGB sobre 255.
- Lighthouse móvil local: rendimiento 94, accesibilidad 100, buenas prácticas 100 y SEO 100.
