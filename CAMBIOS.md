# URPMP · Versión 3 (sin evaluador)

## Versión 3.21.1 · Asistente con modelos Gemini actuales
**Para actualizar:** vuelve a publicar solo la función **asistente** (la base y `src/` no cambian).
- Google ya no deja usar los modelos Gemini 2.5 a cuentas nuevas (responden 404). El asistente ahora prueba primero
  `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-3.6-flash` y `gemini-3.1-flash-lite`, y deja los 2.5 al final.
- Un 404 de un modelo ya no hace que el aviso diga «error» si los demás solo estaban saturados.

## Versión 3.21 · Buscar por año, mes y convocatoria
**Para actualizar:** corre `supabase/instalar_todo.sql` y reemplaza `src/` (la función **asistente** no cambia).
- **Propuestas y Proyectos** tienen una barra nueva debajo del buscador: **Año · Mes · Convocatoria**.
  - Propuestas se filtran por la fecha en que se **registraron**; Proyectos, por la fecha en que se **crearon** (cuando se aprobó la propuesta).
  - Se combina con los botones de estado y con el buscador (p. ej. «Aprobadas» + 2026 + marzo + «Convocatoria interna 2026-1»).
  - El contador dice el filtro: «3 resultados · marzo de 2026 · convocatoria «Interna 2026-1»».
  - El filtro queda en la dirección (`?year=2026&month=3&call=…`): al volver con «Atrás» o compartir el enlace se abre igual.
- **Convocatoria (opcional)** en la propuesta: se escribe al crearla o corregirla, y el investigador(a) responsable la puede
  corregir en «Editar datos del proyecto». Se sugieren las que ya existen para no escribirla de dos formas.
  Aparece en las tarjetas, en el detalle de la propuesta y en el Resumen del proyecto.
- **Inicio:** cada barra de la gráfica «Últimos 6 meses» abre la lista de propuestas o proyectos de ese mes.
- **Reporte (Coordinación):** si la lista de Proyectos está filtrada, el botón dice «Reporte de esta lista» y el PDF incluye
  solo esos proyectos, con el filtro escrito en la portada. Cada proyecto del PDF muestra su fecha de creación y convocatoria.

### Casos que se cuidaron
| Situación | Qué pasa |
|---|---|
| Se elige mes sin año | El selector de Mes está bloqueado hasta elegir año. Si se quita el año, el mes se borra solo. El servidor responde «Elige primero el año para filtrar por mes.» |
| Año o mes inválidos en la dirección (`?year=abc`, `?month=13`) | La app los ignora y muestra todo. Si llegan al servidor: «Año no válido…» / «Mes no válido…» (422). |
| Año fuera de rango (antes de 2000 o después de 2100) | «Año no válido. Elige un año entre 2000 y 2100.» |
| Ninguna propuesta o proyecto en ese periodo | «No hay propuestas registradas con este filtro (marzo de 2026).» con botón para quitar los filtros. |
| Se estaba en la página 3 y el filtro deja menos resultados | Se regresa a la página 1 (y el servidor nunca devuelve una página vacía si hay datos). |
| Registro a las 23:30 del último día del mes | Cuenta en ese mes: las fechas se cuentan con la hora de Ciudad de México, en el servidor y en la app. |
| Convocatoria escrita distinto («Interna 2026-1», «  interna   2026-1 ») | Se guarda con la forma que ya existía y el filtro no distingue mayúsculas, acentos ni espacios de más. |
| Convocatoria vacía o solo espacios | Se guarda como «Sin convocatoria»; el filtro tiene la opción «Sin convocatoria». |
| Convocatoria de más de 120 caracteres | La caja no deja escribir más; el servidor responde «La convocatoria es demasiado larga (máximo 120 caracteres).» |
| Versión anterior de la app guarda una propuesta (sin el campo) | La convocatoria que ya tenía no se borra. |
| Cada rol ve solo lo suyo | Los años y convocatorias del selector salen solo de lo que esa persona puede ver. |
| Reporte filtrado sin proyectos | El botón se desactiva; si se llama igual, el servidor responde «No hay proyectos con esos filtros (año 2024)…». |
| Más de 200 proyectos en el reporte | Se incluyen los 200 más recientes y el PDF lo avisa. |
| No cargan las sugerencias de convocatoria | El formulario se abre igual, sin sugerencias. |

