# VÉKTRA Hair Studio — Estado del proyecto y próximos pasos

Documento de contexto para revisar el trabajo y continuar el proyecto. VÉKTRA es un salón unisex en Mi Perú, Callao. Su objetivo inmediato es recibir solicitudes de cita claras por WhatsApp. La agenda privada es la base de una futura reserva en línea.

## Web pública — publicada

[vektrahairstudio.com](https://vektrahairstudio.com/) se sirve desde Cloudflare Workers en la cuenta del cliente. El código del catálogo vive en este repositorio. Usa Astro, TypeScript y Tailwind, con contenido en JSON validado por el esquema de Astro.

- **Catálogo y marca.** Identidad VÉKTRA, diseño móvil, nueve servicios, precios, ubicación, horarios y redes. BASIC figura desde S/ 30 y VIP desde S/ 45. Face Care es limpieza facial y VÉKTRA FACE CARE combina corte y limpieza.
- **Solicitud de cita.** «Pedir este» marca el servicio y desplaza al selector. Se pueden combinar servicios, revisar el total estimado y elegir día o turno opcionales. WhatsApp recibe el detalle y el importe, con «desde» cuando hay un precio variable. El equipo confirma la disponibilidad.
- **Material visual.** Fotos reales identificadas como tales, imágenes de referencia etiquetadas y clips en «Resultados reales». Los videos de Ondulación y del acabado en cabello corto se convirtieron de HDR a SDR y se regeneraron sus miniaturas para mantener la tonalidad. Los clips de la galería cargan al reproducir.
- **Portada.** El video arranca en silencio y ofrece un control para activar el audio. Hay una imagen de respaldo visible mientras carga el video o si falla. La ficha de la última corrección documenta que el respaldo se verificó en producción y que la reproducción audiovisual de esa revisión quedó pendiente de confirmar en el dispositivo del usuario. [Portada y verificación](tasks/TASK-024-portada-video.md)
- **SEO.** Dominio propio, URL canónica, sitemap, robots y datos estructurados. Queda por confirmar el estado de indexación y del Perfil de Empresa de Google.

El flujo de revisión probado usa una rama de beta en Cloudflare, verificación en móvil y escritorio, y autorización antes de incorporar cambios a `main`. Para cambios de código, se ejecuta `npm run check` con la versión de Node que indica `.nvmrc`. Las tareas de la web documentan las comprobaciones y limitaciones de cada entrega. [Historial de tareas](tasks/)

## Agenda privada — implementada, pendiente de publicar y probar con el dueño

Es una aplicación separada, desarrollada con Vite, JavaScript y el cliente de Supabase. Hoy VÉKTRA tiene un profesional, el dueño. El modelo permite agregar más barberos con turnos y disponibilidad propios.

| Área | Estado comprobado |
| --- | --- |
| Panel interno | Vistas diaria y semanal, alta de profesionales y turnos, registro, reprogramación y cancelación de citas, bloqueos y consulta de huecos. Probado en navegador móvil y escritorio con datos ficticios. |
| Disponibilidad | Los turnos se expresan en hora de Lima. El panel resta citas y bloqueos de los turnos semanales. El dueño puede registrar manualmente una excepción fuera de turno. |
| Integridad | Postgres rechaza cruces entre citas y bloqueos confirmados para el mismo barbero. Admite citas simultáneas de barberos distintos. Cancelar libera el intervalo. |
| Datos y acceso | Migraciones aplicadas en el Supabase del dueño. Hay cuatro tablas con seguridad por fila. La API rechazó una consulta anónima a citas. El rol del dueño quedó habilitado y se probó el registro y la lectura con una transacción revertida. |
| Despliegue | Se compiló un ZIP para carga directa en Cloudflare. La dirección prevista es `reservas.vektrahairstudio.com`. En esta revisión no se pudo confirmar que el subdominio esté activo. Falta verificar que el dueño inicie sesión en el panel y que una cita de prueba persista después de recargar. |
| Código fuente | La agenda se trabajó en un checkout local independiente. Su código no está incluido en este repositorio y no se encontró un repositorio remoto confirmado para compartirlo. |

Si se tiene acceso al checkout de la agenda, revisar `src/app.js` para la interfaz, `src/datos.js` para Supabase, `src/horarios.js` para disponibilidad y `supabase/migrations/` para el esquema y las reglas de seguridad. La vista de demostración con `?demo` existe solo en desarrollo. La compilación real usa la URL y la clave publicable de Supabase como variables de entorno.

## Prioridades e ideas

1. **Cerrar la prueba de la agenda interna.** Confirmar el despliegue en la cuenta del cliente, probar el acceso del dueño y comprobar altas, cambios, cancelación, bloqueos y persistencia desde su celular. Revisar permisos y copias de seguridad antes de usar citas reales.
2. **Piloto de reservas en línea.** Elegir con el dueño un servicio frecuente y definir su duración y los horarios ofrecidos. La reserva pública debe usar la misma agenda que las citas de WhatsApp y del local. Diseñar una API que entregue disponibilidad sin exponer citas privadas y que revalide el horario al confirmar. Probar solicitudes simultáneas y reintentos antes de abrir el piloto.
3. **Ampliación según el uso.** Incorporar más servicios y profesionales, disponibilidad por profesional, reprogramación y recordatorios. Revisar costos de mensajería, alojamiento y base de datos antes de contratar servicios. Los adelantos en línea son una idea opcional que requiere acordar reglas de pago y cancelación.
4. **Descubrimiento local.** Confirmar o reclamar la ficha de Google Maps, mantener nombre, dirección y horarios coherentes y verificar el sitio en Search Console. Pedir reseñas a clientes reales cuando la ficha esté activa.
5. **Portafolio del desarrollador.** Idea pendiente: un reel que muestre la web actual, el flujo «Pedir este» hasta el borrador de WhatsApp y el crédito profesional del desarrollador. Ya se produjeron versiones de un reel promocional para el salón. El reel de portafolio requiere una grabación actual y el nombre o marca con que se firmará.

## Puntos para la revisión técnica

- Contrastar este documento con [la arquitectura de la web](ARCHITECTURE.md), [el historial de tareas](tasks/) y las migraciones de la agenda cuando su código esté disponible.
- Revisar la separación entre disponibilidad pública y datos privados, el cálculo de huecos en hora de Lima y la garantía de integridad bajo concurrencia.
- Identificar qué funciones requieren aprobación del dueño, como la duración del servicio piloto y qué información se solicitará al cliente. Tratar estas ideas como propuestas hasta que se aprueben.
