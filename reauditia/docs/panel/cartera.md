# Cartera y consumo

<span id="cartera"></span>

**Cartera** muestra el saldo y el historial de consumo accesible para tu cuenta.

Puede incluir:

- saldo disponible;
- consumo acumulado;
- evolución por fecha;
- detalle de operaciones o descarga del historial.

El consumo puede agrupar distintas fases de un procesamiento. Para comparar dos periodos, utiliza las mismas fechas y espera a que los trabajos asociados hayan finalizado.

## Descargar gastos

Al abrir Cartera verás seleccionados **hoy y los seis días anteriores**.
Si abres un enlace con otras fechas, se conserva ese periodo.

Elige **Desde** y **Hasta** y pulsa **Descargar gastos**. El archivo `Usage.csv`
incluye solo los movimientos de esas fechas, incluidos el primer día y el último.

Puedes elegir fechas de cualquier antigüedad y descargar **hasta 30 días por vez**.
Para consultar un periodo más largo, cambia las fechas y descarga cada tramo por separado.

Si no hay movimientos, verás un aviso. Puedes seleccionar otro periodo y volver a intentarlo.

## Auditorías manuales

La modalidad Manual de un formulario de audio no exige saldo ni consume cuotas
de procesamiento. Cargar, escuchar, guardar borradores y finalizar no generan
cargos por procesamiento automático.

Si el formulario ofrece ambas modalidades, puedes elegir una para cada nueva
carga. Si ofrece una sola, queda seleccionada al abrirlo. Consulta
[Auditoría manual de grabaciones](formularios.md#auditoria-manual-de-grabaciones)
para revisar sus controles y plazo.

## Consumo de doblaje

El detalle de doblaje muestra el formulario, el servicio utilizado, los minutos
facturados, la tarifa aplicada y el importe. Los minutos se calculan a partir de
la duración del audio original y el precio es la tarifa configurada del servicio.

El cálculo es proporcional: duración en segundos / 60 × tarifa por minuto. No se
redondea la duración a minutos completos ni se añade un fijo por los pasos de
doblaje y publicación. Por ejemplo, 150 segundos a una tarifa ilustrativa de
0,40 por minuto generan un cargo de 1,00 en las unidades monetarias del saldo.

El cargo se registra cuando termina el doblaje, aunque la publicación posterior
en SharePoint falle. Un doblaje fallido no genera ese cargo y los reintentos de
publicación o limpieza del mismo trabajo no lo duplican.

La tarifa aplicada queda guardada en la operación: cambiar la tarifa del servicio
no recalcula consumos anteriores. Si no hay una tarifa válida o está a cero, no
se solicita el doblaje. La tarifa no se edita desde el formulario.

Si detectas una operación que no reconoces, anota la fecha, el formulario y el fichero relacionado sin copiar datos personales en la solicitud de soporte.
