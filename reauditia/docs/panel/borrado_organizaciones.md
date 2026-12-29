# Borrado de organizaciones

Desde **Administración > Organizaciones**, una cuenta con el rol
[Superadmin](roles-permisos.md) puede borrar una organización que ya no esté en uso.
La baja afecta solo al entorno en el que la solicitas. Comprueba el entorno y el
nombre antes de confirmar. No puedes borrar la organización de tu propia cuenta.

!!! danger "El borrado es irreversible"
    Una vez registrada la solicitud, no podrás cancelarla ni restaurar la
    organización desde la aplicación.

## Qué se elimina y qué se conserva

ReAuditIA elimina de su base de datos la organización y sus registros propios,
entre ellos los usuarios, formularios, resultados de auditorías y movimientos
de saldo. En el **paso 31 de 38** también elimina las copias de registros
borrados anteriormente que se pueden atribuir a esa organización.

Por ejemplo, **se elimina el registro de una auditoría y se conserva su audio**.
También se conservan los demás archivos, los servicios externos, las copias de
seguridad y el histórico mensual. Los datos de otras organizaciones y las
configuraciones que estas siguen utilizando se mantienen.

## Solicitar el borrado

1. Abre **Administración > Organizaciones** y pulsa **Eliminar** en la fila de la organización.
2. Revisa el nombre, los cuatro recuentos y la actividad de la vista previa.
3. Si la organización ha dejado de trabajar, marca la casilla **Confirmo que la organización ya no está en uso**.
4. Escribe su nombre exacto, respetando los espacios y las mayúsculas.
5. Pulsa **Solicitar borrado irreversible** una sola vez. Comprueba el estado en el historial. Una vez enviado, el borrado continúa aunque cierres la página.

### Cómo interpretar la vista previa

Supongamos que vas a borrar **Empresa Norte**. Estos son los datos que podrías ver al abrir la ventana.

| Dato | Ejemplo | Qué cuenta |
| --- | ---: | --- |
| Usuarios | 15 | Cuentas que pertenecen a la organización. |
| Formularios | 8 | Formularios de esas cuentas. |
| Trabajos de audio | 2.450 | Trabajos registrados para esos formularios. |
| Flujos | 12 | Ejecuciones de flujos asociadas a la organización o a sus formularios. |

Estas cifras describen la actividad y el tamaño de la organización. **Sumarlas
no indica cuántos registros se eliminarán**. Un solo trabajo puede tener varios
resultados de auditoría.

En el ejemplo, **Última actividad registrada** muestra el 15/11/2026 a las 10:30
y **Trabajos, flujos y análisis activos** muestra **0**. La fecha corresponde
al trabajo, flujo o análisis más reciente. El cero indica que en ese momento
no había ninguno en curso.

!!! note "La actividad se consulta una vez al abrir la ventana"
    Si empieza un trabajo mientras decides, la cifra seguirá en cero.
    Si termina uno que figuraba como activo, el botón seguirá deshabilitado.
    Pulsa **Cancelar** y vuelve a pulsar **Eliminar** para ver los datos actuales.

Si la vista previa sigue cargando, ha fallado o muestra trabajo activo, no podrás
confirmar. También debes marcar la casilla y escribir el nombre exacto. Si ya
hay una solicitud, consulta su estado en el historial.

## Seguimiento y reintentos

| Mensaje | Qué significa |
| --- | --- |
| **Solicitud registrada** | La organización ya no admite trabajos nuevos. La solicitud puede estar esperando su turno. Solo se procesa una organización a la vez en cada entorno. |
| **Borrado en curso** | Los registros se eliminan por lotes. Mientras el proceso avanza, el detalle abierto se actualiza cada cinco segundos. |
| **Borrado completado** | Se ha confirmado el último lote del paso 38 y la organización desaparece del listado activo. El resultado queda en el historial. |

### Cómo leer el avance

> **Empresa Norte (#21) · Borrado en curso**<br>
> Borrando resultados de auditorías. Paso 18 de 38.<br>
> 148.500 registros eliminados directamente · Tiempo transcurrido de 4 min 32 s

El **paso 18 de 38** indica qué se está borrando. Los pasos pueden durar tiempos
distintos, por lo que su número no permite calcular cuánto falta.
El contador suma los registros eliminados directamente en cada lote confirmado.
En el paso 31 también suma las copias eliminadas. Si al borrar un registro
desaparecen otros automáticamente, esos otros quedan fuera del recuento.

Si ves la fecha del próximo intento, espera. Si aparece **Reintentar borrado**
o un aviso de permisos, consulta [qué hacer en cada caso](incidencias.md#un-borrado-de-organizacion-no-termina).

### Cómo consultar el resultado más tarde

Si vuelves horas después, abre **Administración > Organizaciones** y baja hasta
**Borrado de organizaciones**. Busca el nombre y el número de la organización,
aunque ya no figure en el listado activo. En el ejemplo, pulsa **Ver estado de #21**.
Si no encuentras la solicitud, pulsa **Solicitudes anteriores**.

Solo las cuentas con el rol **Superadmin** pueden consultar el historial.
Las solicitudes **no caducan automáticamente**. En cada entrada encontrarás
el nombre y el identificador de la organización, el resultado, quién solicitó
el borrado y el identificador de la solicitud.

También verás cuántos registros se eliminaron directamente y cuándo empezó
y terminó el borrado. El tiempo transcurrido incluye las esperas.

**Cerrar seguimiento** cierra el detalle. Si el envío quedó pendiente, cualquier Superadmin autorizado puede retomarlo desde el historial en otra sesión con **Reintentar borrado**.
