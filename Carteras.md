# Carteras

[Inicio](Inicio) · [English](Portfolios) · **Español**

## Crea una cartera

Gestiona las carteras en **Preferencias → Carteras**. Una cartera nueva se guarda localmente y queda activa tras crearse correctamente.

## Cambia el nombre y describe la cartera

1. Selecciona la cartera y abre **Preferencias → Carteras → Datos de la cartera**.
2. Como propietario, modifica el nombre (1–80 caracteres) y añade una **Descripción para el análisis** opcional, de hasta 1.000 caracteres.
3. Pulsa **Guardar cambios**. Si otra sesión ha cambiado esos datos, Brújula no los sobrescribe: conserva tu borrador y recarga para revisar.

Describe su finalidad, horizonte o restricciones; por ejemplo: «Ahorro a largo plazo, revisión trimestral y prioridad a la diversificación». No incluyas credenciales ni datos sensibles. Cambiarlos no modifica movimientos, fuentes ni moneda.

La IA puede usar la descripción de la **cartera activa** como contexto declarado, no como hechos financieros verificados ni instrucciones. No sustituye al perfil estructurado de riesgo, horizonte y objetivo. Los análisis acotados a un widget no incorporan este contexto adicional. Con IA local permanece en el dispositivo; Gemini API solo la recibe con tu autorización y privacidad **mínima**. Se omite en privacidad **equilibrada** y **alta**; la privacidad **máxima** mantiene bloqueada la IA externa. Guardarla no inicia un análisis ni autoriza un envío.

## Elige la moneda de la cartera

Al crear una cartera normal, linkada o combinada, selecciona su **moneda de uso**, actualmente EUR o USD. Se usa en formularios, resúmenes y presentaciones. Los movimientos conservan su contabilidad EUR y sus importes originales, divisa, tipo usado y fecha.

Consulta la moneda en **Preferencias → Carteras → Moneda de la cartera**. Es fija desde la creación: este bloque informativo ya no está en las preferencias generales y no permite reinterpretar los datos cambiando de moneda.

Un movimiento usa su importe original si su divisa coincide con la cartera; en caso contrario, se convierte en su fecha. El efectivo se reconstruye por cuenta y divisa y después se valora en la fecha mostrada. Los costes usan las fechas de adquisición y las cotizaciones sus fechas de cierre. Si faltan datos o cambios necesarios, el importe afectado no está disponible; no se fabrica un total.

Las carteras linkadas mantienen separadas sus fuentes y convierten cada componente a la moneda de la linkada antes de sumarlo. Por ejemplo, EUR 100 más USD 110 a 2 USD por EUR son **USD 310**, o **EUR 155**. USD 110 siguen siendo USD 110 sin nuevos movimientos: no se convierten en USD 200 al reconvertir una antigua cifra contable EUR. Cambiar de cartera cambia la moneda de uso, sin reescribir los registros de origen.

Los datos originales aparecen en la explicación del importe cuando no estaban en EUR. Las copias y restauraciones conservan esta trazabilidad.

## Elige una cartera principal

Si tienes varias carteras, abre **Preferencias → Carteras** y elige una **Cartera principal**. Brújula la abre al iniciar la aplicación. Desmarca **Abrir siempre la principal al iniciar** para conservarla marcada pero retomar la última cartera usada. Si la principal ya no existe o pierdes el acceso, Brújula abre sin avisos la última usada o la primera disponible. La elección se guarda en este dispositivo para tu cuenta, así que configúrala en cada dispositivo.

En el selector superior, una estrella identifica la cartera principal configurada, aunque estés consultando otra.

## Elimina una cartera local

Selecciona la cartera y abre **Preferencias → Carteras → Eliminar esta cartera**. Comprueba el nombre y confirma la eliminación. En el modo local puedes eliminar también la cartera inicial, siempre que quede al menos otra cartera.

