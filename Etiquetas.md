# Etiquetas y reglas automáticas

[Inicio](Inicio) · [English](Labels) · **Español**

## Organiza tus clasificaciones

> **Próxima versión:** este espacio todavía no está desplegado.

En **Movimientos → Organiza tus clasificaciones** encontrarás juntos los accesos a etiquetas y reglas, Finanzas personales, inversiones y la revisión de efectivo para rentabilidad. Cada sección mantiene su propia función: una clase de activo describe una posición, no la finalidad de un movimiento.
1. Despliega **Herramientas relacionadas** y usa **Gestionar etiquetas** para asignar clases económicas, o **Reglas automáticas** para preparar etiquetas de futuros movimientos. Las reglas se crean y guardan por separado.
2. Etiqueta los movimientos en la lista. Su clase ayuda al análisis personal y puede generar una propuesta para la rentabilidad.
3. En **Revisar entradas y salidas de efectivo**, filtra lo que quieras revisar y pulsa **Preparar propuestas coincidentes**. Incluye todas las páginas de esos filtros, pero no sustituye tratamientos guardados ni borradores.
4. Comprueba el borrador y usa **Revisar y guardar clasificaciones**. Una confirmación resume los tratamientos de rentabilidad; no guarda etiquetas ni reglas y no cambia los movimientos. Desde Finanzas personales o Etiquetas puedes volver al espacio de clasificaciones.

El tratamiento de rentabilidad se guarda para la cartera activa; la clase económica de una etiqueta se comparte entre tus carteras. Una transferencia propia puede ser externa a una cartera e interna a otra. Si faltan datos o hay conflictos, revísalos: la propuesta no inventa la respuesta.

### Pide ayuda con un movimiento

> **Próxima versión:** esta sugerencia local aún no está desplegada.

Abre el editor de etiquetas de un movimiento, despliega **Ayuda para clasificar** y elige **Sugerir etiquetas**. Con el asistente autorizado y Gemini Nano preparado, Brújula envía únicamente la descripción y el tipo de ese movimiento y hasta 50 etiquetas existentes al modelo local; esta acción no utiliza un modelo en la nube. El modelo puede no sugerir nada o equivocarse, y su explicación no demuestra la finalidad del movimiento. Consulta el documento original cuando sea necesario.

Elige una sugerencia para añadirla al borrador; después revisa y guarda expresamente las etiquetas. Cancelar no modifica el movimiento. Esta acción no aprende de las correcciones, no crea reglas ni concilia préstamos.

### Revisa movimientos similares

En el editor de etiquetas de un movimiento de la cartera original, selecciona etiquetas existentes y despliega **Revisar movimientos similares**. Pulsa **Guardar regla de revisión**: no cambia las etiquetas del movimiento. Guarda primero las etiquetas recién creadas.

La regla privada reconoce el nombre, tipo y origen completo; la coincidencia del nombre ignora mayúsculas, acentos y espacios repetidos. En **Preferencias → Etiquetas → Automatización**, usa **Ver coincidencias** para examinarlas y **Aplicar a existentes** para añadir las etiquetas con confirmación. También puedes editar o eliminar la regla. Una descripción genérica no demuestra la finalidad: consulta el documento original. Las reglas de revisión son exclusivas de esa cartera y no etiquetan importaciones automáticamente; no están disponibles en carteras linkadas.

Las reglas de revisión se conservan en copias cifradas de Drive, pero no en los archivos JSON de cartera o de etiquetas y reglas. Sincroniza antes de cambiar de dispositivo.

## Dos tareas, dos espacios

| Catálogo | Automatización |
| --- | --- |
| Crea, encuentra, renombra o elimina tu vocabulario. | Revisa reglas por cartera o define automatizaciones para futuros movimientos. |

Abre **Preferencias → Etiquetas**. El catálogo ofrece búsqueda y páginas de veinte resultados; Automatización muestra diez resultados, permite filtrar por nombre o activo y buscar nombres, etiquetas e ISIN.