## Versión 3.20 · Lenguaje incluyente
**Para actualizar:** corre `supabase/instalar_todo.sql`, vuelve a publicar la función **asistente** y reemplaza `src/`.
- Roles y textos con forma incluyente en toda la app, los avisos, los mensajes de error y el asistente:
  **Investigador(a), Coordinador(a), Autor(a), Creador(a)** (Estudiante, Responsable, Integrante y Suplente ya eran neutros).
- Los nombres de rol en Usuarios, Perfil y listas ahora dicen «Investigador(a)» y «Coordinador(a)».
- Los roles ya guardados en los equipos se actualizan solos al correr el script («Investigador(a) responsable», «Autor(a) de la propuesta»).
- El asistente usa formas incluyentes o el nombre de la persona.
- La bienvenida del inicio de sesión dice «¡Qué gusto verte de nuevo!».

## Versión 3.19 · Salir del proyecto sin reasignar
**Para actualizar:** corre `supabase/instalar_todo.sql`, vuelve a publicar la función **asistente** y reemplaza `src/`.
- **Integrantes que salen** (estudiantes o investigadores que no son el responsable): ya no eligen a quién pasan sus
  actividades. Se quedan pendientes con la etiqueta **«Sin responsable»** y llega un aviso al investigador responsable y al
  creador (o su suplente) con la lista de actividades que dejó.
- En la pestaña Actividades aparece el recuadro **«N actividad(es) sin responsable»** con «Asignar a…» y «Cancelar».
  Lo pueden usar el responsable, quien gestiona el plan y el creador (este último aunque le hayan quitado los permisos del
  plan, solo para esas actividades). La persona asignada recibe aviso.
- Al **retirar** a alguien (lo hace el responsable) se sigue eligiendo quién recibe sus actividades.
- Recordatorio de lo que ya traía la 3.18: etiquetas **Responsable** y **Creador(a) / Suplente del creador** en Equipo; solo
  el creador o su suplente pide el cambio de investigador responsable; al rechazar una solicitud no se puede elegir investigador.

## Versión 3.18 · Creador del proyecto y documentos ocultos a estudiantes
**Para actualizar:** corre `supabase/instalar_todo.sql`, vuelve a publicar la función **asistente** y reemplaza `src/`.
- **«Oculto a estudiantes»** (antes «Solo investigadores»): el nombre ahora dice lo que pasa. Esos documentos los ven los
  investigadores del proyecto y Coordinación; los estudiantes no, ni a través del asistente.
- **Creador(a) del proyecto:** quien registró la propuesta. Aparece con la etiqueta ★ Creador(a) en Equipo.
  - Es la **única persona que puede solicitar el cambio de investigador** (el botón ya no aparece a los demás integrantes).
  - **Entra al equipo con permisos del plan de trabajo** (crear, editar y revisar actividades e hitos). El investigador
    responsable se los puede quitar o devolver con «Quitar permisos / Dar permisos».
  - **Salir del proyecto** (nuevo botón en Resumen para cualquier integrante que no sea el responsable): si quien sale es
    el creador, debe elegir a otra persona del equipo como creador(a). Lo mismo si el responsable lo retira del equipo.
    La nueva persona recibe aviso y los permisos del plan.
  - Si se elimina la cuenta del creador, queda como creador(a) otra persona del equipo o, si no hay, el responsable.
