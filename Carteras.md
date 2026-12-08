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

En **Movimientos**, usa la barra principal para buscar nombre, ISIN, tipo, proveedor, cuenta o etiqueta; cambia el modo junto a ella y abre **Filtros** para tipos y fechas. Etiquetas y estado de importación quedan juntos en un bloque secundario compacto, de modo que todas las combinaciones siguen visibles sin esconder la lista. En pantallas estrechas, la búsqueda ocupa una fila completa y los filtros avanzados usan el ancho disponible; el contador permanece junto a los controles.

En **Filtros**, elige un **Periodo** o introduce las fechas directamente. Puedes seleccionar el mes en curso, el mes anterior completo, los últimos 3, 6, 12 o 24 meses de calendario, o todo el historial. El mes en curso cuenta como uno y el intervalo termina hoy, salvo para el mes anterior completo. Los periodos predefinidos avanzan con el calendario, también al recargar; modifica una fecha para usar un intervalo personalizado fijo. Los intervalos antiguos sin un periodo conocido permanecen fijos. Por defecto, Movimientos muestra **En lo que va de año**, desde el 1 de enero hasta hoy. **Limpiar todo** elimina el resto de filtros y restablece ese periodo; **Todo el historial** elimina solo las fechas. Puedes quitar etiquetas individuales desde sus chips o usar **Limpiar etiquetas**. Si el periodo elegido no tiene movimientos pero existen registros anteriores, la lista vacía ofrece **Ver todo el historial** para cambiar al periodo completo en un paso. Del 1 al 15 de enero puedes elegir **Ver últimos 12 meses** para obtener más contexto, sin cambios automáticos de selección.

En la búsqueda, **Frase literal** busca el texto seguido, sin distinguir mayúsculas. Cambia a **Todas las palabras** para exigir cada término, separado por espacios, aunque aparezcan en distinto orden o en campos diferentes: activo, ISIN, tipo, proveedor, cuenta o etiquetas. Cada término puede coincidir con una parte del campo. Se combina con los filtros y afecta también al análisis y la selección de movimientos filtrados. El modo se conserva durante la sesión de esa cartera; al iniciar una sesión nueva se usa la frase literal.

En **Movimientos** y en **Resumen → Últimos movimientos**, **Efectivo** muestra `+` para las entradas y `−` para las salidas, con las comisiones e impuestos según el criterio bruto o neto de la cuenta. El cero no lleva signo y `—` indica que no se conoce el efecto en efectivo.

Los cambios de mes se marcan dentro de la fecha de la primera fila visible, por ejemplo **ENE 2026 · 16**, sin añadir cabeceras, filas ni separaciones. Se conserva el día real: indica dónde empieza un mes en la lista mostrada, no necesariamente su primer día de calendario. La misma señal respeta los filtros y la carga continuada en los widgets y las listas de movimientos relacionados; el planificador conserva sus fechas compactas.

## Consulta el cierre diario de efectivo

La segunda línea discreta bajo cada importe muestra **Cierre**, el efectivo calculado al final del día del movimiento, en **EUR**. No es el saldo inmediatamente posterior a esa operación concreta. Todas las filas del mismo día comparten cierre, también en la vista simplificada del teléfono; la búsqueda, los filtros y los cinco últimos movimientos no recortan el historial utilizado.

La misma línea aparece en los widgets de últimos movimientos. Siempre corresponde a la **cartera activa**, incluidos los orígenes independientes de carteras combinadas o linkadas; no es un subtotal por etiqueta. El planificador mensual y los movimientos relacionados con objetivos no muestran este cierre.

- Una conciliación se aplica en su **fecha efectiva**, no el día en que se registra. Ya incluye todo ese día; solo se añaden los movimientos posteriores con su criterio bruto/neto. Se ignoran las conciliaciones anuladas.
- Antes de una conciliación aplicable, **Relativo** indica un acumulado desde 0 EUR estimados. Nunca se usa un cierre posterior para inventar un saldo anterior. Las aperturas y cierres derivados de importaciones siguen siendo calculados, no saldos bancarios verificados de forma independiente.
- En una cartera linkada o con varios orígenes, cada origen registrado respeta sus propios cierres efectivos antes de sumar los importes. Si falta un cierre aplicable en algún origen, el total sigue siendo **Relativo**. No se puede reconstruir el historial no registrado.
- El cierre se sustituye por `—` en fechas futuras, ante historial o fuentes no disponibles, flujos desconocidos o totales fuera de los límites seguros. Un cierre efectivo posterior puede resolver los flujos anteriores desconocidos desde su propia fecha.