> **Próxima versión:** estas mejoras de mantenimiento del catálogo aún no están desplegadas. Tu instalación puede seguir mostrando el catálogo anterior.

Al cambiar de página, Brújula vuelve al inicio de los resultados, por debajo de la cabecera fija.

En **Catálogo**, busca o filtra por clase económica, etiquetas sin movimientos, etiquetas sin clase o etiquetas vinculadas a reglas/activos. Ordena por nombre, número de movimientos o número de carteras. Cada fila compacta muestra su uso y permite cambiar directamente la clase económica. Las clases se aplican en todas tus carteras; **¿Excluir del planificador?** y **¿Agrupar sus pagos mensualmente?** solo afectan a la cartera activa.

Despliega **Uso / planificador** para consultar el desglose por cartera y los controles del planificador. En una cartera disponible, pulsa **Ver movimientos** para abrir la lista filtrada. Las anotaciones conservadas de carteras a las que ya no tienes acceso aparecen solo como un total; no se muestran sus nombres.

Selecciona etiquetas de la página actual o de varias páginas para aplicar juntas una clase y/o ajustes del planificador. Un único aviso resume el impacto de los cambios de clase y permite deshacerlos. También puedes deshacer los cambios del planificador, que siguen limitados a la cartera activa. Estas acciones masivas solo afectan a ajustes reversibles; eliminar y combinar etiquetas sigue siendo una operación individual.

Los botones de información junto a **¿Excluir del planificador?** y **¿Agrupar sus pagos mensualmente?** explican el efecto antes de cambiar un interruptor. Puedes abrirlos con el ratón o el teclado. Excluir afecta solo al planificador; agrupar conserva todos los movimientos en los cálculos y presenta un único total mensual o una media histórica.

En **Automatización**, busca por nombre de movimiento o activo, ISIN o etiqueta. Separa los términos con comas para mostrar coincidencias de cualquiera; un solo término sigue funcionando como hasta ahora.

Usa las pestañas **Catálogo** y **Automatización** para cambiar de espacio. Con una pestaña enfocada, también puedes cambiar la selección con las flechas, Inicio y Fin.

Los recuentos corresponden a tus asignaciones, no a las de otros usuarios; incluyen anotaciones conservadas aunque hayas perdido acceso a una cartera.

## Crea una regla

1. Crea antes en **Catálogo** las etiquetas que vayas a usar, sin escribir el prefijo visual `#`.
2. En **Automatización**, pulsa **Nueva regla**. La regla se prepara en un diálogo organizado en pestañas.
3. En **Coincidencia**, elige revisión para la cartera actual o automatización para todas tus carteras. Después elige nombre de movimiento o activo e indica su identidad. Los vínculos a activos siempre son automáticos.
4. En **Etiquetas**, elige sugerencias o escribe nombres completos separados por comas y pulsa **Añadir** para incorporarlos. Puedes añadir hasta cinco etiquetas existentes y quitarlas individualmente. Si algún nombre no existe, está repetido o supera el límite, corrige el texto: no se añade ninguna de esa entrada. Antes de guardar o previsualizar, añade o borra el texto pendiente.
5. Si lo necesitas, limita la regla en **Condiciones** y compruébala con casos de ejemplo en **Pruebas**.
6. Usa **Vista previa** para simular el resultado sobre los datos cargados de la cartera activa; después pulsa **Crear regla**.

Si falta una etiqueta, cierra el diálogo, créala en Catálogo y vuelve a abrir **Nueva regla**. Al cerrar con cambios sin guardar, Brújula pide una única confirmación antes de descartarlos.

### Usa una regla como base

> **Próxima versión:** esta acción todavía no está desplegada.

Pulsa **Usar como base** en una regla por nombre para abrir un borrador nuevo con su modo de coincidencia, texto, etiquetas, términos del constructor y condiciones adicionales. Ajusta lo necesario, comprueba **Vista previa** y pulsa **Crear regla**. La original nunca se modifica; abrir o cancelar el borrador no guarda ni aplica nada. La nueva regla tiene identidad propia, aunque mantengas el mismo patrón. Una base pausada crea una regla pausada; pulsa **Reanudar** por separado cuando esté lista. No se copian los casos de prueba del borrador ni los resultados de vistas previas.