- **El investigador responsable también puede salir del equipo**, con aprobación de Coordinación: en «Salir del proyecto»
  propone a otro investigador (del equipo o que no haya estado) y explica el motivo. Coordinación recibe el aviso y,
  al resolver, aprueba con el investigador propuesto o elige a otro, o rechaza (el responsable sigue igual).
  Al aprobarse: el nuevo responsable entra al equipo, recibe las actividades pendientes del anterior y, si el anterior
  había creado el proyecto, también queda como creador(a). El anterior deja el equipo y recibe aviso.
- **Suplente del creador:** cuando quien creó el proyecto sale, él mismo elige a su suplente, que queda con los mismos
  derechos (permisos del plan y ser la única persona que solicita el cambio de investigador responsable). El investigador
  responsable ya no puede retirar del equipo al creador ni a su suplente.
- **Etiquetas en Equipo:** «Responsable», y «Creador(a)» o «Suplente del creador».
- **Decisiones que bloquean campos:** al resolver una solicitud, si eliges «Rechazar» se bloquea la lista para escoger al
  nuevo investigador (solo se activa con «Aprobar»), y no se manda nada de ese campo.
- Se usa el mismo nombre en toda la app: «cambio de investigador responsable».
- Los proyectos que ya existían toman como creador(a) al autor de su propuesta; sus permisos no se cambian.

## Versión 3.17 · Eventos en el calendario
**Para actualizar:** corre `supabase/instalar_todo.sql`, vuelve a publicar la función **asistente** y reemplaza `src/`.
- **Nuevo evento** (botón en Calendario, solo Coordinación e investigadores): nombre, fecha, hora opcional (vacía = todo el día),
  lugar o enlace y «¿De qué se trata?». Se elige si es **para todos** o **solo para el equipo de un proyecto** (un investigador solo
  puede ligarlo a sus propios proyectos en curso). No se puede poner en una fecha u hora que ya pasó.
- Se ve en el calendario de todos con una estrella ★ en color ámbar (borde del color del proyecto si es de un proyecto), en el panel
  del día con todos sus datos y en «Próximos eventos». También hay «Agregar evento este día».
- **Avisos a todos:** al crearlo, 3 días antes, un día antes, el mismo día y una hora antes (si tiene hora). Si cambian la fecha o la
  hora se avisa otra vez, y si lo eliminan se avisa que se canceló.
- Solo quien lo creó o Coordinación lo editan o eliminan. Si se elimina un proyecto, se borran sus eventos.
- El asistente conoce los eventos de los próximos 90 días (por ejemplo «¿cuándo es el congreso?»).

## Versión 3.16
**Para actualizar:** corre `supabase/instalar_todo.sql`, vuelve a publicar la función **asistente** (nuevo `index.ts`) y reemplaza `src/`.
- **Actividades canceladas ocultas:** en la pestaña Actividades del proyecto ya no aparecen dentro de los hitos. Al final hay un botón
  «Mostrar actividades canceladas (n)» que las despliega (con su hito) y «Ocultar» para esconderlas otra vez.
- **Documentos «Solo investigadores» y la IA:** si un estudiante pregunta por algo que está en un documento oculto, el asistente le avisa
  que esa información la marcó como «Solo investigadores» su investigador responsable y que se la pida a él. Nunca le da el título ni el
  contenido del documento (tampoco en el modo sin IA). Si pregunta en general por los documentos, le dice cuántos están ocultos.
- **Chat de la IA por cuenta:** al cerrar sesión o entrar con otra cuenta en el mismo navegador, se limpia el chat en pantalla; una
  respuesta que llegue tarde ya no se muestra ni se guarda en el historial de la otra cuenta.
- **Tarjetas de propuestas en color:** toda la tarjeta toma el color de su estado: verde aprobada, amarillo en revisión, azul cambios
  solicitados, rojo rechazada y gris cancelada (la etiqueta «Cancelada» ahora es gris para distinguirla de «Rechazada»).