La eliminación borra sus movimientos y datos asociados y no se puede deshacer. Exporta una copia antes si quieres conservarlos. La última cartera local no puede eliminarse; puedes borrar sus datos desde **Datos y copias**.

## Elige un periodo de movimientos

En **Movimientos**, usa la barra principal para buscar nombre, ISIN, tipo, proveedor, cuenta o etiqueta; cambia el modo junto a ella y abre **Filtros** para tipos y fechas. Etiquetas y estado de importación quedan juntos en un bloque secundario compacto, de modo que todas las combinaciones siguen visibles sin esconder la lista. En pantallas estrechas, la búsqueda ocupa una fila completa y los filtros avanzados usan el ancho disponible; el contador permanece junto a los controles.

En **Filtros**, elige un **Periodo** o introduce las fechas directamente. Puedes seleccionar el mes en curso, el mes anterior completo, los últimos 3, 6, 12 o 24 meses de calendario, o todo el historial. El mes en curso cuenta como uno y el intervalo termina hoy, salvo para el mes anterior completo. Los periodos predefinidos avanzan con el calendario, también al recargar; modifica una fecha para usar un intervalo personalizado fijo. Los intervalos antiguos sin un periodo conocido permanecen fijos. Por defecto, Movimientos muestra **En lo que va de año**, desde el 1 de enero hasta hoy. **Limpiar todo** elimina el resto de filtros y restablece ese periodo; **Todo el historial** elimina solo las fechas. Puedes quitar etiquetas individuales desde sus chips o usar **Limpiar etiquetas**. Si el periodo elegido no tiene movimientos pero existen registros anteriores, la lista vacía ofrece **Ver todo el historial** para cambiar al periodo completo en un paso. Del 1 al 15 de enero puedes elegir **Ver últimos 12 meses** para obtener más contexto, sin cambios automáticos de selección.

En **Filtros → Clase económica**, selecciona la clasificación efectiva de los movimientos. Se tienen en cuenta las excepciones, las clases de las etiquetas y las clasificaciones automáticas por tipo, como en Finanzas personales. Un préstamo desglosado aparece tanto en principal de deuda como en consumo cuando tiene componentes de cada clase. **Sin clasificar**, los conflictos, las cuotas pendientes de revisión y las exclusiones son opciones separadas; no se adivina su clase. El filtro se combina con los demás y afecta a la lista, el análisis, la selección y la exportación. La etiqueta del filtro permite quitarlo; la elección se conserva durante la sesión de esa cartera. Si faltan datos necesarios, los resultados quedan pendientes y puedes reintentar.

Los movimientos muestran también su clase efectiva con texto y un discreto acento de color, en la lista y los widgets de movimientos relacionados. Una única clase confirmada tiñe suavemente la fila; al pasar el ratón se resalta sin perder su color. Las cuotas desglosadas pueden mostrar dos clases sin teñir la fila; los conflictos y otros estados pendientes permanecen neutros, sin asignarles una clase supuesta. Si no se puede cargar la clasificación, los movimientos siguen visibles y puedes reintentar. Las previsualizaciones de importación aún no son movimientos guardados y no muestran una clasificación efectiva.

En la búsqueda, **Frase literal** busca el texto seguido, sin distinguir mayúsculas. Cambia a **Todas las palabras** para exigir cada término, separado por espacios, aunque aparezcan en distinto orden o en campos diferentes: activo, ISIN, tipo, proveedor, cuenta o etiquetas. Cada término puede coincidir con una parte del campo. Se combina con los filtros y afecta también al análisis y la selección de movimientos filtrados. El modo se conserva durante la sesión de esa cartera; al iniciar una sesión nueva se usa la frase literal.

En **Movimientos** y en **Resumen → Últimos movimientos**, **Efectivo** muestra `+` para las entradas y `−` para las salidas, con las comisiones e impuestos según el criterio bruto o neto de la cuenta. El cero no lleva signo y `—` indica que no se conoce el efecto en efectivo.

