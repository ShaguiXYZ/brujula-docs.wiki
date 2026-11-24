# Carteras

[Inicio](Inicio) · [English](Portfolios) · **Español**

## Crea y comparte de forma consciente

Gestiona las carteras en **Preferencias → Carteras**. Una cartera nueva empieza privada y queda activa tras crearse correctamente. Compartirla es una acción independiente de su propietario; acceder a la aplicación no da acceso a todas las carteras.

Los miembros ven los registros financieros según su rol. Tus etiquetas siguen siendo privadas.

## Elige una cartera principal

Si tienes varias carteras, abre **Preferencias → Carteras** y elige una **Cartera principal**. Brújula la abre al iniciar la aplicación. Desmarca **Abrir siempre la principal al iniciar** para conservarla marcada pero retomar la última cartera usada. Si la principal ya no existe o pierdes el acceso, Brújula abre sin avisos la última usada o la primera disponible. La elección se guarda en este dispositivo para tu cuenta, así que configúrala en cada dispositivo.

## Elimina una cartera local

Selecciona la cartera y abre **Preferencias → Carteras → Eliminar esta cartera**. Comprueba el nombre y confirma la eliminación. En el modo local puedes eliminar también la cartera inicial, siempre que quede al menos otra cartera.

La eliminación borra sus movimientos y datos asociados y no se puede deshacer. Exporta una copia antes si quieres conservarlos. La última cartera local no puede eliminarse; puedes borrar sus datos desde **Datos y copias**.

## Elige un periodo de movimientos

En **Movimientos → Filtros**, elige un **Periodo** o introduce las fechas directamente. Puedes seleccionar el mes en curso, el mes anterior completo, los últimos 3, 6, 12 o 24 meses de calendario, o todo el historial. El mes en curso cuenta como uno y el intervalo termina hoy, salvo para el mes anterior completo.

Los periodos predefinidos avanzan con el calendario, también al recargar; modifica una fecha para usar un intervalo personalizado fijo. Los intervalos antiguos sin un periodo conocido permanecen fijos. Por defecto, Movimientos muestra **En lo que va de año**, desde el 1 de enero hasta hoy. **Limpiar filtros** elimina el resto de filtros de movimientos y restablece ese periodo por defecto; **Todo el historial** elimina solo las fechas. Del 1 al 15 de enero puedes elegir **Ver últimos 12 meses** para obtener más contexto, sin cambios automáticos de selección.

En **Movimientos** y en **Resumen → Últimos movimientos**, **Efectivo** muestra `+` para las entradas y `−` para las salidas, con las comisiones e impuestos según el criterio bruto o neto de la cuenta. El cero no lleva signo y `—` indica que no se conoce el efecto en efectivo.

## Añade o edita un movimiento

En **Movimientos**, pulsa **Añadir** para registrar una operación como aparece en el extracto. Los importes se anotan en euros; revisa o completa los datos antes de guardar. Para cambiar un registro existente, pulsa **Editar** en su fila. El origen de la cuenta y la identidad del movimiento no se pueden cambiar en ese formulario.

El formulario se abre en un diálogo. Pulsa **Cancelar**, **Cerrar** o Escape para volver a la lista; si has cambiado el formulario, Brújula pregunta antes de descartar los cambios.

## Abre los movimientos de un activo

En **Movimientos → Análisis del periodo**, despliega **Ver actividad mensual y desgloses** y pulsa el número de operaciones de una tarjeta. Se abre la lista del grupo conservando la búsqueda y los filtros de fechas, tipos y etiqueta. Quita el indicador **Activo** para volver a la lista filtrada más amplia.

Los grupos usan el ISIN si está disponible y, en caso contrario, el nombre del activo. El filtro temporal no modifica los registros.

## Regulariza una posición

En **Cartera → Regularizar posiciones**, pulsa **Registrar saldo o regularización**. Selecciona un activo existente o introduce su nombre y registra la fecha del extracto y las unidades reales. Indica si es un saldo inicial o una regularización posterior. Si desconoces el coste de adquisición pendiente, déjalo como desconocido en vez de estimarlo.