## Versión 3.15.1 · Asistente cuando Gemini está saturado
Solo cambia `supabase/functions/asistente/index.ts` (no hay que correr SQL ni volver a publicar la app).
- Si Google responde «503 high demand», el asistente ya no se rinde al primer intento: prueba los 4 modelos de Gemini,
  espera unos segundos y hace hasta dos vueltas más (máximo ~30 s).
- Si aun así no hay respuesta, el aviso ahora dice en español que Gemini está saturado y que se intente en unos minutos.
- **Nuevo (opcional):** secreto `AI_FALLBACK_KEY` con una segunda clave de IA, p. ej. una clave gratuita de Groq (`gsk_…`,
  console.groq.com → API Keys). Si Gemini está saturado, responde con esa. `AI_FALLBACK_MODEL` permite fijar su modelo.
- Para aplicar: Supabase → Edge Functions → asistente → reemplaza el código por el nuevo `index.ts` → Deploy.

## Cómo actualizar
1. Supabase → SQL Editor → pega **todo** `supabase/instalar_todo.sql` → Run. No borra datos y convierte lo que ya existe.
2. Reemplaza la carpeta `src/` y publica como siempre.

> Las cuentas que eran **evaluador** quedan como **investigador inactivo**. Coordinación decide si las reactiva (Usuarios → Editar).

## Flujo nuevo

**Propuesta**
Estudiante registra → Investigador responsable revisa → Coordinación decide → **se crea el proyecto**.
(Si la registra un investigador, va directo a Coordinación.)

En cada revisión hay 3 opciones: Aprobar · Solicitar cambios · Rechazar.
Con "Cambios solicitados" el autor **corrige y reenvía en un solo paso** y la propuesta regresa a quien pidió los cambios.

**Proyecto** (todo se hace desde su detalle: Resumen, Equipo, Actividades, Hitos, Documentos, Historial)
En proceso → Solicitar cierre → Coordinación aprueba (**Completado**) o pide cambios (**En cambios**, se corrige y se vuelve a solicitar).

**Actividad**
Pendiente → Entregar → En revisión → Aceptar (**Completada**) o Pedir cambios (**Cambios solicitados**) → Entregar…

## Colores de estado (iguales en toda la app)
| Color | Significa | Ejemplos |
|---|---|---|
| Amarillo | En proceso | Proyecto en proceso, cierre solicitado, propuesta en revisión, actividad pendiente / en revisión |
| Azul | En cambios | Proyecto en cambios, propuesta o actividad con cambios solicitados |
| Verde | Completado | Proyecto completado, propuesta aprobada, actividad completada, hito alcanzado |
| Rojo | Cancelado | Proyecto o propuesta cancelados, propuesta rechazada, actividad cancelada |

## Qué se quitó (caminos de más)
- Rol **Evaluador**, sección **Evaluaciones** y "Asignar evaluador".
- "Guardar correcciones" + "Reenviar" → ahora es un solo botón **Corregir y reenviar**.
- "Archivar / desarchivar" → ahora es **Cancelar / Reactivar**.
- "Comenzar actividad" (paso sin valor) y "Reasignar actividad" (ya está en Editar).
- "Marcar hito como alcanzado": el hito se alcanza **solo** al completarse sus actividades.
- Secciones sueltas **Participantes, Actividades, Hitos, Documentos, Seguimiento, Reportes y Cierre**: ahora son pestañas y botones dentro del proyecto.
- "Bloquear documento": ahora solo quien lo subió o el responsable lo pueden eliminar.
- En Usuarios, "Editar datos", "Cambiar rol" y "Cambiar estado" → un solo **Editar**.
- "Accesos rápidos" del inicio (repetía el menú) → el inicio muestra **lo que tienes que hacer**.