Crear una etiqueta no cambia las asignaciones existentes. En una cartera linkada, al volver a Movimientos se conservan las etiquetas de sus carteras de origen, sin necesidad de recargar la página. Renombrar o eliminar una etiqueta actualiza las asignaciones según la acción confirmada.

La coincidencia exacta ignora mayúsculas, acentos y espacios repetidos. Los otros modos ignoran mayúsculas pero distinguen acentos. En **Expresión regular avanzada**, usa patrones JavaScript sin barras `/.../`: `dividendo|interés` significa **OR** y `^(?=.*dividendo)(?=.*interés)` significa **AND**. Sin `^` o `$`, el patrón puede coincidir dentro del nombre. Los modos sencillos se guardan en el formato de expresiones existente, sin cambiar las reglas anteriores.

### Trabaja en el editor avanzado

> **Próxima versión:** este editor todavía no está desplegado. Tu instalación puede seguir mostrando el campo anterior.

**Nombre exacto** conserva un campo sencillo. **Contiene**, **Empieza por**, **Termina en** y **Expresión regular avanzada** muestran un editor con deshacer/rehacer, contador de caracteres y validación de sintaxis en vivo. Los vínculos a activos conservan sus campos sencillos.

- En los tres modos literales, signos como `(A)+` siguen siendo texto literal. **Patrón utilizado** muestra la expresión escapada que utilizará Brújula; el cambio de interfaz no altera las coincidencias ni las reglas existentes.
- En modo de expresión regular, los colores distinguen la sintaxis, se resaltan las parejas de delimitadores y escribir un paréntesis, corchete o llave de apertura puede insertar su cierre. No se emparejan automáticamente las aperturas escapadas ni los delimitadores literales dentro de clases de caracteres.
- Pulsa **Sugerencias** o **Ctrl+Espacio**. El modo regular ofrece sintaxis con explicaciones breves; los modos literales ofrecen hasta veinte nombres coincidentes de los movimientos cargados en la cartera activa. Elige con flechas y Enter, o pulsa una opción. **Escape** cierra la lista; **Tab** sale del editor.
- Usa una sola línea de hasta 200 caracteres. El patrón guardado, incluidos los escapes y anclajes de los modos literales, también debe caber en 200 caracteres.

La sintaxis válida **no** certifica coincidencias correctas ni buen rendimiento. Mantén patrones sencillos y revisa **Vista previa** antes de guardar. El editor se carga cuando se necesita; si falla, un aviso explícito recupera el campo de texto. Para usarlo sin conexión en la aplicación web instalada, el editor debe haberse almacenado previamente en caché.

### Construye una regla sin escribir regex

Usa el constructor visual para combinar términos literales:

- **Cualquiera**: debe aparecer al menos uno de estos términos.
- **Todos**: deben aparecer todos.
- **Ninguno**: no debe aparecer ninguno.

Los grupos se combinan. Por ejemplo, cualquiera de `supermercado` o `alimentación`, todos los términos `tarjeta`, y ninguno de `devolución` selecciona esos pagos con tarjeta y excluye las devoluciones. Los signos se interpretan literalmente, se ignoran mayúsculas y se distinguen acentos. La expresión generada debe caber en 200 caracteres.

Las condiciones opcionales acotan por tipo de movimiento, cuenta de origen, fechas o importes con límites inclusivos. Deben cumplirse todas las condiciones configuradas. Dejar tipos o cuentas sin seleccionar no añade una restricción. Cada cuenta pertenece a un proveedor y libro concretos, no solo a un nombre. El importe es el **efecto absoluto registrado en efectivo bruto**, incluidas comisiones e impuestos, no el precio unitario; los movimientos de dirección desconocida no cumplen una condición de importe. Las fechas usan el día del movimiento, no el de importación.

