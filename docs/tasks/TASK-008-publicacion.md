# TASK-008 — Publicación, dominio y Google

## Objetivo
Publicar la web en `vektrahairstudio.com` (o el dominio que compre el cliente) con HTTPS y dejarla registrada en los buscadores.

## Contexto
Depende de TASK-001 a 007 y de que el cliente compre el dominio con su correo (ADR-0002). La mayor parte la hace **el desarrollador humano** en paneles web; Codex solo prepara archivos.

## Requisitos
**Incluye (Codex)**
- `public/_headers` de Cloudflare Pages: caché larga para `/_astro/*`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`, CSP que permita solo lo que la web usa.
- `public/_redirects`: `www` → dominio principal (o al revés, según se decida).
- `docs/DEPLOYMENT.md`: pasos exactos usados.
- `scripts/prepublicar.mjs` + `npm run prepublicar` (lo ejecuta el build de producción): falla si en `src/content/` quedan `[MARCADORES]`, el teléfono `51900000000`, coordenadas `0,0`, precios 0 o duraciones de 1 min.
- Node: confirmar que Cloudflare Pages usa la versión de `.nvmrc` (22.23.4, la exige Astro 7).

**Incluye (desarrollador humano)**
- Proyecto de Cloudflare Pages conectado al repositorio (`main` = producción; ramas = vista previa), Node 22, comando `npm run build`, carpeta `dist`.
- Dominio en Cloudflare, HTTPS activo y redirección `www`.
- Cloudflare Web Analytics.
- Google Search Console y Bing Webmaster Tools: verificar el dominio y enviar el sitemap.
- Enlace de la web en el Perfil de Empresa de Google, TikTok, Instagram y Facebook.

**No incluye:** verificación del Perfil de Google (la hace Google).

## Restricciones
- Cuentas a nombre del cliente; el desarrollador como miembro. Sin secretos en el repositorio.

## Criterios de aceptación
1. `https://vektrahairstudio.com` carga con HTTPS válido; `http://` y `www` redirigen.
2. securityheaders.com da A o más.
3. El sitemap figura como «correcto» en Search Console.
4. Criterios 1–8 de `docs/REQUIREMENTS.md` revisados y anotados.

## Pruebas requeridas
Comprobación de los criterios con fecha y capturas; `curl -I` de las redirecciones anotado.

## Documentación a actualizar
`docs/DEPLOYMENT.md`, `README.md` (URL publicada), `CLAUDE.md` (estado).

## Resultados reales y pendientes
### 2026-11-28 — publicación solicitada directamente por el dueño

- Publicada en https://vektrahairstudio.com/ dentro de la cuenta del cliente (Jassmar24), Worker `barberia-web`, repositorio `daniel22s/Barberia-web`, producción `main`. Se conserva Workers Static Assets ya existente, documentado desde TASK-013.
- Conectados raíz y `www` desde Dominios del Worker. Activado «Usar siempre HTTPS» y regla 301 «Vektra: www a HTTPS sin www», patrón `*://www.vektrahairstudio.com/*`, destino `https://vektrahairstudio.com/${2}`, conservando query.
- Configurada variable de **compilación** `SITE_URL=https://vektrahairstudio.com` y reintentada compilación desde el panel (#892c7cf9). Canonical, robots y sitemap públicos ya usan el dominio definitivo. Node 22.23.4 confirmado en registro de Cloudflare.
- Rama local `web/task-008-publicacion`: actualizados `src/content/negocio.json`, README, DEPLOYMENT y CLAUDE para conservar la configuración definitiva y el registro; no se fusionó main. Producción usa main existente más SITE_URL.
- `npm run check` con Node 22.23.4: tipos sin errores/avisos, lint correcto, compilación correcta y 44/44 pruebas. Advertencia de build: colección de reseñas vacía (sin reseñas inventadas).
- `wrangler dev --port 4338` y Lighthouse móvil sobre compilación local: Performance 100, Accessibility 100, Best Practices 100, SEO 100. Resumen en `docs/diseno/resultados/task-008/`.
- Revisión de web pública a 375 y 1280 px; portada y servicios visibles, capturas guardadas. Sin prueba en dispositivo Android físico.
- `curl -I`: HTTPS raíz 200; HTTP raíz 301 a HTTPS; www HTTP/HTTPS 301 al dominio principal. La prueba HTTPS www con `/prueba?origen=qa` conserva ruta y consulta. DNS de www confirmado en 1.1.1.1; inicialmente el resolvedor local conservaba respuesta negativa, después resolvió normalmente. 404 pública devuelve 404. Cabeceras y resultados en `http.json`.
- Pendientes del cierre completo de TASK-008: Search Console/Bing y envío del sitemap, Web Analytics, evaluación externa de securityheaders.com, prueba externa de Google, CMS desde celular, aprobación final del cliente y actualización de sus perfiles sociales. No se declaran realizados. El despliegue y dominio sí quedaron operativos.