## Errores humanos cubiertos
| Situación | Qué hace el sistema |
|---|---|
| Cancelar un proyecto | Solo Coordinación, desde el proyecto, con motivo obligatorio. Queda en solo lectura y se puede **reabrir**. |
| Cerrar un proyecto por error | Coordinación lo **reabre**. |
| Solicitar cierre con trabajo pendiente | Se bloquea y lleva a la pestaña Actividades. |
| Retirar a un integrante | Confirmación; sus actividades abiertas pasan a quien elijas (por defecto, el responsable). Se puede **reincorporar**. |
| Retirar al investigador responsable | Bloqueado: primero Coordinación cambia el responsable (el anterior sigue en el equipo). |
| Desactivar o cambiar de rol a alguien con trabajo | Bloqueado con un mensaje que dice exactamente qué pasar a otra persona. |
| Cancelar una propuesta por error | **Reactivar** la regresa al mismo punto. |
| El estudiante eligió mal al investigador | Lo corrige al "Corregir y reenviar"; el nuevo investigador la revisa. |
| Aceptar una actividad por error | **Reabrir (pedir cambios)**. |
| Actividad creada por error | **Cancelar actividad** (deja de contar en el avance). |
| Evidencia equivocada | Quien la adjuntó la puede **quitar** mientras no se acepte. |
| Entregar sin evidencias | Aviso antes de confirmar. |
| Fecha límite en el pasado / término antes del inicio | Se rechaza. |
| Agregar dos veces a la misma persona / usuario o correo repetido | Se rechaza con mensaje claro. |
| Contraseña mal escrita | Botón de **ojo** para verla, y aviso en vivo de si cumple las reglas. |
| Archivo de más de 5 MB | Se avisa al elegirlo, antes de subir. |
| Cerrar el formulario sin querer | Ya no se cierra al hacer clic fuera; solo con "Volver" o ×. |
| Acciones irreversibles | Diálogo rojo que explica qué pasará y, cuando aplica, pide motivo. |

## Asistente de IA (ChatGPT o Gemini)
- La app ahora sí llama a la función `asistente` (antes siempre respondía en modo local, sin IA). Si la función no está publicada o falla, responde con el modo local.
- Responde tres tipos de preguntas:
  1. **Tus proyectos y documentos**: solo con lo que tu rol puede ver, citando la fuente ([1], [P3]).
  2. **Cómo usar la plataforma**: trae una guía del flujo v3 (cancelar, retirar integrantes, cierre, etc.).
  3. **Dudas generales** (metodología, objetivos, APA, estadística, conceptos): con conocimiento general, marcado con una nota. Nunca inventa datos de tus proyectos.
- Recuerda la conversación (últimos 6 mensajes).

### Cambiar a ChatGPT
1. En https://platform.openai.com → API keys → crea una clave (`sk-…`). La API se paga aparte de ChatGPT Plus: agrega saldo en Billing.
2. Supabase → Edge Functions → Secrets:
   - `AI_API_KEY` = tu clave `sk-…` (reemplaza la de Gemini).
   - Si existe `AI_PROVIDER=gemini`, bórralo o ponlo en `openai`.
   - Opcional: `AI_MODEL` (por defecto prueba `gpt-5-mini`, luego `gpt-4.1-mini` y `gpt-4o-mini`).
   - Opcional: `AI_GENERAL=no` si quieres que solo responda sobre la plataforma.
3. Vuelve a publicar la función: `supabase functions deploy asistente --no-verify-jwt` (o pega `supabase/functions/asistente/index.ts` en el editor de la función y Deploy).
4. Publica la app.

### Gemini (configuración actual)
- Funciona con las claves nuevas de Google AI Studio (`AQ.…`) y con las antiguas (`AIza…`). Se usa la API nativa de Gemini, porque las claves `AQ.` no funcionan en la ruta compatible con OpenAI.
- Solo necesitas el secreto `AI_API_KEY` con tu clave. Modelos que prueba en orden: `gemini-2.5-flash`, `gemini-flash-latest`, `gemini-2.5-flash-lite` (o fija uno con `AI_MODEL`).