El saldo guardado sustituye la posición calculada de ese activo en la fecha elegida; los movimientos de ese día y anteriores quedan como referencia y no se suman otra vez. No crea movimientos ni inventa ganancias. Revisa la confirmación antes de guardar. Para corregir un saldo, anúlalo y crea uno nuevo.

## Crea una cartera linkada

1. Abre **Preferencias → Carteras → Crear cartera linkada**.
2. Ponle un nombre y selecciona una o varias carteras propias. No se puede usar otra cartera linkada como origen.
3. Elige fuentes que representen cuentas y movimientos sin solaparse. El vínculo **no copia ni deduplica** los registros: si seleccionas varias veces la misma cuenta o movimiento, se contará varias veces y los totales podrían quedar inflados.
4. Crea el vínculo. Los movimientos, saldos y regularizaciones se consultan desde las fuentes. Editar o eliminar un movimiento en la vista linkada cambia el registro de origen; las etiquetas se sincronizan con las fuentes. Los límites mensuales pertenecen a la cartera linkada. Las clasificaciones de finanzas personales hechas en una cartera fuente también se aplican en la linkada, salvo que clasifiques allí el movimiento.
5. Para cambiar las fuentes más adelante, abre **Preferencias → Carteras → Gestionar carteras fuente**. Añade una cartera propia no linkada o quita una fuente; debe quedar al menos una. Al quitarla, sus movimientos y etiquetas permanecen en la original y dejan de mostrarse en la linkada. Los límites mensuales propios de la linkada no cambian.
6. Para eliminar el vínculo por completo, elimina la cartera linkada. No se puede eliminar una cartera fuente mientras tenga vínculos.

**Preferencias → Datos y copias** no muestra **Borrar datos de esta cartera** en una cartera linkada. Eliminar el vínculo no borra los registros de origen.

Los saldos de efectivo y las regularizaciones son de solo lectura en una cartera linkada; cámbialos en su cartera de origen. En el modo alojado, cada miembro debe tener acceso a todas las fuentes y la cartera linkada no puede conceder más acceso que ellas. Antes de añadir una fuente a una cartera compartida, comprueba el acceso de sus miembros.

## Combina dos carteras

1. Selecciona dos carteras propias con contenido.
2. Revisa si representan cuentas independientes o la misma cuenta real completa.
3. Comprueba la vista previa y los avisos.
4. Crea la combinación y comprueba sus totales.

El resultado es una **nueva instantánea privada**. Las originales no cambian. Modificar una original después **no** actualiza la combinación; importar en la combinación tampoco actualiza las originales.

Usa el modo de misma cuenta solo si realmente representan esa cuenta completa. Las contradicciones o el solapamiento parcial necesitan revisión, no una fusión forzada.

## Añade otro origen sin crear otra cartera

Selecciona una cartera combinada propia y abre **Preferencias → Carteras → Añadir cartera a esta combinación**. Revisa el origen entrante y confirma. El destino conserva identidad, configuración y permisos; el origen no cambia.

Si el destino está compartido, sus miembros verán los registros financieros añadidos. Los orígenes repetidos y solapamientos ambiguos pueden bloquearse.

## Mantén la coherencia futura

- Importa y concilia contra el origen original correcto, conservando proveedor y referencia de cuenta.
- Los cierres de efectivo, ajustes de posiciones y convenciones de coste siguen separados por cuenta.
- Revisa las transferencias propias: no deben inflar ingresos ni consumo.
- Combinar conserva las excepciones de finanzas personales de ambos orígenes; ampliar conserva las del destino. Las clases económicas de las etiquetas pertenecen a tu usuario y se aplican en todas las carteras.
- Evita editar las carteras durante la revisión y confirmación. Las operaciones alojadas grandes pueden superar los límites de seguridad.

> Si un aviso indica que los datos se guardaron pero falló la apertura o una preferencia, recarga y revisa el destino. **No repitas la combinación ni la ampliación.**

**Relacionado:** [Importaciones](Importaciones) · [Finanzas personales](Finanzas-personales) · [Copias](Privacidad-y-copias)
