# Barbería Web

Página web de catálogo de **Vektra Hair Studio** (Mi Perú, Callao): servicios y precios, trabajos, reseñas, ubicación, horario y botón de WhatsApp. Diseño moderno, pensada primero para el celular y para aparecer en las búsquedas locales de Google.

**Estado:** catálogo publicado en https://vektrahairstudio.com/. Consulta el [resumen para revisión y continuidad](docs/ESTADO-DEL-PROYECTO.md) para ver lo entregado, la agenda privada y las ideas pendientes.

**Maqueta visual:** https://claude.ai/artifact/Hndx8FYZznfbKXcbiQXPWp (privada; se comparte desde su menú _Share_).

## Documentos

| Documento                                    | Para qué sirve                                           |
| -------------------------------------------- | -------------------------------------------------------- |
| [CLAUDE.md](CLAUDE.md)                       | Reglas del proyecto y estado para retomar el trabajo     |
| [AGENTS.md](AGENTS.md)                       | Instrucciones para Codex (ejecutor)                      |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | Alcance: qué incluye y qué no, criterios de aceptación   |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Stack propuesto, estructura y presupuesto de rendimiento |
| [docs/SEO.md](docs/SEO.md)                   | Cómo aparecer en Google (y qué no se puede prometer)     |
| [docs/CONTENT.md](docs/CONTENT.md)           | Lista del contenido que entrega el cliente               |
| [docs/COSTS.md](docs/COSTS.md)               | Precio del desarrollo y gastos de funcionamiento         |
| [docs/DEPLOYMENT.md](docs/DEPLOYMENT.md)     | Publicación, dominio y entrega de cuentas                |
| [docs/ROADMAP.md](docs/ROADMAP.md)           | Etapas, entregables y pruebas                            |
| [docs/QUESTIONS.md](docs/QUESTIONS.md)       | Preguntas pendientes para el cliente                     |
| [docs/TOOLS.md](docs/TOOLS.md)               | Herramientas, cuentas y skills recomendados              |
| [docs/DECISIONS/](docs/DECISIONS/)           | Decisiones de arquitectura (ADR)                         |
| [docs/tasks/](docs/tasks/)                   | Tareas para Codex, una por archivo                       |

## Relación con el sistema de reservas (SaaS)

La web recibe solicitudes por WhatsApp. La agenda privada se desarrolló como una aplicación separada y la reserva pública se propone como una fase posterior.

## Desarrollo local

Requiere Node **22.23.4** (`.nvmrc`) y npm. Desde la raíz del repositorio:

```sh
nvm install
nvm use
npm ci
npm run dev
```

`npm run check` ejecuta tipos (`astro check`), lint y compilación estática.
`npm test` ejecuta Vitest. `npm run build` genera `dist/` y `npm run preview`
sirve esa compilación. `npm run format:check` comprueba el formato con Prettier.
Astro 7 inicia preview en segundo plano: `npm run preview -- stop` lo detiene.
En entornos restringidos se puede definir `ASTRO_TELEMETRY_DISABLED=1`.

El contenido reside en `src/content/*.json`, con validación en
`src/content.config.ts`. Las listas usan identificadores `id` estables;
`negocio.json` es un objeto único y se consulta con el ID `principal`.
Las reseñas permanecen vacías hasta disponer de testimonios reales autorizados.
La galería incluye fotos y clips de trabajos reales, además de enlaces a TikTok e Instagram.

`npm run prepublicar` comprueba que el contenido no conserva marcadores ni datos de ejemplo; se ejecuta antes de compilar. El dominio configurado es `vektrahairstudio.com`.

Los tokens están en `src/styles/tema.css`. La paleta activa es `microcemento`
(gris cálido y grafito, acento salvia `#435346`); cambiar el import de paleta cambia todos
los tokens de color. Anton y Manrope se sirven localmente con
`font-display: swap`.

Sitio público definitivo: https://vektrahairstudio.com/ (Cloudflare Workers, cuenta del cliente). Registro de publicación y pendientes: `docs/tasks/TASK-008-publicacion.md`.
