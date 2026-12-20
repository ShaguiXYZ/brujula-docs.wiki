# Finanzas personales

[Inicio](Inicio) · [English](Personal-finances) · **Español**

## Consulta la actividad de la cuenta y la previsión de efectivo

La pestaña **Finanzas personales** del resumen empieza con las entradas, salidas y el flujo neto de efectivo del periodo. Debajo se agrupan **Límites de gasto por etiqueta**, **Gasto por etiqueta** y **Análisis personal**, que incluye **Excepciones**. Después aparece **Previsión de efectivo · Próximos 30/90 días**, independiente de los filtros. Expande un encabezado para abrir su sección. Para consultar activos, deudas y el balance completo, ve a [Patrimonio](Patrimonio).

**Periodo de análisis** controla la actividad, el gasto por etiqueta y el análisis personal. Los límites mensuales siguen el último mes del intervalo; los cálculos automáticos identifican el mes objetivo y su base histórica independiente. La previsión futura empieza hoy. Cada sección indica sus fechas, sin aplicar un filtro histórico a las estimaciones futuras.

Cambia entre **Resumen**, **Patrimonio**, **Mercado**, **Finanzas personales** y **Planificador mensual** con las pestañas. Cuando una pestaña tiene el foco, usa las flechas, Inicio o Fin para cambiar la selección.

Al abrir por primera vez Finanzas personales o el planificador, un indicador informa de la carga. Si no puede completarse, puedes reintentarlo desde la misma pestaña.

Los totales del análisis personal, el gasto por etiqueta, las comparaciones y el planificador usan la moneda de la cartera activa. Los importes originales se usan directamente cuando coinciden las divisas; los demás movimientos se convierten en sus fechas antes de sumar o calcular medias. El efectivo se reconstruye por cuenta/divisa y se valora en la fecha de cada saldo mostrado. Las variaciones entre saldos valorados pueden incluir FX. La falta de datos o cambios necesarios se explica expresamente.

Los límites y compromisos conservan su importe y moneda de registro. Mostrar un límite USD en otra cartera EUR no lo reescribe; las comparaciones convierten ambos lados con un criterio coherente. Una conversión no disponible no equivale a gasto cero ni a un límite sin consumir.

Despliega **Previsión de efectivo · Próximos 30/90 días** y añade un pago o cobro previsto para estimar el efectivo a 30 y 90 días. Incluye todos los conceptos previstos de la cartera activa y no depende del periodo de actividad ni de los filtros de etiquetas. Los pagos mensuales mantienen el día elegido, ajustándolo al último día de los meses más cortos. Los vencimientos de hoy se muestran aparte porque el saldo calculado ya incluye los movimientos registrados de hoy; los vencidos no entran en la previsión hasta que actualices su fecha. Brújula no detecta facturas, no concilia las previsiones con las importaciones ni modifica los movimientos registrados. La previsión depende de los conceptos que introduzcas.

Si no se pueden leer los datos privados de planificación, la previsión se indica como no disponible, sin presentar una lista vacía ni importes calculados como si no hubiera compromisos. El aviso explica cómo recuperar los datos.

El alta y la edición se realizan en un diálogo. Pulsa **Cancelar**, **Cerrar** o Escape para volver a la previsión; si has cambiado el formulario, Brújula pregunta antes de descartar los cambios.

En un concepto mensual, deja vacío **Día del mes** para mostrar un botón de destellos que propone el día de **Próxima fecha**. Revisa su explicación y actívalo para completar el borrador. Cambiar la fecha nunca sustituye un día introducido. Por ejemplo, una fecha de febrero en día 28 no determina si el contrato corresponde al 28, 29, 30 o 31: conserva el día recurrente real. La propuesta se calcula localmente, sin IA ni consultas externas, y no guarda el concepto.