Los límites de importe conservan la moneda de la cartera donde se creó la regla. Editarla mantiene esa denominación. Un umbral USD 100 sigue siendo USD 100 al usarlo en una cartera EUR; un movimiento de otra moneda se convierte en su fecha para comprobarlo. Si falta FX, la vista previa lo indica y no se aplica el resultado afectado. Las reglas sin condiciones de importe no dependen de la moneda. Solo asignan etiquetas: no cambian importes ni operan inversiones.

En **Condiciones adicionales**, abre **Seleccionar tipos** para marcar los tipos que quieras incluir y **Seleccionar cuentas** para buscar y marcar una o varias cuentas. Las opciones elegidas siguen visibles al cerrar cada selector. Dentro de cada grupo basta con que coincida una opción, pero deben cumplirse todos los grupos configurados y la coincidencia del nombre. Para volver a incluir todos los tipos o cuentas, desmarca todas las opciones de ese grupo. Seleccionar explícitamente todas las cuentas actuales no incluye automáticamente cuentas que aparezcan más adelante.

### Prueba antes de aplicar

Añade ejemplos positivos que deban coincidir y negativos que no deban hacerlo: hasta diez casos, con nombres de hasta 60 caracteres y textos de ejemplo de hasta 200. El nombre del caso solo identifica el resultado; el texto de ejemplo es lo que se evalúa. Ejecuta las pruebas expresamente y compara el resultado real con lo esperado. El resaltado identifica la parte realmente coincidente; una expresión formada solo por anticipaciones puede coincidir sin consumir caracteres. Es un espacio de pruebas del borrador, no una batería guardada por regla.

Los ejemplos comprueban **solo la expresión del nombre**. Ignoran deliberadamente la pausa y las condiciones del movimiento; usa **Vista previa** para comprobar la regla completa con los datos cargados.

Brújula busca coincidencias en un trabajador de segundo plano desechable. Por defecto, cancela cada petición tras 2,5 segundos para evitar que una expresión patológica bloquee la interfaz. Un tiempo agotado o un trabajador no disponible produce un error explícito y ninguna evaluación parcial; simplifica la expresión o acota los datos y reintenta. La protección también cubre la aplicación automática y la planificación sobre el historial, no solo el editor.

Antes de depender de las reglas sin conexión en la aplicación web instalada, ejecuta una evaluación con conexión para que su trabajador de coincidencias pueda guardarse en caché. Si no está almacenado, no puede funcionar sin conexión: vuelve a conectarte y reintenta. Cargar solo el editor no garantiza que el trabajador esté en caché.

### Crea, explica o corrige una regla con IA

Prepara Gemini Nano en un navegador compatible y autoriza la IA en **Preferencias → Asistente**. El editor también funciona sin IA.

1. Selecciona un modo por nombre de movimiento distinto de exacto y abre **Crear o revisar la regla con IA**.
2. Describe qué debe coincidir, pide una corrección o solicita una explicación de la regla actual. Puedes incluir ejemplos en la instrucción.
3. Pulsa **Proponer regla**. Compara el original con el **modo**, el **texto** y la explicación propuestos; el modelo puede recomendar un modo literal más sencillo en lugar de una expresión regular.
4. Revisa los ejemplos positivos y negativos del modelo. Pulsa **Ejecutar pruebas** para que Brújula calcule las coincidencias reales. Lo que espera el modelo es una sugerencia, no una prueba de que la regla funcione; un fallo puede revelar un patrón incorrecto o una expectativa equivocada.
5. Pulsa **Usar en el borrador** solo si procede. Sustituye el texto y el modo del borrador, no sus etiquetas. Después revisa **Vista previa** y guarda por separado.

Solo la instrucción (hasta 600 caracteres), el texto actual y su modo llegan al modelo local. Esta acción no recibe movimientos, catálogo ni fuentes externas. Se comprueban la estructura, el modo admitido, la longitud y la sintaxis de la respuesta; no se verifican su significado, exactitud ni rendimiento. No se guarda nada, no se buscan coincidencias en movimientos ni se aplica nada automáticamente. Cancelar, editar la petición o la regla, o revocar el permiso invalida una propuesta pendiente. La generación puede tardar varios minutos.