## Versión 3.10: chat, perfil y contraseñas
- **Asistente:** el chat tiene altura fija (solo se desplazan los mensajes), sin el selector de "Preguntar/Resumir…", con botón para adjuntar archivos (PDF, Word, Excel, imagen o texto, hasta 5 MB), historial de chats oculto que se abre con "☰ Historial", "Nuevo chat" y eliminar chat con confirmación. Al recargar se recupera el chat del día. Tus mensajes van en verde oscuro y los de la IA en blanco. El texto entre «» se muestra en ***negrita y cursiva*** y sin los símbolos.
- **Mi perfil:** foto, nombre, correo y "Cambiar mi contraseña". Se entra desde el menú o tocando tu nombre arriba a la derecha.
- **Contraseña temporal:** la que pone Coordinación al crear la cuenta o al restablecerla obliga a crear una propia al entrar.
- **¿Olvidaste tu contraseña?:** en el acceso; llega un código de 6 números al correo de la cuenta (vence en 15 minutos).

### Configurar el correo de recuperación (Brevo, gratis 300 correos al día)
1. Crea una cuenta en https://www.brevo.com
2. **Senders, Domains & Dedicated IPs → Senders → Add a sender**: agrega tu correo (por ejemplo tu Gmail) y confírmalo desde el correo que te llega.
3. **SMTP & API → API Keys → Generate a new API key** y cópiala.
4. Supabase → Edge Functions → Secrets, agrega:
   - `BREVO_API_KEY` = la clave de Brevo
   - `MAIL_FROM` = el correo que verificaste en el paso 2
   - `MAIL_FROM_NAME` (opcional) = Research University
5. Vuelve a publicar la función `asistente` con el `index.ts` nuevo.

## Versión 3.11
- **Inicio con gráficas:** donas de proyectos, propuestas y actividades por estado; avance de cada proyecto en curso; propuestas y proyectos de los últimos 6 meses; mis actividades, entregas por revisar y próximas fechas.
- **Buscadores en vivo:** las propuestas se filtran mientras escribes (también proyectos, usuarios, y actividades/documentos dentro del proyecto).
- **Listas con desplazamiento:** las listas largas quedan dentro de su cuadro.
- **Campanita de notificaciones** junto a tu nombre: revisiones, entregas, tareas asignadas, fechas límite (avisa 2 días antes y si se retrasa), cierres, cambios de investigador, documentos nuevos.
- **Coordinación como investigadora:** puede registrar propuestas (con justificación obligatoria) que se vuelven proyecto al instante, y ser investigadora responsable. Solo administra sus propios proyectos; en los demás sigue supervisando.
- **Coordinación cambia al investigador responsable** de propuestas (y de proyectos, como antes).
- **Solicitud de cambio de investigador:** el estudiante la pide con un motivo desde su propuesta o proyecto; Coordinación la aprueba (eligiendo al nuevo) o la rechaza.
- **Archivo opcional en propuestas** al crearlas o corregirlas; al aprobarse pasa a Documentos del proyecto.
- **Eliminar usuarios definitivamente** (con confirmación escribiendo ELIMINAR). Si la persona tenía historial, queda como «Usuario eliminado».
- **Cancelar propuesta** ahora es un botón visible en el detalle de la propuesta.

## Versión 3.12
- Íconos en el menú, botones, pestañas, tarjetas, buscadores, notificaciones y diálogos.
- Los textos entre «» se muestran en ***negrita y cursiva*** en toda la app (avisos, diálogos, historial, notificaciones).
- Las cajas de texto muestran un ejemplo gris que desaparece al escribir.
- Eliminar usuario ya no repite el nombre cuando el usuario y el nombre son iguales.
- "¿Olvidaste tu contraseña?" pide el correo completo y lo valida.

## Versión 3.13

