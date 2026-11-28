# CLAUDE.md — Barbería Web

## Antes de empezar cualquier tarea

1. Lee este archivo, `docs/REQUIREMENTS.md`, `docs/QUESTIONS.md` y las ADR de `docs/DECISIONS/`.
2. Distingue **confirmado**, **suposición**, **propuesta** y **pendiente**. Si falta un dato del cliente, usa un marcador `[ASÍ]` y regístralo como pregunta; no lo inventes.

## Roles

- **Dueño y desarrollador humano:** aprueba alcance, decisiones, presupuesto y entregas; habla con el cliente.
- **Claude — Arquitecto / Tech Lead:** requisitos, arquitectura, ADR, tareas para Codex, revisión de diffs, SEO técnico, accesibilidad y rendimiento.
- **Codex — Ejecutor:** implementa las tareas aprobadas de `docs/tasks/` siguiendo `AGENTS.md`.
- Codex funciona **en local** (extensión de VS Code, desde 2026-10-31): el humano lo ejecuta en la carpeta principal, en una rama por tarea (`git switch -c web/task-NNN-… main`) y **una tarea a la vez**; Claude revisa la rama en local. Claude y Codex **no trabajan a la vez** en la carpeta.

## Reglas no negociables

- **No se programa** hasta que el dueño apruebe el alcance (`docs/REQUIREMENTS.md`) y el stack (ADR-0001).
- Datos del negocio (nombre, dirección, teléfono, horario, servicios, precios, redes, logo) salen de **un solo archivo de contenido**, nunca repartidos en el código.
- Nada de datos personales de clientes: la web no tiene formularios que guarden datos. Las reseñas solo se publican si son reales y con permiso.
- Rendimiento y SEO son requisitos, no extras: presupuesto de `docs/ARCHITECTURE.md` y lista de `docs/SEO.md`.
- Accesibilidad: contraste 4.5:1, controles táctiles ≥ 48 px, texto alternativo en imágenes, animaciones que respetan `prefers-reduced-motion`.
- Dependencias mínimas y justificadas en una ADR. Sin servicios de pago sin aprobación.
- Cuentas (dominio, hosting, Google) a nombre del cliente. Sin secretos en el repositorio.
- No declarar pruebas aprobadas sin ejecutarlas. No hacer merge a `main` sin aprobación. Trabajar en ramas.
- No ampliar el alcance sin autorización: lo nuevo se registra en `docs/ROADMAP.md` como futuro.

## Estado