Los totales de 30/90 días también incluyen estimaciones de préstamos activadas expresamente en [Patrimonio](Patrimonio). No registres otra vez esas cuotas como conceptos manuales. Las estimaciones suponen condiciones constantes; una fecha vencida de préstamo activo deja la previsión no disponible hasta revisarla. La conciliación manual vincula un registro del préstamo con un movimiento bancario existente sin duplicar su cargo; no actualiza automáticamente la próxima fecha prevista.

## Lee los intervalos del Resumen

**Resumen → Resumen** combina una fotografía actual con actividad fechada expresamente; no aplica un filtro histórico único a toda la pestaña.

- Los saldos, el patrimonio, la composición y las posiciones abiertas muestran el estado actual o los últimos cierres disponibles. Los dividendos registrados son información histórica, no una cantidad adicional que se sume al patrimonio.
- Las tarjetas de efectivo muestran el mes actual hasta hoy y comparan los mismos días naturales transcurridos del mes anterior. Las gráficas abarcan seis meses naturales; la variación del saldo es **entre cierres visibles**, no desde el saldo anterior al inicio de todo el intervalo.
- Si faltan datos de efectivo o tipos de cambio necesarios, el flujo no se presenta como positivo ni como cero: un aviso explica que no está disponible.
- **Actividad de compra** abarca seis meses naturales, incluido el actual. Su media divide las compras registradas entre seis; no es una previsión de un mes completo ni rentabilidad de las inversiones.
- **Mayor gasto por etiqueta** abarca tres meses naturales. **Media observada** divide el gasto neto registrado entre tres, incluido el mes actual, que puede estar incompleto. La falta de registros no demuestra gasto real cero. Las fechas y la explicación también se aplican a la media mensual de cada etiqueta.
- La evolución inversora muestra los cierres disponibles en su periodo histórico guardado. Ajústalo en **Resumen → Mercado**; el histórico disponible puede acortar el intervalo. Esto no cambia las ventanas de efectivo ni de gasto del Resumen.

**Últimos movimientos** muestra hasta cinco registros con fecha hasta hoy, sin filtro de fecha inicial. Los registros futuros siguen guardados en **Movimientos** y aparecen en un aviso separado con su número y la fecha más próxima; no desplazan a los recientes. Si todos tienen fecha futura, el estado vacío explica que no hay movimientos fechados hasta hoy. Estos registros no son los compromisos manuales de **Previsión de efectivo**.

## Planifica mes a mes

La pestaña **Planificador mensual** muestra un calendario de 12 meses del año que elijas. Cada mes indica el gasto medio, la inversión media y los ingresos medios, las tres etiquetas donde más dinero se va, el margen previsto (ingresos − gasto − inversión neta) y una barra que compara su gasto con el del mes más caro del año. Los meses ya vividos muestran además lo que ocurrió, cómo se compara con la media, en qué se gastó más y sus mayores salidas de dinero; los meses futuros muestran las mayores salidas del mismo mes en años anteriores. Si una lista tiene más de tres registros, pulsa **Ver lista** para consultarla en un diálogo; estas selecciones no incluyen necesariamente todos los movimientos del mes. Los ingresos incluyen los dividendos, que se indican aparte. Si un mes no tiene movimientos clasificados, se estima con las entradas y salidas de efectivo sin clasificar y se marca con ~; asignar una clase económica a las etiquetas da cifras exactas.

El planificador se carga al abrirlo por primera vez. Si cambias de pestaña durante la carga, se reanuda al volver. Si falla la carga, pulsa **Reintentar**; cambiar de pestaña no descarta un filtro de etiquetas sin terminar.

Despliega la explicación de los cálculos para leerla junto al planificador y sus avisos.

El resumen, calendario, pasado y estacionalidad usan la moneda de la cartera, con referencias históricas convertidas en sus fechas. La vista **Futuro** valora los compromisos nominales con el último cambio adecuado como estimación. No se predicen tipos futuros.

La **provisión estacional** estima cuánto reservar al mes repartiendo en doce meses los excesos previstos sobre el gasto típico. Si no hay datos suficientes aparece un guion, no la afirmación de que no existen picos; incluso cuando hay una estimación, los gastos futuros pueden diferir.