- **Cancelar propuesta**: ahora es una tarjeta roja clara al final del detalle, con el aviso de qué pasará. Se puede cancelar aunque ya esté **aprobada** (por el autor o Coordinación): en ese caso también se cancela su proyecto. Reactivarla reabre el proyecto. Un proyecto ya completado no se puede cancelar.
- **Reporte en PDF**: el reporte del proyecto y el general se descargan como PDF con portada, tablas, colores de estado y número de página.
- **Actividades con archivo**: al crear o editar una actividad se puede adjuntar material de apoyo opcional (guía, formato, etc.), que se descarga desde el detalle de la actividad.
- **Hitos y actividades juntos**: la pestaña «Hitos» desaparece; «Actividades» muestra el **Plan de trabajo**, cada hito con su barra de avance y sus actividades, y al final las que no tienen hito. Cada actividad elige su hito al crearla, o se agrega con el botón «Actividad» dentro del hito.
- Requiere ejecutar `supabase/instalar_todo.sql`.

## Versión 3.14

- **Recuperar contraseña**: se pide el correo registrado. Si no hay cuenta con ese correo, la app lo dice claramente. El correo trae el **usuario** además del código, y al terminar la app muestra tu usuario y lo deja escrito para entrar.
- **Contraseña temporal automática**: al crear un usuario (o asignarle una contraseña nueva) se genera sola, tipo `Ana4821`. Aparece una ventana con el usuario y la contraseña y el botón **Copiar usuario y contraseña** para mandárselos a la persona.
- **Vista previa de archivos**: al elegir un archivo se ve la imagen, el PDF, el texto (también Word y Excel) o una tarjeta con el tipo; se puede quitar antes de guardar. En el chat, las imágenes adjuntas muestran miniatura.
- **Miniaturas y visor con formato**: en Documentos (y sus versiones), Evidencias, Material de apoyo, el archivo de la propuesta y Fuentes institucionales cada archivo muestra su miniatura (la foto, la primera página del PDF o del Word, la primera diapositiva o el inicio de la hoja de Excel). Con **Ver** se abre con su formato: Word con títulos, negritas, colores, viñetas, tablas e imágenes; Excel con sus hojas, colores, celdas combinadas y formatos de número y fecha; PowerPoint con sus diapositivas; PDF página por página. Tiene zoom y botón para descargar. Al subir un archivo también se ve así antes de guardarlo. (Usa pdf.js, incluido en `src/assets/pdfjs`.)
- **Viñetas en Objetivos**: escribir `* ` al inicio de una línea la convierte en `• `; Enter continúa la lista y Enter en una viñeta vacía la termina.
- **Editar propuesta antes de que la revisen**: el autor puede corregirla mientras sigue en revisión.
- **Aprobación más simple**: la propuesta de un estudiante solo la aprueba su investigador (se crea el proyecto en ese momento). La de un investigador la aprueba Coordinación. La de Coordinación se aprueba sola.
- **Cambio de investigador**: mientras sea propuesta, el estudiante lo cambia directamente. En un proyecto, quien pide el cambio **elige al nuevo investigador**; Coordinación ve «X quiere cambiar a A por B» y solo aprueba o rechaza.
- **Solicitudes que ya no aplican se cierran solas** (proyecto o propuesta cancelada, responsable ya cambiado, etc.); ya no aparecen en Inicio ni dejan llenar datos en balde.
- **Permisos para integrantes**: en Equipo, el investigador responsable puede **Dar permisos** a un estudiante para crear, editar y revisar actividades e hitos (nadie revisa su propia entrega).
- Las ventanas de cancelar o eliminar ya no se ven amontonadas: título, aviso, motivo y botones quedan en orden.
- **Fechas de actividades**: la fecha límite no puede ser anterior al día en que se creó la actividad (al crearla: hoy), ni en la app ni en el servidor. La fecha meta de un hito no puede ser antes del inicio del proyecto.
- **Mover actividades a un hito**: en el Plan de trabajo se arrastra una actividad sobre un hito (o a «Sin hito»). Desde cada hito también está **Agregar sin hito**, para elegir una o varias actividades que no tienen hito.
- **Fechas del proyecto**: inicia el día en que se aprobó la propuesta (ya no se edita; los proyectos existentes se ajustan solos). El **término estimado** es opcional y se puede cambiar; el **término real** se marca solo al completarse o cancelarse el proyecto (y se borra si se reabre).
- **Eliminar usuarios sin bloqueos**: si la cuenta tiene trabajo pendiente, la app lo muestra y lo traspasa en lugar de impedirlo. Sus proyectos en curso y las propuestas que tenía por revisar pasan al investigador que elijas en la misma ventana. Sus actividades sin terminar pasan al responsable de cada proyecto. Sus propias propuestas en trámite se cancelan y sus solicitudes pendientes se cierran.
- **Eliminar por completo**: Coordinación puede eliminar un proyecto (con su propuesta, actividades, hitos, documentos, evidencias e historial) desde su Resumen. El autor puede eliminar su propia propuesta mientras no sea proyecto; Coordinación puede eliminar cualquiera. Se confirma escribiendo ELIMINAR, se avisa a las personas afectadas y queda un registro interno de qué se eliminó, quién y cuándo.
- **Limpieza de la base**: se borran las tablas y columnas que dejó la versión 2 y ya no usa nada (evaluaciones, asignaciones de evaluador, revisiones viejas, «archivar» y documentos bloqueados). Las propuestas archivadas se convierten antes a «Cancelada». Además se limpian solas las sesiones vencidas, los códigos de recuperación viejos y los avisos leídos hace más de 6 meses.
- Corrección: eliminar propuestas o proyectos antiguos (de la versión 2) daba «El registro está relacionado con otro…» por las tablas viejas de evaluaciones; ahora se limpian también.
- Corrección: una instalación desde cero de `instalar_todo.sql` ya no falla por el ajuste de fechas de proyectos.
- Los buscadores ya no dicen «(se actualiza mientras escribes)».
- Corrección: la recuperación de contraseña ahora sí muestra en pantalla «No hay ninguna cuenta registrada con ese correo» (y los demás avisos de error).
- Requiere ejecutar `supabase/instalar_todo.sql` y publicar de nuevo la función `asistente`.