- 2026-10-29: base documental creada (sin código). Maqueta visual publicada: https://claude.ai/artifact/Hndx8FYZznfbKXcbiQXPWp (web en computadora y celular, más una vista previa del sistema de reservas y del panel, marcada como «siguiente paso»). Pendiente: respuestas del cliente (`docs/QUESTIONS.md`), aprobación del precio para la versión «moderna + SEO» y de ADR-0001.
- Rama `docs/base-documental`: primera rama del repositorio (estaba vacío). **`main` creada desde ella el 2026-10-29** con aprobación del dueño; desde ahora las ramas de trabajo (`web/task-NNN-…`) salen de `main`.
- 2026-10-29: respuestas del cliente. Negocio **Vektra «Hair Studio»**, Mi Perú, dominio `.com` (`vektrahairstudio.com` estaba libre). **Opción A**. Quiere **editar precios y fotos** → ADR-0003 (Pages CMS, propuesta; +6 h, precio por decidir). Tiene logo y muchas fotos; **sin Perfil de Google** (crearlo ya). No le gustan del todo los colores: la maqueta tiene ahora 5 combinaciones (lima por defecto, tal como lo dejó el dueño en el editor). **Plazo comunicado: 7 días** (plan en `ROADMAP.md`). Falta aprobar ADR-0001 y ADR-0003 para empezar a programar.
- 2026-10-29: atiende a **hombres y mujeres**. Maqueta: servicios «Para él / Para ella», 3 paletas unisex nuevas (arena, botella, moka), comparación de 6 paletas y pantalla «Así se mueve la web». La computadora conserva el amarillo que dejó el dueño en el editor.
- 2026-10-29: **ADR-0001 y ADR-0003 aceptadas.** El panel (Pages CMS) lo usa el desarrollador; el cliente pide los cambios. **Precio cerrado: S/ 1,400.** TASK-001 a TASK-009 redactadas en `docs/tasks/`: **se puede programar**. Paleta por defecto en TASK-001: arena (cambia en una línea cuando el cliente elija, P-20).
- 2026-10-31: TASK-002 y TASK-003 aceptadas y en `main`. Logo visto (captura): **VÉKTRA / HAIR STUDIO** blanco sobre negro. **P-20: negro y dorado** (paleta `vektra`, acento `#C9A23A`); maqueta de Claude y copia en `docs/diseno/maqueta/` actualizadas. **TASK-010** (marca) redactada. Faltan logo original, fotos originales con permiso y horario real (P-23 a P-25).
- 2026-10-31: **TASK-010, TASK-004 y TASK-005 aceptadas y en `main`** (en TASK-005, el Arquitecto movió el mapa a `src/assets`). **P-18 respondida:** Av. Ayacucho, Mz. A10, Lote 20, 3.er piso, Mi Perú, Callao (en `negocio.json`). Falta el enlace de Google Maps (P-26): sin él, «Cómo llegar» y el mapa siguen como marcador. Siguen: TASK-009 → 006/007 → 008. Push: el remoto HTTPS no tiene credenciales en esta máquina; usar SSH (`git@github.com:daniel22s/Barberia-web.git`).
- 2026-10-31: **TASK-009 aceptada en local** (`.pages.yml` y guía en `DEPLOYMENT.md`). Decisión del Arquitecto: **precio mínimo S/ 1** en el panel y en Zod, porque Pages CMS 2.1.8 convierte un precio vacío en 0. Criterios 1, 2 y 4 (celular, foto de 4 MB publicada, reversión) **pendientes hasta conectar Pages CMS y Cloudflare (TASK-008)**.
- 2026-10-31: Flujo simplificado: Codex trabaja en la carpeta principal, en una rama por tarea y una tarea a la vez (sin worktrees); Claude revisa la rama en local. **TASK-006 (SEO) aceptada en local**: Lighthouse 100/100/100/100, schema.org sin errores. Antes de publicar faltan el **teléfono real** (el JSON-LD publicaría `51900000000`), el **dominio** (canonical, sitemap y tarjeta de WhatsApp) y la prueba de Google con la URL pública. Sigue: TASK-007.
- 2026-10-31: **TASK-006 en `main`** (push hecho; ramas locales integradas borradas y worktree de TASK-009 retirado). **TASK-007 aceptada en local** con 3 correcciones del Arquitecto (foco visible en botones dorados, parpadeo al aparecer, LCP de la portada): Lighthouse 100×4. Falta prueba en Android real. Sigue: TASK-008 (publicación), bloqueada por teléfono, dominio y cuentas del cliente.
- 2026-10-31: **TASK-007 en `main`.** El dueño dio el **WhatsApp real: +51 995 631 618** (`negocio.json`, también en el JSON-LD). Vista previa provisional para el cliente: https://claude.ai/artifact/5aVW5GkSPUJqCEeYogBgoQ (web compilada con rutas relativas, carpeta `_astro` renombrada a `assets`; se rehace a mano en cada entrega); el hosting definitivo sigue siendo TASK-008.
- 2026-11-01: el dueño decide publicar **provisionalmente en su propia cuenta de Cloudflare Pages** y pasarla luego al cliente (se recrea el proyecto en la cuenta del cliente). `public/_headers` pone `noindex` en `*.pages.dev`. Pasos en `DEPLOYMENT.md`.
- 2026-11-26: solicitud directa del dueño, TASK-012 en `web/task-012-servicios-reales` (parte de la rama TASK-011 actual, sin merge). Nueve servicios/precios reales, categorías por tratamiento, sin duración y nueve imágenes generadas de referencia identificadas. Cliente perdió el logo original: se conserva marca textual. Pendiente revisión del Arquitecto y publicación; resultados en TASK-012.
- 2026-11-26 (continuación TASK-012): horario confirmado Lun–Sáb 10:00–21:00 / Dom 11:00–18:00; tres redes actualizadas, WhatsApp reconfirmado. Video de TikTok entregado incorporado localmente en portada (1.80 MB, reproducción al pulsar), poster real; sin iframe ni descarga inicial de MP4. Ver resultados en TASK-012. Pendientes revisión y publicación.
- 2026-11-26: dueño autoriza integrar TASK-012 a main. Integración fast-forward sin conflictos y `npm run check` correcto, 44/44 pruebas. Configuración Wrangler de activos/vistas previas incluida. Vista previa comprobada en Cloudflare; publicación de main en seguimiento.
- 2026-11-26: TASK-013 solicitada por el dueño para cerrar detalles y hacer commit a main. Galería real con fuentes TikTok/Instagram, imagen de ubicación y Maps nuevo, WhatsApp sin marcador, FAQ confirmadas, sitemap en URL actual de Workers, validación prepublicación, 404 y cabeceras de seguridad con CSP generada. QA 375/1280 y Lighthouse 100×4; ver TASK-013. Dominio propio no comprado; altas de Google y pruebas externas del CMS/dispositivo siguen pendientes.

- 2026-11-27: dueño selecciona paleta microcemento (TASK-015). Fondo gris cálido, texto grafito, acento salvia con contraste accesible, botones de 16 px. Solo paleta/acabados; misma estructura y tipografías. Iconos y tarjeta social leen la paleta activa. Pruebas 44/44 y Lighthouse 100×4.

- 2026-11-28: dueño solicita despliegue definitivo tras compra del dominio e invitación. https://vektrahairstudio.com/ operativo en cuenta del cliente, Worker barberia-web, HTTPS y www→raíz 301 verificados. SITE_URL de compilación configurada en Cloudflare; canonical/sitemap públicos correctos. Check 44/44 y Lighthouse 100×4. Registro local en web/task-008-publicacion, sin merge a main. Search Console/Bing, Analytics y pruebas externas pendientes (TASK-008).