Cada mes promedia el mismo mes del calendario en años anteriores, de modo que se conservan los gastos estacionales. Elige **Histórico usado** (12 meses, 2 años o 3 años; también 5 o 10 años cuando el historial completo disponible lo permite): se recomiendan tres años porque suaviza los eventos puntuales sin mezclar hábitos antiguos. Las opciones de 5 y 10 años no se muestran si faltan meses completos. Con menos histórico, Brújula usa el disponible e indica cuántos meses ha usado. Si un mes no tiene histórico, se muestra el mes típico. Solo cuentan los meses completos con movimientos clasificados; se omiten el mes en curso y el primer mes de datos importados. Asigna una clase económica a tus etiquetas en **Preferencias → Etiquetas** para obtener cifras con sentido. Las medias son estimaciones, no garantías ni asesoramiento financiero.

En **Preferencias → Etiquetas**, cada etiqueta puede activar **Excluir del planificador mensual**. Los movimientos que tengan esa etiqueta quedan fuera de las cifras históricas y reales del planificador. La etiqueta y sus movimientos siguen disponibles en el resto de la aplicación; la exclusión solo afecta a este planificador y se puede revertir cuando quieras.

Para gastos recurrentes que solo deben aparecer una vez en un resumen —por ejemplo, una hipoteca mensual— activa **Una salida por resumen** en la misma fila. **Salidas recurrentes estimadas** muestra cada etiqueta por separado: suma sus pagos dentro de cada mes, calcula la media histórica y usa la descripción del movimiento más reciente. El valor lleva `≈` para dejar claro que es una estimación, no un pago futuro exacto. Las demás operaciones aparecen por separado en **Salidas históricas de referencia**. En un mes real se muestra el total mensual completo. Si un mes contiene varias coincidencias de la misma etiqueta, Brújula muestra una advertencia para revisar posibles pagos duplicados o cargos excepcionales; todos siguen incluidos en medias y totales.

Las etiquetas nuevas se consideran repetibles de forma predeterminada. Brújula no activa esta opción por el nombre de la etiqueta, porque incluso una hipoteca puede tener un ajuste, una regularización o un cobro excepcional que deba conservarse. Activa **Una salida por resumen** de forma explícita solo para los conceptos que quieras tratar así en el planificador.

La exclusión y la salida única son privadas para cada usuario y cartera en este navegador. Al renombrar o fusionar etiquetas, ambas opciones pasan a la etiqueta resultante; en una fusión se conserva la opción si cualquiera de las dos la tenía. Al eliminar una etiqueta también se eliminan sus opciones aquí. Estas preferencias no se sincronizan con otros navegadores o dispositivos, por lo que debes revisarlas por separado. Si se interrumpe un cambio de etiqueta, utiliza **Reintentar lo pendiente**; se conservan los cambios ya guardados.

**Flujo neto no equivale a ahorro personal.** También incluye compraventas de valores, ingresos y reintegros.

Elige **Periodo de análisis** para cambiar la actividad, el gasto por etiqueta, el análisis personal y el intervalo del gráfico de saldo de efectivo. Por defecto, la actividad muestra **En lo que va de año**, salvo que se restaure una elección anterior. La selección es independiente de los filtros de movimientos; las fechas visibles indican el intervalo de esta vista. Las comparaciones de mercado y los gráficos de evolución de cartera conservan sus propios controles de periodo.

**En lo que va de año** abarca desde el 1 de enero hasta hoy. Los periodos de 3, 6 y 12 meses y de 2 y 5 años incluyen el mes natural actual; sus fechas exactas aparecen junto al selector. También puedes elegir el mes anterior completo. Del 1 al 15 de enero aparece un acceso opcional a los últimos 12 meses para obtener más contexto. Esta vista ofrece hasta cinco años; para consultar todo el historial usa **Movimientos**. El periodo afecta a la actividad, no cambia los datos guardados ni el saldo actual de la cartera.