## Versión 3.15

- **Varios archivos a la vez**: en Documentos, Evidencias y Material de apoyo se pueden elegir (o arrastrar) varios archivos juntos. Cada uno se sube por separado con su propio título y se ve el avance («Subiendo 2 de 5…»).
- **Título automático**: el título se llena solo con el nombre del archivo (sin la extensión) y se puede editar.
- **Fechas estimadas y opcionales**: las actividades y los hitos pueden no tener fecha. Si la tienen, es aproximada: se avisa 3 días antes y el mismo día, y hay 3 días de tolerancia antes de marcarla como «Retrasada» (antes de eso dice «Fecha pasada»).
- **El hito se aplaza solo**: su fecha es la más lejana entre su meta y sus actividades. Si alguna actividad termina después, el hito se recorre, se marca «se aplazó (meta original …)» y se avisa a quien gestiona el plan.
- **Calendario**: sección nueva en el menú, con el mes en grande y las actividades y hitos de cada proyecto en su color. Las completadas salen tachadas, las retrasadas en rojo y las que están en revisión punteadas. Se puede ver «Mis actividades» o todo el equipo, ocultar proyectos, ver lo de cada día y las actividades sin fecha. En celular se muestran puntos de color.
- **Color por proyecto**: se elige con el círculo junto al título del proyecto (10 colores o uno personalizado). Tiñe el encabezado, las pestañas, los hitos y las barras del proyecto y de sus actividades. También aparece en la lista de proyectos, en Inicio y en el calendario.
- Requiere ejecutar `supabase/instalar_todo.sql`.

