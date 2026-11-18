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

## Clasifica con etiquetas

La clase económica pertenece a la etiqueta, no a cada movimiento. En **Preferencias → Etiquetas**, asigna a cada etiqueta una clase: consumo, ingreso, inversión, renta de inversión o transferencia propia. Todos los movimientos con esa etiqueta se clasifican igual, en todas las carteras. La dirección del efectivo sale siempre del propio movimiento, así que un reembolso etiquetado como consumo sigue reduciendo el gasto.

Sin clase económica, una etiqueta es neutra para el análisis personal. Los límites de gasto sí cuentan sus pagos salientes, porque la etiqueta ya indica la finalidad del pago.

Si un movimiento tiene etiquetas con clases distintas, por ejemplo *supermercado* (consumo) y *bróker* (transferencia propia), queda en **conflicto**: no cuenta en el análisis ni en ningún límite hasta que lo resuelvas. Procura una sola clase por movimiento: deja la clase en las etiquetas que describen la finalidad y las etiquetas descriptivas sin clase. Cuando un movimiento necesite de verdad un trato distinto, añade una excepción.

## Consulta el análisis personal opcional

Abre **Análisis personal · opcional** para ver los ingresos, el consumo y su **excedente registrado** del periodo seleccionado.

| Cifra | Significado |
| --- | --- |
| Excedente registrado | Ingresos registrados menos consumo clasificado. |
| Inversión neta | Compras menos ventas de inversión, separadas del consumo. |
| Cobertura | Clasificación de los registros disponibles; no demuestra que estén todas las cuentas del hogar. |

El análisis muestra también las rentas de inversión, las transferencias propias y cuántos movimientos del periodo no tienen clase económica. Las transferencias propias no inflan ingresos ni consumo. La falta de datos o la ambigüedad producen cifras parciales o no disponibles, nunca ceros. Los importes personales siguen en EUR registrados aunque cambies la moneda visual de las inversiones.

## Resuelve conflictos con excepciones

**Excepciones** muestra primero los conflictos de etiquetas y después las excepciones guardadas. En cada movimiento, elige su clase económica y la dirección del efectivo y pulsa **Guardar excepción**; elige **Excluir del análisis** para dejarlo fuera. **Quitar excepción** devuelve el movimiento a las clases de sus etiquetas. Las excepciones prevalecen sobre las clases de las etiquetas y nunca cambian movimientos ni etiquetas.
## Define límites mensuales de gasto por etiqueta

1. Crea la etiqueta en **Preferencias → Etiquetas** y asígnala a los movimientos correspondientes.
2. Abre **Finanzas personales**, despliega **Límites de gasto por etiqueta** (plegada por defecto; Brújula recuerda durante la sesión si la dejaste abierta) y selecciona el mes natural actual.
3. Cada tarjeta de progreso del mes actual incluye **Editar**, **Fijar** y **Eliminar**. Para añadir un límite o cambiar un importe, usa **Añadir o cambiar un límite**, debajo de las tarjetas: elige una etiqueta guardada, introduce un límite mensual positivo en EUR registrados y guárdalo. Guardar una etiqueta que ya tiene límite sustituye su importe. **Editar** en una tarjeta carga sus valores en este formulario. Los cambios se aplican al mes en curso al momento.
4. Para recalcular el mes en curso automáticamente, usa **Recalcular los límites de este mes**:
   - **Calcular límites de este mes** promedia el límite efectivo de cada etiqueta activa en los seis meses completos anteriores al mes actual. Se cuentan los límites heredados; se excluyen los meses sin un límite aplicable a esa etiqueta. Una etiqueta sin historial de límites recibe en su lugar una estimación según su gasto, por lo que una etiqueta eliminada del plan puede volver si sigue teniendo gasto.
   - **Estimar este mes según el gasto** fija el límite de cada etiqueta en su consumo medio mensual de esos seis meses. Los meses sin gasto cuentan como 0 EUR, para repartir los gastos ocasionales, pero solo desde el mes de tu primer movimiento registrado; se excluyen los meses con datos parciales o no disponibles. Las etiquetas sin datos mantienen su límite.

   Los resultados se redondean a céntimos y sustituyen al momento los límites del mes en curso: se actualiza cada límite no fijado, se añaden las etiquetas que falten y los límites fijados mantienen su importe.