Usa **Filtrar por etiqueta** para elegir una o varias etiquetas existentes en las sugerencias; puedes escribir términos separados por comas. Usa las flechas y Enter para elegir una sugerencia. Cada selección aparece como un filtro que puedes quitar por separado. Si eliges varias etiquetas, se incluyen únicamente los movimientos que tengan todas ellas, contando cada movimiento una sola vez en los totales. Para ver movimientos sin asignación, elige **Sin etiqueta**: sustituye las etiquetas seleccionadas y, al elegir una etiqueta, se desactiva. Sin filtros se incluye toda la actividad registrada del periodo. Las entradas y salidas incluyen tanto los movimientos anteriores a un cierre de efectivo como los posteriores; cada movimiento sigue la convención bruta o neta de su cuenta en esa fecha.

El filtro también decide qué tarjetas de límites mostrar, pero no cambia su cálculo: cada límite sigue incluyendo todo el gasto de su propia etiqueta, aunque los movimientos no tengan las demás etiquetas seleccionadas.

**Efectivo total calculado al cierre de cada mes** siempre muestra toda la cartera, no un subtotal por etiquetas. El alcance aparece justo encima del gráfico: los filtros de etiquetas cambian las entradas, salidas y flujo neto, pero no la línea de saldo. Cada cuenta usa su último cierre en ese momento y los movimientos posteriores; sin cierre, parte de 0 EUR estimados. El punto del mes en curso llega hasta la fecha final mostrada, no hasta un cierre de mes futuro.

Si un saldo mensual no está disponible, el siguiente no muestra una variación mensual calculada sobre un mes anterior distinto. Si fallan las etiquetas, la actividad filtrada deja de mostrarse, pero el saldo de toda la cartera sigue disponible cuando sus propios datos permiten calcularlo.

El resumen del saldo muestra el saldo anterior al inicio del intervalo y el de su final. La variación **en el periodo** resta esos dos saldos e incluye el cambio del primer mes, también cuando solo eliges un mes. No resta el primer cierre mensual visible. El historial anterior forma parte del saldo inicial; las conciliaciones y los cambios de divisa pueden hacer que la variación difiera del flujo neto. Si falta un saldo extremo o un cambio necesario, la variación queda no disponible: no se sustituye por un cierre posterior ni por cero.

Pasa el ratón por una barra de entradas/salidas o enfoca un punto del saldo para consultar el mes y el importe en la moneda de presentación elegida. Los huecos se mantienen cuando no se puede calcular un saldo.

Si no se pueden cargar las etiquetas, los flujos filtrados y el desglose no están disponibles, en lugar de mostrarse como cero. Usa **Reintentar en Movimientos** para abrir el reintento de carga de etiquetas. Quita los filtros seleccionados para ver la actividad sin filtro mientras resuelves el error. Si no se carga el efectivo, los totales de actividad y los gráficos quedan pendientes; las fechas del periodo seleccionado siguen siendo válidas.

Abre **Gasto por etiqueta** para ver en qué se va el dinero del periodo. La cabecera resume tres cifras:

- **Consumo y salidas sin clase**: consumo neto de devoluciones más las salidas que aún no tienen clase económica. En EUR, coincide con el **Consumo registrado** del análisis personal cuando todas las salidas están clasificadas.
- **Otras salidas clasificadas**: incluye compras de valores, traspasos, amortización de deuda e impuestos de inversión. No son consumo; los impuestos sí son un coste. Se listan aparte en un bloque plegado.
- **Sin clase económica**: salidas que todavía no se pueden distinguir y que se cuentan como gasto por prudencia. Usa **Clasificar etiquetas** para ir a **Preferencias → Etiquetas** y asignarles una clase.

La clasificación es la misma que la del análisis personal: primero tus excepciones, después la clase económica de las etiquetas y, por último, el tipo de movimiento. Cada importe usa el efectivo del movimiento, con comisiones e impuestos según la convención bruta o neta de su cuenta. Una entrada en una etiqueta de consumo se trata como devolución y resta su gasto; las entradas sin clase nunca se interpretan como devoluciones. Si una etiqueta queda sin gasto neto, no aparece.

