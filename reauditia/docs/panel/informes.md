# Informes

Los informes permiten consultar y descargar los resultados de los formularios.

## Auditorías automáticas y manuales

Los CSV de audio de **Resultado de Formulario** y **Fichas de Evaluación**
reúnen ambas modalidades para el periodo elegido. La columna **modalidad**
identifica cada fila como **Automática** o **Manual**. El acceso de un Supervisor
incluye los formularios propios y los que tenga asignados.

Solo se publican las auditorías manuales finalizadas. Las pendientes, los
borradores y las caducadas no se incluyen en tablas, CSV, gráficas ni fichas.
La fecha de auditoría de una manual es su finalización; la fecha de carga se
conserva por separado. Tenlo en cuenta al elegir el periodo.

Los CSV incluyen los metadatos registrados al cargar cada grabación. Las
columnas **cargado_por** y **finalizado_por** muestran el correo de acceso de
cada usuario. Si falta esa referencia, la celda queda vacía.

El resultado conserva las respuestas y la autoría de carga, guardado y
finalización. La puntuación usa el informe vigente. Editar su diseño puede
recalcular la nota sin modificar las respuestas cerradas.

En Insights/Metabase, la modalidad acompaña a los resultados cuando la
publicación analítica del formulario está habilitada. La disponibilidad depende
de esa publicación; no basta con haber guardado un borrador.

En Metabase, la columna **modalidad** contiene **manual** para las auditorías
manuales y queda vacía para las automáticas.

La duración del audio se publica en segundos también en las auditorías manuales.
El detalle técnico `autoria_respuestas` conserva quién guardó cada respuesta y
cuándo; permanece disponible para trazabilidad y se oculta por defecto en las tablas.

Consulta [Auditoría manual de grabaciones](formularios.md#auditoria-manual-de-grabaciones)
para conocer la carga, el guardado y la fecha límite.

## Resultado de Formulario

Esta descarga está disponible para el perfil Supervisor.

1. Abre **Informes > Resultado de Formulario**.
2. Selecciona un formulario y el rango de fechas.
3. En un formulario documental con varias categorías, elige también la categoría. Si solo existe una, ReAuditIA la selecciona automáticamente.
4. Pulsa **Generar CSV**.

En formularios documentales con campos de lista, la descarga puede ser un ZIP con un CSV principal y un CSV separado por cada lista.

En formularios de auditoría también pueden aparecer descargas separadas para comprobaciones de rebatimiento.

### Evidencias con marca temporal

Un Supervisor puede consultar los formularios de audio propios y los que tenga
asignados.

1. Abre **Informes > Resultado de formulario** y selecciona el formulario y el
   rango de fechas.
2. Pulsa **Consultar resultados**. Busca la grabación y selecciona **Ver resultado**.
3. Revisa el valor del ítem, su justificación si está disponible y las citas.
   Pulsa **Copiar** junto a un intervalo y busca ese tramo en tu copia del audio.

| Indicación | Qué significa |
| --- | --- |
| **Dato extraído** | La auditoría propone un valor y muestra las citas que lo respaldan. |
| **Dato incierto** | Las citas aportan información, pero la auditoría no puede proponer un valor con suficiente confianza. |
| **Dato no encontrado** | El procesamiento no encontró el dato en la grabación. |
| **Sin ubicación temporal** | La cita está disponible, pero no se pudo localizar un intervalo fiable. |
| **Sin evidencias para esta ejecución** | Ese resultado se guardó sin evidencias. |
| **No aplica: auditoría manual** | Las respuestas proceden de una auditoría manual. |

Por ejemplo, el ítem **Correo electrónico** podría devolver
`ana.ejemplo@example.invalid` a partir de dos citas en una llamada ficticia:

- **00:42–00:46** · «Mi correo es Ana punto ejemplo».
- **00:49–00:51** · «Arroba example punto invalid».

Copia ambos intervalos y escucha esos tramos para confirmar el correo completo.
Las marcas indican cuánto tiempo ha transcurrido desde el inicio del audio.

Si hubo reintentos, para cada ítem se muestra su último resultado guardado
dentro del periodo. Si un reintento solo actualizó algunos ítems, los demás
conservan su último resultado disponible.

En **Generar CSV**, cada ítem tiene una columna de valor. La columna
**Justificacion** aparece si al menos uno de los resultados incluidos para ese
ítem contiene una justificación con texto. La columna **Evidencias** aparece
si alguno tiene un resultado de extracción con evidencias, incluido **Dato no
encontrado**. Las columnas presentes quedan juntas, en orden de valor,
justificación y evidencias. La celda de evidencias reúne el estado y, si las
hay, todas las citas con sus intervalos.

## Fichas de Evaluación

Esta vista muestra los informes asignados al Supervisor.

1. Abre **Informes > Fichas de Evaluación** y selecciona un informe.
2. Elige un rango de hasta 90 días.
3. Abre **Vista previa del informe** para comprobar categorías, subcategorías, comprobaciones, pesos y rangos.
4. Filtra por los metadatos disponibles cuando necesites analizar un segmento concreto.
5. Utiliza los controles de presentación:
   - **Normalizar resultados** lleva las puntuaciones a una base de 0 a 100.
   - **Cambiar el tipo de visualización de tabla** muestra la media de las categorías en tabla.
   - **Mostrar nota final en gráfico** añade la nota final a la gráfica.
6. Revisa las tarjetas, las gráficas y el resumen de la nota final. Este resumen incluye media, rango, mediana, moda, varianza, desviación típica y tamaño de la muestra.
7. Pulsa **Descargar informe** para obtener el CSV del informe y del rango de fechas. Los filtros de metadatos y los controles de presentación cambian la vista, no el contenido ni la escala del CSV.

## Visualización de Datos de Formularios

Esta vista ofrece una lectura general de la actividad del formulario:

1. Selecciona un rango de hasta 90 días, el formulario y, si existen, los metadatos. Usa **Modalidad** para acotar la visualización.
2. Consulta las auditorías realizadas por día.
3. Selecciona una barra para centrar el análisis en ese formulario.
4. Revisa el resultado por cada comprobación de la auditoría.

## Panel analítico adicional

Algunas organizaciones disponen de un enlace adicional en el menú. Se abre en otra pestaña y respeta la información habilitada para la cuenta.

Cuando las vistas de evidencias estén habilitadas para tus formularios en Metabase:

- **Resultados por audio** reúne en una fila los valores de la grabación y las
  citas de sus ítems. Úsala para revisar varios campos del mismo audio.
- **Detalle de evidencias** muestra una fila por cita. Permite filtrar por
  ítem o estado y ver el inicio y el fin de cada tramo. **Dato no encontrado**
  aparece como una fila sin cita ni intervalo.

Si los totales no coinciden con una descarga, comprueba que ambas consultas usan el mismo formulario, periodo y filtros y que todos los ficheros están en estado final.
