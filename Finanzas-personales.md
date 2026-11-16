# Finanzas personales

[Inicio](Inicio) · [English](Personal-finances) · **Español**

## Empieza por la actividad de la cuenta

La pestaña **Finanzas personales** del resumen muestra primero entradas, salidas y flujo neto de efectivo del periodo.

Cambia entre **Resumen**, **Mercado** y **Finanzas personales** con las pestañas. Cuando una pestaña tiene el foco, usa las flechas, Inicio o Fin para cambiar la selección.

**Flujo neto no equivale a ahorro personal.** También incluye compraventas de valores, ingresos y reintegros.

Elige **Periodo** para cambiar la actividad de la cuenta mostrada. Por defecto, la actividad empieza en el mes natural actual y llega hasta hoy. La selección es independiente de los filtros de movimientos; las fechas visibles indican el intervalo de esta vista. Las comparaciones de mercado y los gráficos de evolución de cartera conservan sus propios controles de periodo.

Usa **Filtrar por etiqueta** para elegir una o varias etiquetas existentes en las sugerencias; puedes escribir términos separados por comas. Usa las flechas y Enter para elegir una sugerencia. Cada selección aparece como un filtro que puedes quitar por separado. También puedes incluir **Sin etiqueta**. Si eliges varias etiquetas, se incluyen los movimientos que coincidan con cualquiera de ellas, contando cada movimiento una sola vez en los totales. Sin etiquetas seleccionadas se incluye toda la actividad registrada del periodo. Las entradas y salidas incluyen tanto los movimientos anteriores a un cierre de efectivo como los posteriores; cada movimiento sigue la convención bruta o neta de su cuenta en esa fecha.

**Efectivo total calculado al cierre de cada mes** siempre muestra toda la cartera, no un subtotal por etiquetas. El alcance aparece justo encima del gráfico: los filtros de etiquetas cambian las entradas, salidas y flujo neto, pero no la línea de saldo. Cada cuenta usa su último cierre en ese momento y los movimientos posteriores; sin cierre, parte de 0 EUR estimados. El punto del mes en curso llega hasta la fecha final mostrada, no hasta un cierre de mes futuro.

Si no se pueden cargar las etiquetas, los flujos filtrados y el desglose no están disponibles, en lugar de mostrarse como cero. Usa **Reintentar en Movimientos** para abrir el reintento de carga de etiquetas. Quita los filtros seleccionados para ver la actividad sin filtro mientras resuelves el error. Si no se carga el efectivo, los totales de actividad y los gráficos quedan pendientes; las fechas del periodo seleccionado siguen siendo válidas.

Abre **Ver movimientos por etiqueta** y después **Elegir etiquetas** para comparar solo las que te interesan. Todas están seleccionadas por defecto, incluida **Sin etiqueta** cuando hay movimientos sin asignar. La escala se ajusta a las etiquetas visibles; la selección no modifica los totales ni los demás gráficos y se conserva solo durante la sesión. Usa **Mostrar todas** para recuperarlas. Cuando hay muchas, carga más filas; una operación con varias etiquetas aparece en cada una, por lo que sus importes no se deben sumar. Esta vista muestra solo las **salidas**, ordenadas de mayor a menor, con el porcentaje que supone cada etiqueta y su variación frente al periodo anterior de igual duración. **Ver en Movimientos** abre la lista con ese periodo y etiqueta aplicados; allí, en **Análisis del periodo**, puedes ordenar el desglose por volumen, flujo neto, número de movimientos o nombre.

## Corrige el efectivo disponible

Propietarios y editores pueden pulsar **Editar saldo** en la tarjeta **Efectivo disponible**, introducir el saldo real en EUR y guardar. Si la cartera combina cuentas, primero elige la cuenta e introduce su saldo, no el total combinado. Guardar el mismo importe no crea ningún registro.

Guardar un importe distinto registra un cierre de hoy que incluye los movimientos hasta hoy. Conserva la convención de importes brutos o netos de esa cuenta (brutos por defecto), no modifica movimientos y mantiene los cierres anteriores en el registro. Usa **Conciliar efectivo** para elegir una fecha anterior o cambiar la convención. Si no se puede confirmar el guardado, recarga el efectivo y revisa el registro antes de reintentar.

## Utiliza la vista personal opcional