La comparación usa el mismo tramo del calendario del periodo anterior, no el mismo número de días: del 1 al 26 de noviembre se compara con el 1 al 26 de octubre, un mes completo con el mes completo anterior y **En lo que va de año** con el mismo tramo del año pasado. **Lo que más sube** destaca hasta tres etiquetas con mayor aumento en euros respecto a ese tramo. Usa **Ordenar por** para ver primero el mayor gasto (opción inicial), la mayor subida, el mayor número de salidas o las etiquetas de la A a la Z. El filtro de la cabecera también controla este desglose y las tarjetas de límites. Usa **Limpiar etiquetas** para recuperar las tres vistas completas.

Si hay más de nueve etiquetas con gasto, usa las flechas bajo las tarjetas para recorrer las páginas. El resumen, las comparaciones y los porcentajes siguen contando todo el periodo filtrado, no solo la página visible. Al cambiar el orden, el periodo o los filtros se vuelve a la primera página.

Un movimiento con varias etiquetas aparece en cada una de las que coincidan, por lo que los importes por etiqueta no se deben sumar. El porcentaje se calcula sobre **Consumo y salidas sin clase**, que cuenta cada movimiento una sola vez. Si las clases económicas todavía se están cargando o no se pueden leer, Brújula no adivina: muestra todas las salidas como **Salidas sin clasificar** y lo indica con un aviso. **Ver en Movimientos** abre la lista con ese periodo y etiqueta aplicados; en **Análisis del periodo** puedes ordenar el desglose por volumen, flujo neto absoluto, número de movimientos o nombre.

En el resumen, el porcentaje con flecha del widget de gasto por etiqueta compara el gasto neto con el periodo comparable anterior; su tooltip indica las fechas y el importe anterior. El otro porcentaje es la parte de **Consumo y salidas sin clase** correspondiente a la etiqueta. La longitud de la barra compara su importe con la etiqueta de mayor gasto (100 %; ancho mínimo visual del 4 %).

## Corrige el efectivo disponible