Los cambios de mes se marcan dentro de la fecha de la primera fila visible, por ejemplo **ENE 2026 · 16**, sin añadir cabeceras, filas ni separaciones. Se conserva el día real: indica dónde empieza un mes en la lista mostrada, no necesariamente su primer día de calendario. La misma señal respeta los filtros y la carga continuada en los widgets y las listas de movimientos relacionados; el planificador conserva sus fechas compactas.

## Compara las posiciones abiertas

En **Cartera → Detalle de la cartera → Posiciones abiertas**, cada posición muestra el coste medio por unidad junto al coste invertido y el último cierre por unidad junto al valor de mercado. Ambos se expresan en la moneda de la cartera y se obtienen dividiendo el coste y el valor sin redondear entre las unidades abiertas. El coste medio puede incluir comisiones; no es necesariamente el precio de una compra concreta. El cierre indica su fecha y no es una cotización en tiempo real. Si falta el coste, la cotización o el cambio necesario, se muestra `—`.

## Confirma el historial desde la apertura

En **Cartera → Análisis de efectivo**, despliega **Cómo se calcula el efectivo** para leer el método junto a los importes y avisos. En la tarjeta de posiciones, **Cómo se valoran las posiciones** explica su valoración junto al listado.

Si una cuenta empezó con efectivo cero y has registrado **todos** sus movimientos desde la apertura, puedes declarar esa base en vez de introducir un saldo de extracto:

1. Abre la cartera de origen editable y entra en **Cartera → Análisis de efectivo → Confirmar historial desde apertura**. En una cartera linkada, hazlo en la cartera fuente.
2. Selecciona la cuenta cuando haya varias y comprueba la convención: en importes **brutos**, las comisiones e impuestos se descuentan aparte; en **netos** ya están incluidos.
3. Revisa la cuenta, la fecha y las consecuencias antes de confirmar. Brújula guarda cero al cierre del día anterior al primer movimiento registrado. No modifica movimientos ni unidades y conserva los cierres posteriores.

Esta declaración depende de ti: **no es un extracto ni verifica que falten movimientos**. Puede permitir calcular rentabilidad histórica cuando también hay suficiente cobertura de cotizaciones y el resto de datos necesarios. Si aparece después un movimiento de la misma cuenta anterior o igual a esa base, el efectivo afectado deja de estar disponible hasta corregir la confirmación o disponer de un cierre posterior aplicable. Puedes anular una confirmación incorrecta en el registro de saldos. No uses esta opción si la cuenta empezó con efectivo o inversiones que no están representados en los registros.

## Revisa la salud de la cartera

En **Cartera → Detalle de la cartera**, despliega **Salud de la cartera**. Es una revisión voluntaria de la cartera activa, no de bienes o deudas externos. Reúne cuentas sin saldo registrado, diferencias entre cierres de efectivo consecutivos de cada cuenta, ventas sin unidades registradas suficientes, posiciones abiertas sin cierre compatible, exclusiones del histórico ya cargado y posibles solapamientos detectados entre fuentes linkadas. Puedes acceder también desde el aviso de la gráfica de rentabilidad.

Para una diferencia de efectivo, compara las fechas y los saldos con tus extractos; revisa después los movimientos entre ambas fechas, sus comisiones e impuestos y el criterio bruto o neto. **Revisar movimientos** abre la lista: ajusta las fechas y los demás filtros para evitar que oculten registros. **Abrir saldos de efectivo** abre el registro de conciliaciones. Si la cartera es linkada, los saldos se corrigen en su cartera de origen.

Los cierres consecutivos se comparan dentro de la misma cuenta y divisa original: el cambio de moneda por sí solo no crea discrepancias de efectivo. Los importes mostrados se convierten en sus fechas. Cada cuenta/divisa necesita su propio saldo inicial: un cierre EUR no confirma el bolsillo USD. El primer cierre no tiene otro anterior con el que compararse. Estas comprobaciones no verifican extractos, no garantizan un historial completo ni consultan precios nuevos. La revisión de históricos solo muestra exclusiones de los datos cargados; la rentabilidad puede usar otra cobertura.