La vista previa indica coincidencias, posibles cambios, etiquetas que superarían el máximo y posibles conflictos entre clases. Las excepciones manuales pueden resolver esos conflictos. Muestra hasta cinco nombres, no modifica movimientos y utiliza los datos cargados, que pueden cambiar. Las reglas por nombre solo cambian el historial con **Aplicar a existentes**; los vínculos a activos solo afectan a nuevos movimientos. Para un vínculo puedes elegir una identidad cargada en la cartera activa o introducirla manualmente. Un vínculo sin ISIN solo coincide con movimientos sin ISIN del mismo nombre; si existe ISIN, se compara por ISIN.

Al buscar un activo cargado, espera a que se actualice la lista antes de elegirlo; mientras tanto no se pueden seleccionar resultados anteriores.

Cada ejemplo indica las etiquetas actuales, las incorporaciones, las omisiones, las reglas guardadas que se solapan y el posible conflicto de clases. Si el borrador está pausado, la vista previa explica qué pasaría al reanudarlo; no lo reanuda ni lo aplica.

Se muestran hasta veinte sugerencias, sin repetir las elegidas. Escribe para acotar todo el catálogo, usa flechas y Enter para seleccionar o Escape para cerrar. Tras elegir se cierra el desplegable para no tapar Guardar.

Con Gemini Nano preparado en un navegador compatible, autoriza la IA en **Preferencias → Asistente**; este permiso compartido también activa el chat. Sin una cuenta de Google vinculada se conserva para tu usuario en este navegador hasta que lo revoques; consulta [Mercado y asistente](Mercado-y-asistente) para conocer la autorización por cuenta y los límites de sincronización. Abre **Sugerir etiquetas con IA** e introduce el nombre de la regla o del activo para solicitar una propuesta local opcional. El modelo solo recibe ese nombre y las primeras 50 etiquetas disponibles y no seleccionadas del catálogo; puede proponer hasta tres. Elige una propuesta para añadirla al borrador y revisa la vista previa resultante antes de guardar. Las sugerencias pueden ser incorrectas, no crean etiquetas ni guardan reglas y no modifican movimientos. No se consultan fuentes externas; cancelar o revocar el permiso detiene la solicitud de Brújula y la generación puede tardar varios minutos.

### Reintenta el autoetiquetado tras un fallo

Si falla el autoetiquetado tras añadir o importar movimientos, los lotes confirmados se conservan. Pulsa **Reintentar autoetiquetado** en la cartera afectada. El reintento comprueba los movimientos, etiquetas guardadas y reglas actuales, y solo añade coincidencias que falten; omite movimientos eliminados. Si cambian las reglas, las coincidencias pueden ser diferentes.

Los identificadores pendientes permanecen en este dispositivo, separados por usuario y cartera; no se incluyen en las copias de Drive ni en exportaciones JSON. Al recargar no se reintenta automáticamente. Restaurar una copia de Drive elimina la lista pendiente. Si el navegador no puede guardarla, el aviso indica que podría perderse al recargar. Una interrupción del navegador antes de registrar el fallo también puede dejar la operación sin aviso de reintento.

## Etiqueta movimientos existentes con una regla

> **Próxima versión:** la consulta de movimientos coincidentes con una regla aún no está desplegada.

Pulsa **Ver coincidencias**, debajo de los criterios de una regla por nombre, para consultar los movimientos coincidentes sin cambiar etiquetas. Esta acción de solo consulta está separada de **Aplicar a existentes**: incluye movimientos ya etiquetados, no solo los que tienen cambios pendientes.

Brújula elimina los filtros anteriores de movimientos, busca en todo el historial de la cartera activa y comprueba el nombre junto con cada condición configurada de tipo, cuenta, importe y fecha. En escritorio y móvil, **Coincidencias de la regla** muestra el patrón copiado y un resumen de estas condiciones. Conserva la regla tal como estaba al abrirla: vuelve a abrirla después de editarla. Si está pausada, muestra coincidencias potenciales sin reanudarla. Puedes acotar los resultados con los filtros de movimientos o pulsar **×** en el resumen de la regla para quitar ese conjunto de condiciones.