Consulta el [saldo estimado tras cada movimiento](Carteras#consulta-el-saldo-estimado-tras-cada-movimiento) de la cartera activa en **Movimientos**.

Propietarios y editores pueden pulsar **Editar saldo** en la tarjeta **Efectivo disponible**, introducir el saldo real en la moneda mostrada en el diálogo y guardar. Si la cartera combina cuentas, primero elige la cuenta e introduce su saldo, no el total combinado. Guardar el mismo importe no crea ningún registro. **Cancelar**, **Cerrar** o Escape descartan la edición sin guardar.

Guardar un importe distinto registra un cierre de hoy que incluye los movimientos hasta hoy. Conserva la convención de importes brutos o netos de esa cuenta (brutos por defecto), no modifica movimientos y mantiene los cierres anteriores en el registro. Usa **Conciliar efectivo** para elegir una fecha anterior o cambiar la convención. Si no se puede confirmar el guardado, recarga el efectivo y revisa el registro antes de reintentar.

**Conciliar efectivo** abre un diálogo donde indicas el saldo del extracto, la fecha y la convención bruta o neta. Revisa la confirmación antes de guardar; Cancelar, Cerrar o Escape pregunta antes de descartar un formulario modificado.

## Clasifica con etiquetas

La clase económica pertenece a la etiqueta, no a cada movimiento. En **Preferencias → Etiquetas**, asigna a cada etiqueta una clase: consumo, ingreso, inversión, renta de inversión, transferencia propia, principal de deuda o impuestos de inversión. Todos los movimientos con esa etiqueta se clasifican igual, en todas las carteras. La dirección del efectivo sale siempre del propio movimiento, así que un reembolso etiquetado como consumo sigue reduciendo el gasto.

El principal recibido o devuelto no es ingreso ni consumo. La cifra de deuda del periodo es el efectivo de las entradas menos el de las salidas clasificadas así: **no es el saldo pendiente**. Usa la clase solo cuando todo el efectivo del movimiento corresponda a principal, sin intereses ni comisiones mezclados. Los impuestos de inversión se muestran como salidas menos devoluciones, separados de las compras y del consumo. No ajustan automáticamente la rentabilidad, la renta ni el excedente registrado: revisa su naturaleza y evita contar dos veces retenciones ya incluidas en otra operación. Para una cuota con principal e intereses, no asignes una clase única como si fuera un desglose: conserva la limitación hasta disponer de importes verificables y un desglose compatible.

Para aprovechar un desglose verificable, abre **Patrimonio → Préstamos y amortización**, registra el capital, los intereses y los gastos en el historial y concilia ese registro con su movimiento bancario. Cuando la conciliación sigue vigente y el desglose no es estimado, Brújula cuenta el capital como deuda y los intereses y gastos como consumo, sin duplicar el movimiento. Las excepciones individuales prevalecen y sustituyen el desglose completo.

Un reintegro con una etiqueta vinculada a un préstamo que no tenga conciliación válida o tenga un desglose estimado queda pendiente de revisión y se excluye del consumo, los límites y el planificador; no se presupone que todo sea gasto. Revisa si corresponde realmente al préstamo: si tiene otra finalidad, puedes cambiar sus etiquetas o asignar una excepción individual. Estas exclusiones pueden hacer parciales las comparaciones y previsiones. El margen del planificador no incluye los flujos de principal y no representa el efectivo disponible.

En **Análisis personal → Excepciones**, elige **Todos los movimientos** y busca la cuota para consultar sus componentes registrados. El desglose se mantiene sin guardar nada. Solo si necesitas tratar de otra forma el movimiento completo, abre **Cambiar clasificación**, elige expresamente su clase y guarda la excepción: esta sustituye el desglose para todo el movimiento. El aviso de importes parciales ofrece **Ir a patrimonio** para revisar los préstamos.

Sin clase económica, una etiqueta es neutra para el análisis personal. Los límites de gasto sí cuentan sus pagos salientes, porque la etiqueta ya indica la finalidad del pago.

Si un movimiento tiene etiquetas con clases distintas, por ejemplo *supermercado* (consumo) y *bróker* (transferencia propia), queda en **conflicto**: no cuenta en el análisis ni en ningún límite hasta que lo resuelvas. Procura una sola clase por movimiento: deja la clase en las etiquetas que describen la finalidad y las etiquetas descriptivas sin clase. Cuando un movimiento necesite de verdad un trato distinto, añade una excepción.

## Consulta el análisis personal opcional

Abre **Análisis personal · opcional** para ver los ingresos, el consumo y su **excedente registrado** del periodo seleccionado.

| Cifra | Significado |
| --- | --- |
| Excedente registrado | Ingresos registrados menos consumo clasificado. |
| Inversión neta | Compras menos ventas de inversión, separadas del consumo. |
| Cobertura | Clasificación de los registros disponibles; no demuestra que estén todas las cuentas del hogar. |

El análisis muestra también las rentas de inversión, las transferencias propias y cuántos movimientos del periodo no tienen clase económica. La deuda y los impuestos de inversión aparecen solo cuando hay movimientos de esas clases en el periodo y los filtros seleccionados. Las transferencias propias no inflan ingresos ni consumo. La falta de datos o la ambigüedad producen cifras parciales o no disponibles, nunca ceros. Los movimientos se registran en EUR; si cambias la moneda de presentación, los totales históricos usan el cambio de cada fecha.

## Resuelve conflictos con excepciones

**Excepciones** muestra primero los conflictos de etiquetas y después las excepciones. Elige **Todos los movimientos** y busca por fecha, descripción, tipo, identificador o etiqueta para clasificar cualquier movimiento, incluso fuera del periodo y los filtros del panel. En cada movimiento, elige su clase económica y la dirección del efectivo y pulsa **Guardar excepción**; elige **Excluir del análisis** para dejarlo fuera. **Quitar excepción** recupera la excepción heredada o la clase de las etiquetas. Las excepciones de la cartera activa prevalecen sobre las heredadas y las clases de etiquetas; nunca cambian movimientos ni etiquetas.

Los resultados se actualizan al dejar de escribir; pulsa Enter para actualizarlos sin esperar. La búsqueda no modifica las otras secciones del panel.

La [revisión de efectivo](Mercado-y-asistente#cómo-se-conectan-las-clasificaciones) reutiliza estas excepciones, incluidas las de las fuentes en carteras vinculadas, para explicar propuestas de tratamiento de rentabilidad. No sobrescribe el análisis personal ni un tratamiento de rentabilidad guardado. Si la dirección de una excepción contradice el tipo original del movimiento, pide revisión en lugar de proponer un tratamiento.

## Define límites mensuales de gasto por etiqueta

1. Crea la etiqueta en **Preferencias → Etiquetas** y asígnala a los movimientos correspondientes.
2. Abre **Finanzas personales**. Cuando ya tengas límites activos por etiqueta, **Límites de gasto por etiqueta** aparece abierto por defecto para mostrar su estado; si todavía no tienes límites, permanece plegado. Puedes desplegarlo o plegarlo en cualquier momento y Brújula recuerda tu elección durante la sesión.
3. En cada tarjeta actual, usa la chincheta de la esquina superior derecha para fijar o permitir la actualización automática del límite; el icono relleno y resaltado indica que está fijado. Para añadirlo, pulsa **Nuevo límite**; para cambiarlo, pulsa **Editar** en su tarjeta. El diálogo permite elegir una etiqueta guardada e introducir un límite mensual positivo en la moneda de la cartera. Guardar una etiqueta que ya tiene límite sustituye su importe. Los cambios se aplican al mes en curso al momento.
   Para quitar un límite, pulsa **Eliminar** en su tarjeta y confirma en el diálogo de la aplicación. Cancela para mantenerlo sin cambios. En modo local, la etiqueta permanece excluida de los cálculos automáticos de esta cartera: despliega **Excluidas de los cálculos automáticos** y pulsa **Permitir cálculo** para incluirla de nuevo, o guarda un límite nuevo.
4. Despliega **Cálculos automáticos** para recalcular el plan del mes en curso, incluidas las etiquetas ocultas por el filtro:
   - **Calcular límites de este mes** promedia el límite efectivo de cada etiqueta activa en los seis meses completos anteriores al mes actual. Se cuentan los límites heredados; se excluyen los meses sin un límite aplicable a esa etiqueta. Una etiqueta sin historial de límites recibe en su lugar una estimación según su gasto. Se respetan las exclusiones.
   - **Estimar este mes según el gasto** fija el límite de cada etiqueta en su consumo medio mensual de esos seis meses. Los meses sin gasto cuentan como 0 EUR, para repartir los gastos ocasionales, pero solo desde el mes de tu primer movimiento registrado; se excluyen los meses con datos parciales o no disponibles. Las etiquetas sin datos mantienen su límite.

   Los resultados se redondean a céntimos y sustituyen al momento los límites del mes en curso: se actualiza cada límite no fijado, se añaden las etiquetas que falten y los límites fijados mantienen su importe.
5. La chincheta rellena y resaltada mantiene un límite sin cambios en los cálculos automáticos; vuelve a pulsarla para permitir que lo actualicen. Aun así puedes editar manualmente el importe de un límite fijado.

Los límites solo cubren el último mes del periodo seleccionado, hasta la fecha final visible. Los meses pasados son de solo lectura; los siguientes heredan el plan actual y sus límites fijados hasta que los cambies.

El resumen cuenta los límites de las etiquetas seleccionadas. Distingue los límites superados, los que siguen dentro del presupuesto y los gastos parciales o no disponibles. La leyenda destaca los límites confirmados que alcanzan al menos el 80 %, sin redondear para decidir el aviso. Usa **Ordenar por** para ver primero los superados (por defecto, del mayor al menor exceso), ordenar por porcentaje utilizado o por etiqueta de la A a la Z. Cada tarjeta muestra cuánto has gastado, el límite, el porcentaje utilizado y cuánto queda o se ha excedido. «Límite según gasto» y «Límite promedio» identifican el origen y los meses usados para calcular el límite, no el periodo del gasto mostrado. Un gasto parcial no se trata como un resultado confirmado. **Sin etiqueta** no tiene tarjeta de límite.

Por defecto, **Ocultar sin gasto** oculta las tarjetas cuyo gasto confirmado es cero. Desactívalo para verlas o gestionarlas; tu elección se recuerda durante la sesión. Los gastos parciales o no disponibles siguen visibles. El recuento de tarjetas refleja ambos filtros, mientras que el resumen sigue incluyendo los límites de las etiquetas seleccionadas, incluso si sus tarjetas están ocultas.

Al cambiar este filtro, ordenar o paginar, la sección se actualiza sin bloquear el resto de la pantalla. Si tarda, muestra **Actualizando límites…** junto a los controles; las tarjetas anteriores permanecen visibles hasta que llegan los resultados.

La cantidad de tarjetas por página se adapta al espacio disponible para completar las filas cuando quedan más límites. La última página puede quedar incompleta.

El filtro cambia las tarjetas visibles, no los importes. Cuentan el consumo y los pagos etiquetados sin clasificar; los reembolsos de consumo reducen el gasto. Se excluyen las inversiones, las transferencias, otras clases explícitas y los cobros sin clasificar. Los conflictos quedan fuera hasta que los resuelvas. Un pago con varias etiquetas puede contar en varios límites, así que no sumes los importes de las tarjetas. Las carteras vinculadas reutilizan las excepciones de origen salvo que tengan una propia; las preferencias de origen no cambian.

Los planes por etiqueta se guardan con la cartera activa en la base de datos local del navegador. Las copias JSON y las instantáneas cifradas de Drive conservan las decisiones de edición, fijación y exclusión, no los importes calculados automáticamente. Los límites antiguos sin decisiones identificadas se tratan como automáticos: permanecen en el historial local, pero no se incluyen en las nuevas copias. Tras restaurar, vuelve a calcular los importes automáticos. Las copias anteriores de Drive no se modifican.

Las copias JSON con estas decisiones usan al menos la versión 15; actualiza todos los dispositivos antes de compartirlas. Las copias versión 11 y posteriores anteriores incluyen historial mensual, fijaciones y procedencia de promedios; la versión 10 no incluye esos metadatos. La versión 9 traslada sus límites al mes actual y al siguiente, sin inventar historial anterior. Las versiones anteriores no contienen límites por etiqueta. Al restaurar una copia JSON versión 10 o posterior se sustituyen los meses incluidos y se conservan los demás. Renombrar o eliminar una etiqueta actualiza los planes del mes actual y los futuros, pero mantiene intacto el historial pasado.

## Protege tus preferencias

Las excepciones son privadas de tu usuario y cartera; se guardan en la base de datos y en las copias cifradas de Drive. El JSON de cartera no las incluye: puedes exportarlas por separado en **Preferencias → Datos y copias**. Las clases económicas de las etiquetas son privadas de tu usuario y se comparten entre tus carteras; se incluyen en las copias JSON de Brújula desde la versión 12. Los límites mensuales por etiqueta son datos de cartera y se incluyen en las copias compatibles de Brújula.

Las reglas de nombre exacto, los presupuestos por categoría, los pagos recurrentes y la comparación de periodos se han retirado: las clases de etiqueta y los límites de gasto por etiqueta los sustituyen. Las clasificaciones de movimientos anteriores se conservan como excepciones.
**Relacionado:** [Combinación de carteras](Carteras) · [Privacidad y copias](Privacidad-y-copias)