Enfoca o pulsa el control informativo de esa segunda línea para consultar el cálculo y sus límites. Solo usa registros guardados: no es una consulta bancaria en directo ni el valor de tus inversiones.

Interprétalo como **liquidez, no como ingresos, gastos o rentabilidad**. Las compras reducen el efectivo y las ventas lo aumentan; una recepción gratuita de títulos no aporta efectivo. Las transferencias entre tus propias cuentas registradas se compensan en el total solo cuando constan ambos lados, salvo las comisiones. Si tienen fechas distintas, puede aparecer un desfase temporal de efectivo. Una conciliación puede cambiar el saldo calculado sin crear ingresos ni movimientos.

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
5. Para cambiar las fuentes más adelante, abre **Preferencias → Carteras → Gestionar carteras fuente**. Si alguna fuente no está disponible, aparece un aviso encima de la sección. Añade una cartera propia no linkada o quita una fuente; debe quedar al menos una. Al quitarla, sus movimientos y etiquetas permanecen en la original y dejan de mostrarse en la linkada. Los límites mensuales propios de la linkada no cambian.
6. Para eliminar el vínculo por completo, elimina la cartera linkada. No se puede eliminar una cartera fuente mientras tenga vínculos.

Si hay movimientos de fuentes distintas con datos similares, aparece un aviso en Resumen, Cartera y Movimientos. Pulsa **Revisar movimientos** para comparar todos los grupos y sus cuentas de origen; usa **Cargar más** si es necesario. La comparación usa fecha, tipo, activo, ISIN, cantidades, precios, importes, comisiones e impuestos, con importes redondeados y sin exigir la misma cuenta; si falta el impuesto se compara como cero. Una coincidencia no demuestra que sea un duplicado: pueden ser operaciones legítimas de cuentas distintas, y pueden existir solapamientos no detectados.

Para un movimiento que sepas que es legítimo, pulsa **Confirmar legítimo** en **Grupos pendientes**. Queda marcado como confirmado por ti y deja de estar pendiente, sin alterar los registros ni los totales. La confirmación permanece aunque cambien sus datos, hasta que elijas **Deshacer confirmación** en la pestaña **Confirmados**. Si aparece otro movimiento sin confirmar en el mismo grupo, este puede generar un nuevo aviso; los ya confirmados mantienen su estado. Si no quedan grupos pendientes, abre **Revisar confirmaciones**. Los pendientes se cargan progresivamente; en **Confirmados** puedes buscar por nombre, origen, fecha o importe y recorrer páginas de hasta 20 movimientos.

Para resolver un duplicado, compara los detalles y utiliza **Editar** o **Eliminar del origen** en el movimiento que corresponda. Eliminarlo lo borra permanentemente de su cartera fuente y requiere confirmación. El mismo aviso indica si está cubierto por un saldo de efectivo o una regularización de posiciones: estos registros se conservan y no se recalculan automáticamente. Mientras se procesa el borrado, las acciones de revisión se deshabilitan; al terminar, la lista se actualiza sin cerrar la ventana, incluso si ya no quedan grupos. Puedes cerrar la ventana mientras esperas, sin cancelar el borrado. Si dejas de tener acceso de edición, estas acciones no aparecen. Nunca se borran ni excluyen registros automáticamente; la detección de solapamientos no comprueba saldos ni regularizaciones.

Las confirmaciones son privadas para tu usuario y cartera linkada. Una copia cifrada de Drive creada o sincronizada después de confirmarlas las conserva al restaurarla en otro dispositivo; una copia anterior conserva el estado que tenía entonces. Actualiza todos los dispositivos antes de sincronizar: las versiones antiguas no entienden el nuevo formato de confirmaciones.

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