En la lista de reglas, pulsa **Aplicar a existentes** junto a una regla por nombre. Brújula indica cuántos movimientos coinciden y a cuántos les falta alguna etiqueta, y pide confirmación. Solo añade las etiquetas que faltan: conserva las existentes. Si un movimiento ya tiene cinco etiquetas, las sobrantes se omiten y se avisa. En una cartera linkada, las reglas automáticas guardan las etiquetas en las carteras de origen. Si la operación se interrumpe, vuelve a aplicarla: los movimientos ya etiquetados no se modifican dos veces. Los vínculos a activos no participan en esta acción.

Pulsa **Pausar** para detener una regla por nombre sin borrar su expresión, condiciones o etiquetas. Las asignaciones existentes no cambian. Pulsa **Reanudar** para volver a usarla en las coincidencias automáticas futuras; no reetiqueta el historial.

### Deshaz la última aplicación manual

> **Próxima versión:** el deshacer persistente todavía no está desplegado.

Pulsa **Deshacer última aplicación** y revisa la única confirmación. Brújula conserva la última aplicación manual para tu cuenta y cartera activa, incluso al recargar. Iniciar otra aplicación sustituye ese punto de deshacer, también si el nuevo intento se interrumpe.

Se restauran las etiquetas previas exactas solo si la asignación no ha cambiado después. Se omiten las ediciones posteriores, incluso quitar y volver a añadir las mismas etiquetas o renombrar/eliminar una etiqueta, los movimientos desaparecidos y las fuentes no disponibles. Nunca se descartan etiquetas existentes para forzar la restauración. En carteras linkadas se cuentan las asignaciones de origen: un movimiento visible puede representar varias.

Revisa los recuentos restaurados, omitidos y pendientes. Si queda trabajo, vuelve a pulsar deshacer para procesar el siguiente lote; los fallos no revierten los lotes confirmados. Cada lote admite hasta 10.000 asignaciones. Una vez iniciado el deshacer, un reintento antiguo no puede volver a aplicar esa ejecución.

El historial de deshacer es información operativa privada, no una copia portable. Las importaciones de carteras/configuración no lo trasladan; restaurar una copia de Drive del navegador elimina el punto de deshacer local.

## Traslada etiquetas y reglas entre instalaciones

En **Preferencias → Etiquetas → Catálogo**, pulsa **Exportar configuración** para descargar un JSON versionado o **Importar configuración** para seleccionar uno. Solo se aceptan archivos de configuración de etiquetas de Brújula de hasta 20 MB; antes de guardar se pide confirmación.

El archivo contiene tu catálogo privado, las reglas automáticas por nombre y los vínculos a activos. Estos vínculos pueden incluir nombres de activos e ISIN; guarda el archivo de forma segura. **No** contiene reglas privadas de revisión de cartera, clases económicas, asignaciones ni movimientos. Para trasladar clases, asignaciones y datos de una cartera, usa la copia de seguridad compatible de la cartera.

La importación combina la configuración con la cuenta activa: añade etiquetas, reglas y vínculos nuevos y conserva las identidades existentes. Las reglas con identificador estable usan ese identificador, por lo que dos reglas distintas pueden compartir expresión; las antiguas conservan su identidad por nombre normalizado. Los vínculos usan la clave del activo. No reetiqueta el historial.

Actualiza todas las instalaciones participantes antes de trasladar reglas con pausa, constructor o condiciones del movimiento. Las exportaciones y copias compatibles conservan estos ajustes; los clientes antiguos pueden rechazar los campos adicionales.

## Etiqueta movimientos existentes

En **Movimientos**, pulsa **+ Etiqueta** y selecciona una etiqueta existente. Busca una o varias separando los términos con comas; se muestran las coincidencias de cualquiera de ellos para que puedas seleccionarlas. Para crear una etiqueta que falte, busca su nombre sin comas y elige **Crear y asignar**; la etiqueta nueva y la asignación se guardan juntas al pulsar **Guardar etiquetas**. Si cancelas, no se guarda. Desmarcar quita la asignación, no la entrada del catálogo. Cada movimiento admite hasta cinco etiquetas.

