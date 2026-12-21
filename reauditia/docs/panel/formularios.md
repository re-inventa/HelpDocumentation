# Formularios

Un formulario define qué comprobaciones se aplican a los ficheros y cómo se presentan sus resultados.

## Abrir un formulario

1. Despliega **Formularios** en el menú lateral.
2. Utiliza el buscador si la lista es larga.
3. Selecciona el formulario adecuado.

## Cargar ficheros manualmente

Esta sección describe la carga que inicia el procesamiento de los ficheros.
Para escuchar y responder tú mismo una grabación, consulta
[Auditoría manual de grabaciones](#auditoria-manual-de-grabaciones).

1. Comprueba que estás en el formulario correcto.
2. Completa los metadatos que haya configurado el administrador. Un campo bloqueado solo admite sus valores disponibles; uno abierto permite escribir otro valor.
3. Selecciona o arrastra los ficheros admitidos. Puedes preparar cargas separadas con distintos metadatos para comparar después sus resultados.
4. Comprueba la lista y el número de ficheros que se van a procesar.
5. Pulsa **Subir ficheros**.
6. Abre **Tareas Background > Estado de los Ficheros** para seguir el procesamiento.

No cierres la ventana mientras la propia pantalla indique que la carga local sigue en curso. Una carga aceptada todavía puede necesitar procesamiento posterior.

## Formularios compartidos

El propietario conserva su acceso al formulario. Un Administrador de su
organización o un Superadmin puede pulsar el lápiz junto a **Supervisores
autorizados**. En la ventana, selecciona los Supervisores de la misma
organización y pulsa **Guardar** abajo a la derecha. Pulsa **Esc** o
**Cancelar** para cerrar y descartar la selección pendiente.

Los Supervisores asignados pueden abrir el formulario, cargar ficheros, trabajar
en las auditorías manuales y consultar resultados, fichas y exportaciones.
Compartir no concede permisos para administrar o borrar el formulario, ni cambia
su propietario o las atribuciones de los resultados anteriores.

## Activar evidencias con marca temporal

Si puedes editar el formulario de audio, abre el bloque **Prompts** y usa el
interruptor **Activar edición de prompts**. Marca **Obtener evidencias con
marca temporal** en los ítems que quieras verificar después en la grabación.

Si el ajuste se aplica conjuntamente a varios ítems, se abre una ventana con
los nombres afectados. Pulsa **Activar para los N** (el botón indica el número
de ítems) para confirmar o **Cancelar** para salir. Si un ítem del grupo no es
compatible, la ventana indica el motivo. Para retirar el ajuste conjunto,
desmarca la casilla y confirma con **Desactivar para los N**.

El ajuste se guarda para ese formulario y se aplica a los siguientes
procesamientos automáticos. Si el mismo ítem aparece en otro formulario, se
configura de forma independiente. Para ver las citas y copiar sus intervalos,
consulta [Evidencias con marca temporal](informes.md#evidencias-con-marca-temporal).

## Auditoría manual de grabaciones

### Subir un audio para auditar

1. Accede como Supervisor y abre un formulario de audio al que tengas acceso.
2. En la sección **Subir ficheros**, situada después de los ítems del formulario,
   consulta **Tipo de auditoría**. Si aparecen ambas opciones, **Automática**
   está seleccionada inicialmente: marca **Manual**. Si el formulario muestra
   solo **Manual**, ya estará seleccionada.
3. Arrastra las grabaciones nuevas a la zona de carga o pulsa en ella para
   seleccionarlas desde tu equipo. Completa los metadatos del formulario, si
   están configurados, y pulsa el botón de subida para auditoría manual.
4. Sigue el progreso de cada fichero. La bandeja está visible mientras la
   modalidad **Manual** está seleccionada, también si es la única disponible.
   Cuando se confirme la disponibilidad, podrás abrir la grabación desde su fila.

La modalidad se fija para esa carga. Los resultados anteriores no se convierten
en auditorías manuales al cambiar el selector.

**Automática** y **Manual** son modalidades de cada carga en un formulario de
audio; no son tipos distintos de formulario ni requieren preguntas distintas.
Según la configuración del formulario, puede aparecer solo **Automática**, solo
**Manual** o ambas opciones. Cuando aparece una sola, queda seleccionada al
abrir el formulario. Sin una modalidad configurada se muestran ambas y se inicia
en **Automática**. Este ajuste no convierte ni elimina las auditorías anteriores.
En **Automática** se oculta la bandeja manual y se muestran los controles de
**Modo de carga**, para subir archivos por separado o unirlos en un único audio.

La opción Manual solo está disponible cuando todos los ítems activos son Sí/No
o tienen una lista de respuestas válida. Si hay ítems incompatibles, la pantalla
los identifica para que la administración revise el formulario. Las preguntas y
opciones de cada grabación se conservan tal como estaban al subirla.

La auditoría manual no exige saldo ni consume cuotas de procesamiento. No inicia
transcripción ni evaluación automática, ni activa sus notificaciones de resultados.

### Guardar y retomar un borrador

1. Selecciona **Manual**, si el formulario ofrece ambas modalidades, para consultar
   pendientes, borradores y caducadas. Si solo muestra **Manual**, su bandeja ya
   aparece al abrir el formulario. La bandeja tiene las columnas **Nombre**,
   **Estado** y **Acción**. Revisa la fecha límite
   y el estado: borrador, ocupado o confirmando subida, entre otros.
2. Pulsa **Auditar** en la fila de una grabación disponible. Se abre una ventana
   con el reproductor y todas las preguntas. El botón no está disponible mientras
   se confirma la subida, si otra ventana la ocupa o si ha finalizado o caducado.
3. Escucha el audio y selecciona las respuestas disponibles. **No aplica** solo
   se puede elegir si está incluido en la lista de ese ítem.
4. Cada respuesta se guarda automáticamente en el mismo borrador, aunque queden
   preguntas sin responder. Los cambios posteriores actualizan ese borrador.
   Elegir **Sin responder** elimina la respuesta guardada de ese ítem.
5. Comprueba el indicador **Guardando**, **Guardado** o el aviso de error. Si falla
   la conexión, usa **Reintentar**; un error no significa que el cambio se haya
   guardado. El indicador es un estado, no un botón. No hay botón **Guardar
   borrador**.
6. Para salir, pulsa **Salir** o la tecla **Esc**. La ventana espera a confirmar los cambios pendientes;
   si falla el guardado, permanece abierta para que puedas reintentarlo.

Las respuestas confirmadas como **Guardado** se conservan al cerrar y otro
Supervisor autorizado puede retomarlas cuando la grabación quede libre. Cerrar
el navegador con cambios pendientes puede perder esos últimos cambios. Mantener
abierta la ventana renueva temporalmente la ocupación; esa renovación no guarda
respuestas ni amplía el plazo de la auditoría.

Solo una ventana puede editar una grabación a la vez, incluso si las dos
pertenecen al mismo usuario. Si pierdes la conexión o se cierra la ventana sin
liberar la ocupación, espera a que caduque y vuelve a abrirla. Ante un aviso de
conflicto, consulta de nuevo el estado antes de seguir respondiendo.

### Agrupar las preguntas por informe

Si tienes acceso a algún informe del formulario, puedes elegirlo en
**Agrupar por informe**, junto al reproductor. Las preguntas se organizan por
las categorías y subcategorías de ese informe. Pulsa una sección para abrirla
o cerrarla. Su contador indica cuántas preguntas has respondido.

Las preguntas que el informe deja fuera aparecen al final, en **Otros**.
También debes responderlas para finalizar. Puedes cambiar de informe o volver a
**Orden del formulario** en cualquier momento. Las respuestas y los guardados
en curso se conservan al cambiar de vista.

### Finalizar y consultar el resultado

La duración del audio se obtiene al cargarlo. Si un borrador anterior aún no
la tiene, el reproductor la mide y la guarda sin cambiar tus respuestas.
**Finalizar** espera a que se confirme también esa duración; si falla, puedes
reintentar sin perder las respuestas confirmadas. **Salir/Esc** espera una
confirmación de duración ya iniciada y permite conservar el borrador aunque
la medición todavía no esté disponible.

El autoguardado no publica resultados, aunque ya estén respondidos todos los
ítems. **Finalizar**, situado a la derecha, sigue siendo una acción explícita:
espera al guardado pendiente y exige responder todos los ítems. La finalización publica un único
resultado y deja las respuestas cerradas a cambios. Se registra quién cargó la
grabación, quién hizo el último cambio guardado en cada respuesta y quién
finalizó, con sus fechas.

La puntuación se calcula con el informe vigente y la misma lógica de las
auditorías automáticas. Un cambio posterior del informe puede modificar la
puntuación sin alterar las respuestas finalizadas.

Solo las auditorías finalizadas aparecen en resultados, CSV, visualizaciones,
fichas y publicación analítica. Los borradores se consultan en la bandeja de
auditoría. Consulta [Informes](informes.md#auditorias-automaticas-y-manuales) para
distinguir modalidades y fechas.

### Fecha límite y retirada del audio

Cada grabación dispone de **15 días desde su carga**. Escucharla, guardar un
borrador o retomarla no amplía ese plazo. Una auditoría caducada no puede
continuarse ni finalizarse.

Al finalizar o caducar se retira el acceso al audio; su eliminación física se
gestiona en segundo plano. Una auditoría finalizada conserva sus respuestas y
su resultado aunque el audio ya no esté disponible. La bandeja muestra las
caducadas para que puedas conocer su estado.

## Unir varios audios en una sola carga

Si el formulario ofrece la modalidad **Automática**, puedes seleccionarla y
activar **Unir en un único audio** para evaluar varios segmentos consecutivos
como una sola conversación. Si solo ofrece **Manual**, estos controles no se
muestran.

1. Completa todos los metadatos obligatorios del formulario.
2. Activa **Unir en un único audio** y selecciona al menos dos segmentos MP3 o
   WAV PCM.
3. Ordena los segmentos tal como deben escucharse. El resultado respeta el
   orden mostrado, no el orden en que el selector devolvió los archivos.
4. Revisa la duración y el tamaño agregado. Escribe un nombre base
   significativo en **Nombre del audio resultante**. El campo comienza vacío,
   es obligatorio y no debes añadir `.mp3`: la aplicación incorpora la
   extensión automáticamente.
5. Inicia la carga y mantén abierta la página hasta que termine la preparación
   local y la subida.

La aplicación prepara el audio en tu equipo y sube únicamente el archivo
combinado. Los originales no se suben como parte de esa operación. Si quieres
procesarlos por separado, conserva el modo de carga individual.

Mientras se prepara el resultado puedes usar **Cancelar preparación**. La
aplicación detiene la unión y no inicia la subida; después puedes revisar el
grupo y comenzar de nuevo.

Los límites comprobados para una operación son:

- hasta 80 minutos en total;
- entre 2 y 32 segmentos y hasta 1 GiB de entrada agregada;
- MP3 o WAV PCM, con uno o dos canales y frecuencias entre 8 y 96 kHz.

La preparación de 80 minutos se ha validado en Chromium de escritorio. Otros
navegadores y dispositivos pueden disponer de menos memoria; si la aplicación
rechaza la operación, reduce el grupo o utiliza la carga individual.

El resultado preparado solo se conserva temporalmente en la sesión abierta.
Un fallo de subida permite reintentarlo sin repetir la unión mientras el
resultado siga disponible. Si cierras o recargas la página, tendrás que volver
a seleccionar y preparar los segmentos.

Después de un envío correcto, pulsa **Realizar otra subida** para retirar los
segmentos, el progreso y el resultado temporal de la operación anterior. El
nombre vuelve a quedar vacío y puedes preparar otra unión o seleccionar
**Subir archivos por separado**, sin recargar ni abandonar el formulario. Este
reinicio no se realiza automáticamente cuando falla la subida, para que siga
disponible **Reintentar subida sin volver a unir**.

Esta unión es una operación manual realizada desde el formulario. No sustituye
la agrupación automática que pueda realizar una regla de origen; consulta
[Subidas conector](subidas_conector.md) para seguir esas cargas.

## Doblar audios al español y publicarlos en SharePoint

Un formulario configurado para doblaje recibe MP3 o WAV y entrega un WAV en
español en SharePoint. Este flujo realiza el doblaje y la publicación; no genera
una transcripción ni una evaluación de calidad en ReAuditIA.

### Revisar el workflow

Los perfiles con permisos de administración pueden abrir **Workflow de audio >
Ver configuración JSON** y usar **Editar configuración** para guardar cambios.
La configuración contiene dos pasos, en este orden: `doblaje` y
`subida_sharepoint`. Cada paso se identifica en el JSON con `type`.

Antes de guardar, revisa:

| Campo | Qué configura |
| --- | --- |
| `doblajeId` | El servicio de doblaje facilitado por la administración. Su tarifa se gestiona fuera del formulario. |
| `sourceLanguage` | El idioma original; `auto` permite detectarlo automáticamente. |
| `targetLanguage` | `es`, para obtener el audio en español. |
| `sharepointSourceId` | El ID de una fuente SharePoint ya creada en la organización. Puedes consultarlo en **Subida automática > Fuentes SharePoint**. |
| `destinationUrl` | La dirección de la carpeta base donde quieres recibir los resultados. Se configura independientemente de la carpeta de entrada de la fuente. |
| `folderTemplate` | La estructura de subcarpetas; por ejemplo, `Doblajes/{yyyy}/{MM}/{dd}`. |
| `timeZone` | La zona horaria que determina la fecha de las carpetas; por ejemplo, `Europe/Madrid`. |

El proceso crea las carpetas de salida al publicar el audio. La fecha corresponde
a la recepción del fichero, aunque la publicación termine más tarde.

El WAV conserva el nombre original sin la última extensión y añade el identificador
completo del trabajo y el sufijo `_es.wav`. Por ejemplo, si subes `llamada.v2.mp3`,
recibirás un archivo como `llamada.v2_12345678-1234-4567-89ab-123456789abc_es.wav`.
Si procesas dos grabaciones con el mismo nombre, el identificador permite distinguirlas.
Un reintento del mismo trabajo conserva el nombre de salida.

La fuente aporta la autorización de Microsoft; no necesitas crear una regla de
subida automática para hacer una carga manual. No incluyas contraseñas, claves
ni tokens en el JSON.

### Comprobar la conexión antes de subir

1. Revisa **Conexión con SharePoint** en el formulario y comprueba que aparece
   la fuente asignada.
2. Si indica **Pendiente de conectar** o **Requiere reconexión**, un usuario con
   permisos de administración debe pulsar **Conectar con Microsoft** o **Reconectar con
   Microsoft** y aceptar el acceso de escritura solicitado.
3. Al volver de Microsoft, el formulario actualiza el estado automáticamente.
   También puedes usar **Comprobar conexión**.
4. Espera a que aparezca **Conectado** antes de subir. La aplicación comprueba de
   nuevo la conexión inmediatamente antes de transferir los ficheros.

La subida permanece deshabilitada mientras la conexión no esté disponible.
Si la autorización falla antes de transferir, la selección de ficheros se conserva
para que puedas intentarlo después de recuperar la conexión.

Los perfiles con permisos de administración disponen de **Editar**, que abre
[Subida automática](subida_automatica.md) para gestionar las fuentes. Desde el
formulario se gestiona la autorización de la fuente asignada; la creación de
fuentes se realiza en Subida automática.

### Revisar el resultado y recuperar un fallo

Sigue el trabajo en [Estado de los ficheros](estado_audios.md) y abre la carpeta
de SharePoint configurada para escuchar el resultado. Una subida aceptada por el
formulario todavía puede estar esperando o procesando el doblaje.

Si el doblaje termina y falla la publicación, el resultado se conserva
temporalmente para recuperarlo en los reintentos del mismo trabajo. Una entrega
confirmada seguida de un fallo de limpieza solo repite la limpieza. Al terminar
correctamente la publicación y la limpieza, la copia temporal se elimina.

El cargo corresponde al doblaje completado, incluso si después falla SharePoint.
Los reintentos del mismo trabajo no repiten ese cargo. Volver a subir el fichero
crea otra operación; no es un reintento de la anterior. Consulta el detalle en
[Cartera y consumo](cartera.md#consumo-de-doblaje).

## Configuración disponible

Los usuarios autorizados pueden ver opciones adicionales, como el método de procesamiento, las instrucciones del formulario, los metadatos, el destino de resultados o las bases de conocimiento asociadas. Modifica únicamente los campos cuyo efecto conozcas y guarda antes de salir.

## Eliminar un formulario

La eliminación puede continuar en segundo plano. Si tu rol permite iniciarla, confirma el formulario seleccionado y consulta **Estado del borrado Formularios** hasta que termine. No crees otro formulario con el mismo propósito hasta conocer el resultado.

## Publicar resultados documentales en Insights

En los formularios documentales con esta función habilitada, **Sincronizar**
abre un popup con el aviso de documentos completados; **Aceptar** inicia su
publicación y permite seguir la exportación. Consulta
[Sincronizar los resultados con Insights](documentos.md#sincronizar-los-resultados-con-insights)
para conocer los permisos, estados y tratamiento de documentos en procesamiento.