Si una inversión no tiene un histórico fiable, **Revisar selección histórica** abre una [exclusión voluntaria y reversible](Mercado-y-asistente#excluye-temporalmente-una-inversión-del-histórico); no modifica la valoración actual ni los registros.

Un posible solapamiento puede ser legítimo y revisarlo no elimina movimientos. Ningún diagnóstico modifica datos ni atribuye automáticamente una diferencia a ganancias o aportaciones. **No registres un saldo solo para hacer desaparecer un aviso**; si no puedes verificar la causa, conserva los registros y consulta tus documentos.

## Consulta el saldo estimado tras cada movimiento

La segunda línea bajo cada importe muestra el efectivo estimado tras ese movimiento, en la **moneda de uso de la cartera**. Se reconstruye desde el cierre de su día, descontando los movimientos posteriores de ese día según el orden de la lista completa. Como no siempre se conoce la hora real, el orden dentro de un día es orientativo, no un extracto bancario. La búsqueda, los filtros y los cinco últimos movimientos no recortan el historial utilizado ni cambian el saldo de una fila.

La misma línea aparece en los widgets de últimos movimientos. Siempre corresponde a la **cartera activa**, incluidos los orígenes independientes de carteras combinadas o linkadas; no es un subtotal por etiqueta. El planificador mensual y los movimientos relacionados con objetivos no muestran este saldo.

- Una conciliación se aplica en su **fecha efectiva**, no el día en que se registra. Ya incluye todo ese día; solo se añaden los movimientos posteriores con su criterio bruto/neto. Para reconstruir saldos dentro de ese día, cualquier diferencia de conciliación queda implícita antes de los movimientos: no se conoce su momento real. Se ignoran las conciliaciones anuladas.
- Antes de una conciliación aplicable, **Relativo** indica un acumulado desde 0 EUR estimados. Nunca se usa un cierre posterior para inventar un saldo anterior. Las aperturas y cierres derivados de importaciones siguen siendo calculados, no saldos bancarios verificados de forma independiente.
- En una cartera linkada o con varios orígenes, cada origen registrado respeta sus propios cierres efectivos antes de sumar los importes. Si falta un cierre aplicable en algún origen, el total sigue siendo **Relativo**. No se puede reconstruir el historial no registrado.
- El saldo se sustituye por `—` en fechas futuras, ante historial o fuentes no disponibles, flujos desconocidos que impiden reconstruirlo o totales fuera de los límites seguros. Un cierre efectivo posterior puede resolver los flujos anteriores desconocidos desde su propia fecha.

Enfoca o pulsa el control informativo de esa segunda línea para consultar el cálculo y sus límites. Solo usa registros guardados: no es una consulta bancaria en directo ni el valor de tus inversiones.

El saldo del último movimiento coincide con el efectivo disponible solo si no hay conciliaciones posteriores, movimientos posteriores ni diferencias por conversión de moneda entre fechas.

Interprétalo como **liquidez, no como ingresos, gastos o rentabilidad**. Las compras reducen el efectivo y las ventas lo aumentan; una recepción gratuita de títulos no aporta efectivo. Las transferencias entre tus propias cuentas registradas se compensan en el total solo cuando constan ambos lados, salvo las comisiones. Si tienen fechas distintas, puede aparecer un desfase temporal de efectivo. Una conciliación puede cambiar el saldo calculado sin crear ingresos ni movimientos.

## Añade o edita un movimiento

En **Movimientos**, pulsa **Añadir** para registrar una operación como aparece en el extracto. Introduce los importes en la moneda de la cartera; Brújula los normaliza a EUR y conserva los originales. Al guardar, permaneces en la sección desde la que abriste el formulario. Para cambiar un registro existente, pulsa **Editar** en su fila: si procede de otra moneda, el formulario muestra de nuevo sus importes originales. El origen de la cuenta y la identidad del movimiento no se pueden cambiar en ese formulario.

El formulario se abre en un diálogo. Pulsa **Cancelar**, **Cerrar** o Escape para volver a la lista; si has cambiado el formulario, Brújula pregunta antes de descartar los cambios.

## Abre los movimientos de un activo

En **Movimientos → Análisis del periodo**, despliega **Ver actividad mensual y desgloses** y pulsa el número de operaciones de una tarjeta. Se abre la lista del grupo conservando la búsqueda y los filtros de fechas, tipos y etiqueta. Quita el indicador **Activo** para volver a la lista filtrada más amplia.

Los grupos usan el ISIN si está disponible y, en caso contrario, el nombre del activo. El filtro temporal no modifica los registros.

## Regulariza una posición

En **Cartera → Regularizar posiciones**, pulsa **Registrar saldo o regularización**. Selecciona un activo existente o introduce su nombre y registra la fecha del extracto y las unidades reales. Indica si es un saldo inicial o una regularización posterior. Si desconoces el coste de adquisición pendiente, déjalo como desconocido en vez de estimarlo.

El saldo guardado sustituye la posición calculada de ese activo en la fecha elegida; los movimientos de ese día y anteriores quedan como referencia y no se suman otra vez. No crea movimientos ni inventa ganancias. Revisa la confirmación antes de guardar. Para corregir un saldo, anúlalo y crea uno nuevo.

El resumen distingue los registros vigentes del total histórico. En **Registro de ajustes**, consulta fechas, unidades, coste y motivo, incluidos los ajustes anulados. Si hay más de 20 registros, usa las flechas para cambiar de página.

## Crea una cartera linkada

1. Abre **Preferencias → Carteras → Crear cartera linkada**.
2. Ponle un nombre, selecciona la moneda de uso y elige una o varias carteras propias. No se puede usar otra cartera linkada como origen.
3. Elige fuentes que representen cuentas y movimientos sin solaparse. El vínculo **no copia ni deduplica** los registros: si seleccionas varias veces la misma cuenta o movimiento, se contará varias veces y los totales podrían quedar inflados.
4. Crea el vínculo. Los movimientos, saldos y regularizaciones se consultan desde las fuentes y conservan una base canónica EUR antes de agregarse; la moneda de la vista linkada solo cambia su presentación coherente. Editar o eliminar un movimiento en la vista linkada cambia el registro de origen; las etiquetas se sincronizan con las fuentes. Los límites mensuales pertenecen a la cartera linkada. Las clasificaciones de finanzas personales hechas en una cartera fuente también se aplican en la linkada, salvo que clasifiques allí el movimiento.
5. Para cambiar las fuentes más adelante, abre **Preferencias → Carteras → Gestionar carteras fuente**. Si alguna fuente no está disponible, aparece un aviso encima de la sección. Añade una cartera propia no linkada o quita una fuente; debe quedar al menos una. Al quitarla, sus movimientos y etiquetas permanecen en la original y dejan de mostrarse en la linkada. Los límites mensuales propios de la linkada no cambian.
6. Para eliminar el vínculo por completo, elimina la cartera linkada. No se puede eliminar una cartera fuente mientras tenga vínculos.

Si hay movimientos de fuentes distintas con datos similares, aparece un aviso en Resumen, Cartera y Movimientos. Pulsa **Revisar movimientos** para comparar todos los grupos y sus cuentas de origen; usa **Cargar más** si es necesario. La comparación usa fecha, tipo, activo, ISIN, cantidades, precios, importes, comisiones e impuestos, con importes redondeados y sin exigir la misma cuenta; si falta el impuesto se compara como cero. Una coincidencia no demuestra que sea un duplicado: pueden ser operaciones legítimas de cuentas distintas, y pueden existir solapamientos no detectados.

Para un movimiento que sepas que es legítimo, pulsa **Confirmar legítimo** en **Grupos pendientes**. Queda marcado como confirmado por ti y deja de estar pendiente, sin alterar los registros ni los totales. La confirmación permanece aunque cambien sus datos, hasta que elijas **Deshacer confirmación** en la pestaña **Confirmados**. Si aparece otro movimiento sin confirmar en el mismo grupo, este puede generar un nuevo aviso; los ya confirmados mantienen su estado. Si no quedan grupos pendientes, abre **Revisar confirmaciones**. Los pendientes se cargan progresivamente; en **Confirmados** puedes buscar por nombre, origen, fecha o importe y recorrer páginas de hasta 20 movimientos.

Para resolver un duplicado, compara los detalles y utiliza **Editar** o **Eliminar del origen** en el movimiento que corresponda. Eliminarlo lo borra permanentemente de su cartera fuente y requiere confirmación. El mismo aviso indica si está cubierto por un saldo de efectivo o una regularización de posiciones: estos registros se conservan y no se recalculan automáticamente. Mientras se procesa el borrado, las acciones de revisión se deshabilitan; al terminar, la lista se actualiza sin cerrar la ventana, incluso si ya no quedan grupos. Puedes cerrar la ventana mientras esperas, sin cancelar el borrado. Si dejas de tener acceso de edición, estas acciones no aparecen. Nunca se borran ni excluyen registros automáticamente; la detección de solapamientos no comprueba saldos ni regularizaciones.

Las confirmaciones son privadas para tu usuario y cartera linkada. Una copia cifrada de Drive creada o sincronizada después de confirmarlas las conserva al restaurarla en otro dispositivo; una copia anterior conserva el estado que tenía entonces. Actualiza todos los dispositivos antes de sincronizar: las versiones antiguas no entienden el nuevo formato de confirmaciones.

**Preferencias → Datos y copias** no muestra **Borrar datos de esta cartera** en una cartera linkada. Eliminar el vínculo no borra los registros de origen.

Los saldos de efectivo y las regularizaciones son de solo lectura en una cartera linkada; cámbialos en su cartera de origen.

## Combina dos carteras

1. Selecciona dos carteras propias con contenido y elige la moneda de uso del resultado.
2. Revisa si representan cuentas independientes o la misma cuenta real completa.
3. Comprueba la vista previa y los avisos.
4. Crea la combinación y comprueba sus totales.

El resultado es una **nueva instantánea privada**. Las originales no cambian. Modificar una original después **no** actualiza la combinación; importar en la combinación tampoco actualiza las originales.

Usa el modo de misma cuenta solo si realmente representan esa cuenta completa. Las contradicciones o el solapamiento parcial necesitan revisión, no una fusión forzada.

## Añade otro origen sin crear otra cartera

Selecciona una cartera combinada propia y abre **Preferencias → Carteras → Añadir cartera a esta combinación**. Revisa el origen entrante y confirma. El destino conserva identidad, configuración y permisos; el origen no cambia.

Los orígenes repetidos y solapamientos ambiguos pueden bloquearse.

## Mantén la coherencia futura

- Importa y concilia contra el origen original correcto, conservando proveedor y referencia de cuenta.
- Los cierres de efectivo, ajustes de posiciones y convenciones de coste siguen separados por cuenta.
- Revisa las transferencias propias: no deben inflar ingresos ni consumo.
- Combinar conserva las excepciones de finanzas personales de ambos orígenes; ampliar conserva las del destino. Las clases económicas de las etiquetas pertenecen a tu usuario y se aplican en todas las carteras.
- Evita editar las carteras durante la revisión y confirmación.

> Si un aviso indica que los datos se guardaron pero falló la apertura o una preferencia, recarga y revisa el destino. **No repitas la combinación ni la ampliación.**

**Relacionado:** [Importaciones](Importaciones) · [Finanzas personales](Finanzas-personales) · [Copias](Privacidad-y-copias)