En la lista de movimientos, usa las casillas de las filas o **Seleccionar filtrados** en la barra de selección para elegir hasta **10.000 movimientos**. La barra muestra cuántos has seleccionado; pulsa **Etiquetar selección** para editar sus etiquetas o **Limpiar selección** para desmarcarlos. La selección incluye las filas que coinciden con los filtros aunque aún no se hayan mostrado en la lista. Si superas el límite, acota los filtros; no se hace una selección parcial silenciosa.

Seleccionar movimientos no altera el orden de la tabla. En el editor aparecen primero las etiquetas asignadas a todos o a algunos de los movimientos seleccionados, respetando el orden del catálogo dentro de cada grupo. Una casilla marcada indica que todos tienen la etiqueta; un guion indica que solo algunos. Al desmarcarla, se quita únicamente donde ya estaba asignada. Al marcar una etiqueta no asignada, se aplica a todos los movimientos seleccionados: puedes combinar altas y bajas en un mismo guardado. **Guardar + vincular** también aplica las etiquetas nuevas elegidas en esta edición a futuros movimientos del activo.

Las tarjetas del desglose por activo permiten conjuntos mayores, previa confirmación si superan el tamaño de lote. El almacenamiento del navegador/PWA guarda hasta 10.000 asignaciones en un lote atómico. El autoetiquetado, la recuperación de asignaciones de una copia y la importación del catálogo usan este mismo tamaño. Varios lotes no forman una única operación atómica: si uno falla, revisa el progreso y reintenta lo pendiente.

## Filtra movimientos por etiquetas

> **Próxima versión:** la búsqueda por expresión regular aún no está desplegada.

En **Movimientos**, elige **Expresión regular** junto al campo de búsqueda y escribe un patrón JavaScript sin barras `/.../`. No distingue mayúsculas y comprueba por separado el nombre del activo, ISIN, tipo traducido, proveedor, cuenta, nota y cada etiqueta; los anclajes `^` y `$` se aplican a cada campo. Por ejemplo, `^nómina` encuentra un campo que empieza por «nómina». Una búsqueda vacía no filtra por texto. Si el patrón no es válido, no se cargan las etiquetas o se agota el tiempo del trabajador, aparece un aviso explícito en lugar de resultados parciales. Simplifica los patrones lentos y vuelve a intentarlo. La búsqueda se ejecuta en local en el mismo trabajador desechable descrito antes.

En **Movimientos**, escribe en **Filtrar por etiquetas** y elige una sugerencia con el ratón o con las flechas y Enter. También puedes escribir varios nombres existentes separados por comas y pulsar **Añadir** o Enter. Las sugerencias proceden de las etiquetas utilizadas en la cartera activa. Tanto la lista como **Análisis del periodo** incluyen únicamente los movimientos que tienen todas las etiquetas seleccionadas, una sola vez por movimiento. Para ver movimientos sin asignación, marca **Sin etiqueta**: sustituye las etiquetas seleccionadas y, al elegir una etiqueta, se desactiva. Las etiquetas elegidas aparecen en **Filtros activos**: quita cada una con **×** o pulsa **Limpiar etiquetas**, a la derecha de esa fila, sin cambiar los demás filtros.

El número del menú cuenta los movimientos que coinciden con la búsqueda y los filtros activos, incluido el periodo elegido. Es independiente del número de filas marcadas para acciones masivas.

Abre **Filtros**, junto al buscador de movimientos, para elegir los tipos y las fechas. En **Periodo**, elige **En lo que va de año** para incluir desde el 1 de enero hasta hoy, o selecciona entre los plazos disponibles de hasta 5 años. Los plazos por meses incluyen el mes natural actual. Los periodos predefinidos avanzan con el calendario; también puedes elegir **Todo el historial** o editar las fechas para fijar un intervalo personalizado.