Abre **Economía personal · opcional** para clasificar la actividad registrada.

1. Selecciona cartera, periodo y filtros de etiquetas.
2. Confirma una categoría principal por movimiento: ingreso, consumo, inversión, rentas de inversión o transferencia propia.
3. Resuelve direcciones de efectivo desconocidas; no las deduzcas solo por el nombre.
4. Revisa ingresos, consumo y su **excedente registrado**.

En la revisión de movimientos, busca por nombre o ID de movimiento. Separa los términos con comas para incluir las coincidencias de cualquiera; la búsqueda de un solo término se mantiene igual.

| Cifra | Significado |
| --- | --- |
| Excedente registrado | Ingresos registrados menos consumo clasificado. |
| Flujos netos de inversión | Actividad de inversión, separada del consumo. |
| Cobertura | Clasificación de los registros disponibles; no demuestra que estén todas las cuentas del hogar. |

Las transferencias propias no deben inflar ingresos ni consumo. La falta de datos puede producir subtotales o cifras no disponibles. Los importes personales siguen en EUR registrados aunque cambies la moneda visual de las inversiones.

## Presupuestos y pagos recurrentes

Los presupuestos mensuales usan el último mes del rango seleccionado; elegir varios meses no multiplica el límite. Confirma por separado las recurrencias para incorporarlas al calendario.

Elige **Mes del calendario** para revisar los pagos previstos de un mes concreto; esto no cambia el periodo de actividad de la cuenta.

Una recurrencia es una previsión: **Brújula no programa pagos bancarios**.

## Define límites mensuales de gasto por etiqueta

1. Crea la etiqueta en **Preferencias → Etiquetas** y asígnala a los movimientos correspondientes.
2. Abre **Finanzas personales → Límites de gasto por etiqueta** y selecciona el mes natural actual.
3. En **Planificar límites para el próximo mes**, elige una etiqueta guardada, introduce un límite mensual positivo en EUR registrados y guárdalo. Usa **Editar** o **Eliminar** para cambiar el plan del mes siguiente. El aviso visual es informativo: no bloquea movimientos. Cada cartera tiene sus propios límites.

Los límites mostrados para un mes son el plan heredado del mes anterior más reciente con un plan guardado. Los cambios realizados durante el mes actual entran en vigor el próximo mes; los límites que no cambies se mantienen automáticamente. Los meses pasados son de solo lectura. El resumen cubre únicamente el último mes del rango seleccionado, hasta la fecha final visible. Cuenta el consumo clasificado y asignado a cada etiqueta; los reembolsos lo reducen y se excluyen inversiones, transferencias y movimientos sin clasificar. Los filtros de etiquetas del resumen no cambian estos cálculos. Si un movimiento tiene varias etiquetas, cuenta para cada límite correspondiente; los importes se solapan y no deben sumarse. Las barras muestran el uso y aparece un aviso al superar el límite. Los gastos parciales o no disponibles se identifican y no se muestran como cero.

Estos límites son distintos de los presupuestos por categoría, que siguen siendo preferencias privadas del navegador. Los planes por etiqueta se guardan con la cartera activa y permanecen privados para el usuario. En modo alojado se guardan en la cuenta del usuario; en modo local, en la base de datos del dispositivo. Las copias JSON de Brújula versión 10 incluyen el historial mensual y las instantáneas cifradas de la base local en Drive incluyen los planes locales. Las copias versión 9 se siguen aceptando: sus límites actuales se trasladan al mes actual y al siguiente, sin inventar historial anterior. Las versiones anteriores no contienen límites por etiqueta. Al restaurar una copia JSON versión 10 se sustituyen los meses incluidos y se conservan los demás. Renombrar o eliminar una etiqueta actualiza los planes del mes actual y los futuros, pero mantiene intacto el historial pasado.

## Protege tus preferencias

Clasificaciones, reglas, presupuestos por categoría y recurrencias son privados del navegador, usuario y cartera. No se sincronizan automáticamente ni forman parte de las copias de cartera. Exporta su archivo independiente antes de cambiar de dispositivo o restaurar. Los límites mensuales por etiqueta son datos de cartera, no preferencias del navegador; se incluyen en las copias compatibles de Brújula.

**Relacionado:** [Combinación de carteras](Carteras) · [Privacidad y copias](Privacidad-y-copias)