5. Usa **Fijar** para que los cálculos automáticos mantengan un límite sin cambios, o **Desfijar** para permitir que lo actualicen en próximos cálculos. Aun así puedes editar manualmente el importe de un límite fijado.

Solo gestionas el mes en curso. Los meses siguientes heredan sus límites, junto con su estado fijado, hasta que vuelvas a cambiarlos, así que no hay un plan aparte para el mes siguiente. Los límites mostrados para cualquier mes son el plan heredado del mes anterior más reciente con un plan guardado. Los meses pasados son de solo lectura. El resumen cubre únicamente el último mes del rango seleccionado, hasta la fecha final visible. Cuenta el consumo asignado a cada etiqueta y también los pagos etiquetados que aún no tienen clasificación: poner una etiqueta a un pago saliente ya indica su finalidad. Los reembolsos clasificados como consumo lo reducen; se excluyen inversiones, transferencias, otras clasificaciones explícitas y los cobros sin clasificar. Un mes solo es parcial cuando un movimiento etiquetado no tiene un importe de efectivo calculable. Los movimientos con conflicto de etiquetas se excluyen hasta que los resuelvas, sin marcar el mes como parcial. En una cartera vinculada, las clases de las etiquetas se aplican igual que en las demás y se reutilizan las excepciones guardadas en las carteras de origen; las excepciones guardadas en la cartera vinculada tienen prioridad y nunca se modifican las preferencias de origen. Los filtros de etiquetas del resumen no cambian estos cálculos. Si un movimiento tiene varias etiquetas, cuenta para cada límite correspondiente; los importes se solapan y no deben sumarse. El resumen rápido cuenta los límites dentro o fuera del presupuesto y separa los gastos parciales o no disponibles. Cada tarjeta muestra el gasto frente al límite, el porcentaje utilizado y el importe disponible o excedido. Las insignias de promedio, **Según gasto** y fijación explican cómo se determinó el límite. Los gastos parciales o no disponibles se identifican y no se muestran como cero.

Los planes por etiqueta se guardan con la cartera activa y permanecen privados para el usuario. En modo alojado se guardan en la cuenta del usuario; en modo local, en la base de datos del dispositivo. Las copias JSON de Brújula versión 11 y posteriores incluyen el historial mensual, los límites fijados y la procedencia de los promedios; las instantáneas cifradas de la base local en Drive incluyen los planes locales. Las copias versión 10 se siguen aceptando, aunque sus límites no tienen metadatos de fijación o promedio. Las copias versión 9 también se aceptan: sus límites actuales se trasladan al mes actual y al siguiente, sin inventar historial anterior. Las versiones anteriores no contienen límites por etiqueta. Al restaurar una copia JSON versión 10 o posterior se sustituyen los meses incluidos y se conservan los demás. Renombrar o eliminar una etiqueta actualiza los planes del mes actual y los futuros, pero mantiene intacto el historial pasado.

## Protege tus preferencias

Las excepciones son privadas del navegador, usuario y cartera. No se sincronizan automáticamente ni forman parte de las copias de cartera; exporta su archivo con **Exportar excepciones** antes de cambiar de dispositivo o restaurar. Las clases económicas de las etiquetas son privadas de tu usuario y se comparten entre tus carteras; se incluyen en las copias JSON de Brújula versión 12. Los límites mensuales por etiqueta son datos de cartera y se incluyen en las copias compatibles de Brújula.

Las reglas de nombre exacto, los presupuestos por categoría, los pagos recurrentes y la comparación de periodos se han retirado: las clases de etiqueta y los límites de gasto por etiqueta los sustituyen. Las clasificaciones de movimientos anteriores se conservan como excepciones.
**Relacionado:** [Combinación de carteras](Carteras) · [Privacidad y copias](Privacidad-y-copias)