Para descargar los movimientos coincidentes, pulsa **Excel** junto al número de movimientos. Elige el orden y las columnas y, si lo deseas, incluye un resumen; después pulsa **Descargar Excel**. El `.xlsx` incluye todos los movimientos coincidentes, incluso los que aún no se muestran. Se aplican el periodo, las etiquetas, la búsqueda, los tipos y los demás filtros activos; las casillas marcadas no limitan la exportación. El resumen opcional agrupa importes registrados absolutos por tipo y etiqueta; un movimiento con varias etiquetas aparece en cada una, por lo que sus totales se solapan. No representa flujo de efectivo ni rentabilidad. Espera a que se carguen la búsqueda y las etiquetas. El libro se prepara en segundo plano en tu dispositivo; las exportaciones grandes pueden tardar. No es una copia restaurable: usa la copia JSON para restaurar. Guarda el archivo descargado de forma privada.

En **Análisis del periodo**, despliega **Ver actividad mensual y desgloses** para ordenar el desglose por activo por número de movimientos (opción inicial) o nombre. En **Ver desglose por etiqueta**, ordena por volumen, flujo neto absoluto, número de movimientos o nombre. Estos controles solo cambian el orden, no los filtros ni los importes. En cada tarjeta, la barra muestra qué parte del efectivo de esa etiqueta son entradas (verde) y salidas (naranja); para comparar el tamaño entre etiquetas, usa los importes o el orden por volumen.

## Asigna una clase económica a cada etiqueta

En **Catálogo**, usa el selector **Clase** de la fila para elegir consumo, ingreso, inversión, renta de inversión, transferencia propia, principal de deuda, impuestos de inversión o **Sin clase**. El cambio se guarda al elegirlo y, si hay movimientos asignados, requiere confirmación. Afecta a todas tus carteras; las excepciones manuales prevalecen. Finanzas personales lo usa para el análisis personal y los límites de gasto; la dirección del efectivo sigue saliendo de cada movimiento. Un pago saliente sin clasificar también puede contar en un límite de su etiqueta.

Asigna clase a las etiquetas que describen una finalidad (*supermercado*, *nómina*) y deja sin clase las descriptivas (*vacaciones*, *compartido*). Si un movimiento tiene etiquetas con clases distintas, queda en conflicto y no cuenta hasta que lo resuelvas en **Finanzas personales → Excepciones**. Consulta [Finanzas personales](Finanzas-personales).

Renombrar una etiqueta conserva su clase; al fusionar, prevalece la clase de destino si existe y, si no, se conserva la de origen. Eliminarla elimina su clase. Las clases son privadas de tu usuario y no forman parte del archivo de etiquetas y reglas; las copias JSON de Brújula versión 12 las incluyen.

La [revisión de efectivo](Mercado-y-asistente#cómo-se-conectan-las-clasificaciones) también aprovecha estas clases para proponer tratamientos de rentabilidad, respetando las excepciones de Finanzas personales y mostrando conflictos. No es una conversión automática: una nómina orienta una aportación externa, no una ganancia de inversión, y una transferencia propia necesita el contexto de la cartera activa. Cambiar una clase nunca reescribe tratamientos guardados.

## Renombra y elimina con seguridad

Renombrar/eliminar desde Catálogo afecta a tus asignaciones en todas las carteras, aunque la búsqueda esté filtrada. Elige **Combinar** y selecciona una etiqueta de destino; escribir un nombre existente al renombrar no combina automáticamente. Antes de combinar o eliminar, revisa en la confirmación los movimientos y carteras afectados, las reglas y vínculos a activos, los límites actuales, las referencias de planes actuales/futuros y la clase resultante. Si una regla o vínculo se queda sin etiquetas, se elimina. En una combinación prevalecen las clases y los límites del destino cuando existen; el historial pasado se conserva. Eliminar una etiqueta no elimina movimientos.

Las etiquetas son privadas y el vocabulario se reutiliza entre tus carteras. Si una operación termina parcialmente, lo guardado se conserva y **Reintentar lo pendiente** continúa lo que falta.

**Relacionado:** [Importaciones](Importaciones) · [Privacidad](Privacidad-y-copias)
