# Etiquetas y reglas automáticas

[Inicio](Inicio) · [English](Labels) · **Español**

## Dos tareas, dos espacios

| Catálogo | Automatización |
| --- | --- |
| Crea, encuentra, renombra o elimina tu vocabulario. | Define reglas por nombre o vínculos a activos para futuros movimientos. |

Abre **Preferencias → Etiquetas**. Ambas listas ofrecen búsqueda y páginas de diez resultados. Automatización permite filtrar por nombre o activo y buscar nombres, etiquetas e ISIN.

En **Catálogo**, escribe parte del nombre para buscar o selecciona una sugerencia. También puedes filtrar por clase económica. Cada ficha muestra la clase y los recuentos de movimientos y carteras debajo del nombre, junto a opciones contextuales para el planificador. Pulsa **Editar** para cambiar su nombre o clase, o para eliminarla.

Los botones de información junto a **¿Excluir del planificador?** y **¿Agrupar sus pagos mensualmente?** explican el efecto antes de cambiar el interruptor. Puedes abrirlos con el ratón o el teclado. Excluir afecta solo al planificador; agrupar conserva todos los movimientos en los cálculos y presenta un único total mensual o una media histórica.

En **Automatización**, busca por nombre de movimiento o activo, ISIN o etiqueta. Separa los términos con comas para mostrar coincidencias de cualquiera; un solo término sigue funcionando como hasta ahora.

Usa las pestañas **Catálogo** y **Automatización** para cambiar de espacio. Con una pestaña enfocada, también puedes cambiar la selección con las flechas, Inicio y Fin.

Los recuentos corresponden a tus asignaciones, no a las de otros usuarios; incluyen anotaciones conservadas aunque hayas perdido acceso a una cartera.

## Crea una regla sin perder el borrador

1. Crea una etiqueta en **Catálogo**, sin escribir el prefijo visual `#`.
2. Abre **Automatización → Crear o configurar una regla**.
3. Elige nombre de movimiento o activo e indica su identidad. Para un nombre, elige coincidencia exacta, contiene, empieza por, termina en o expresión regular avanzada.
4. Añade hasta cinco etiquetas existentes mediante las sugerencias o escribiendo el nombre completo y pulsando **Añadir**. Puedes quitarlas individualmente.
5. Usa **Vista previa** para simular el resultado sobre los datos cargados de la cartera activa; después guarda la regla.

Puedes volver a Catálogo para crear una etiqueta que falte: el borrador se conserva y la nueva etiqueta aparece inmediatamente al regresar.

Crear una etiqueta no cambia las asignaciones existentes. En una cartera linkada, al volver a Movimientos se conservan las etiquetas de sus carteras de origen, sin necesidad de recargar la página. Renombrar o eliminar una etiqueta actualiza las asignaciones según la acción confirmada.

La coincidencia exacta ignora mayúsculas, acentos y espacios repetidos. Los otros modos ignoran mayúsculas pero distinguen acentos. En **Expresión regular avanzada**, usa patrones JavaScript sin barras `/.../`: `dividendo|interés` significa **OR** y `^(?=.*dividendo)(?=.*interés)` significa **AND**. Sin `^` o `$`, el patrón puede coincidir dentro del nombre. Los modos sencillos se guardan en el formato de expresiones existente, sin cambiar las reglas anteriores.

La vista previa indica coincidencias, posibles cambios, etiquetas que superarían el máximo y posibles conflictos entre clases. Las excepciones manuales pueden resolver esos conflictos. Muestra hasta cinco nombres, no modifica movimientos y utiliza los datos cargados, que pueden cambiar. Las reglas por nombre solo cambian el historial con **Aplicar a existentes**; los vínculos a activos solo afectan a nuevos movimientos. Para un vínculo puedes elegir una identidad cargada en la cartera activa o introducirla manualmente. Un vínculo sin ISIN solo coincide con movimientos sin ISIN del mismo nombre; si existe ISIN, se compara por ISIN.

Se muestran hasta veinte sugerencias, sin repetir las elegidas. Escribe para acotar todo el catálogo, usa flechas y Enter para seleccionar o Escape para cerrar. Tras elegir se cierra el desplegable para no tapar Guardar.

Con Gemini Nano preparado en un navegador compatible, autoriza la IA en **Preferencias → Asistente**; este permiso compartido también activa el chat. Sin una cuenta de Google vinculada se desactiva al cambiar de cartera o recargar; consulta [Mercado y asistente](Mercado-y-asistente) para conocer la autorización por cuenta y los límites de sincronización. Abre **Sugerir etiquetas con IA** e introduce el nombre de la regla o del activo para solicitar una propuesta local opcional. El modelo solo recibe ese nombre y las primeras 50 etiquetas disponibles y no seleccionadas del catálogo; puede proponer hasta tres. Elige una propuesta para añadirla al borrador y revisa la vista previa resultante antes de guardar. Las sugerencias pueden ser incorrectas, no crean etiquetas ni guardan reglas y no modifican movimientos. No se consultan fuentes externas; cancelar o revocar el permiso detiene la solicitud de Brújula y la generación puede tardar varios minutos.

## Etiqueta movimientos existentes con una regla

En la lista de reglas, pulsa **Aplicar a existentes** junto a una regla por nombre de movimiento. Brújula busca los movimientos de la cartera activa que la cumplen, indica cuántos coinciden y a cuántos les falta alguna de sus etiquetas, y pide confirmación. Solo añade las etiquetas que faltan: conserva las existentes. Si un movimiento ya tiene cinco etiquetas, las sobrantes se omiten y se avisa. En una cartera linkada, las etiquetas se guardan en las carteras de origen. Si la operación se interrumpe, vuelve a aplicar la regla: los movimientos ya etiquetados no se modifican dos veces. Los vínculos a activos no participan en esta acción.

## Traslada etiquetas y reglas entre instalaciones

En **Preferencias → Etiquetas → Catálogo**, pulsa **Exportar configuración** para descargar un JSON versionado o **Importar configuración** para seleccionar uno. Solo se aceptan archivos de configuración de etiquetas de Brújula de hasta 20 MB; antes de guardar se pide confirmación.

El archivo contiene tu catálogo privado, las reglas automáticas por nombre y los vínculos a activos. Estos vínculos pueden incluir nombres de activos e ISIN; guarda el archivo de forma segura. **No** contiene clases económicas, asignaciones a movimientos, movimientos ni otros datos financieros. Para trasladar clases, asignaciones y datos de una cartera, usa la copia de seguridad compatible de la cartera.

La importación combina la configuración con la cuenta activa: añade etiquetas, reglas y vínculos nuevos; si ya existe una etiqueta, un nombre de regla normalizado o una clave de activo, conserva la entrada existente. No reetiqueta el historial.

## Etiqueta movimientos existentes

En **Movimientos**, pulsa **+ Etiqueta** y selecciona una etiqueta existente. Busca una o varias separando los términos con comas; se muestran las coincidencias de cualquiera de ellos para que puedas seleccionarlas. Para crear una etiqueta que falte, busca su nombre sin comas y elige **Crear y asignar**; la etiqueta nueva y la asignación se guardan juntas al pulsar **Guardar etiquetas**. Si cancelas, no se guarda. Desmarcar quita la asignación, no la entrada del catálogo. Cada movimiento admite hasta cinco etiquetas.

En la lista de movimientos, usa las casillas de las filas o **Seleccionar filtrados** en la barra de selección para elegir hasta **10.000 movimientos en local** o **200 en la web alojada**. La barra muestra cuántos has seleccionado; pulsa **Etiquetar selección** para editar sus etiquetas o **Limpiar selección** para desmarcarlos. La selección incluye las filas que coinciden con los filtros aunque aún no se hayan mostrado en la lista. Si superas el límite, acota los filtros; no se hace una selección parcial silenciosa.

Seleccionar movimientos no altera el orden de la tabla. En el editor aparecen primero las etiquetas asignadas a todos o a algunos de los movimientos seleccionados, respetando el orden del catálogo dentro de cada grupo. Una casilla marcada indica que todos tienen la etiqueta; un guion indica que solo algunos. Al desmarcarla, se quita únicamente donde ya estaba asignada. Al marcar una etiqueta no asignada, se aplica a todos los movimientos seleccionados: puedes combinar altas y bajas en un mismo guardado. **Guardar + vincular** también aplica las etiquetas nuevas elegidas en esta edición a futuros movimientos del activo.

Las tarjetas del desglose por activo permiten conjuntos mayores, previa confirmación si superan el tamaño de lote. En local se guardan hasta 10.000 asignaciones por lote, en una transacción SQLite; en alojado se mantienen los lotes de 200. El autoetiquetado, la recuperación de asignaciones de una copia y la importación del catálogo usan estos mismos tamaños. Varios lotes no forman una única operación atómica: si uno falla, revisa el progreso y reintenta lo pendiente.

## Filtra movimientos por etiquetas

En **Movimientos**, usa **Filtrar por etiquetas** para añadir una o varias. Tanto la lista como **Análisis del periodo** incluyen únicamente los movimientos que tienen todas las etiquetas seleccionadas, una sola vez por movimiento. Para ver movimientos sin asignación, elige **Sin etiqueta**: sustituye las etiquetas seleccionadas y, al elegir una etiqueta, se desactiva. Las etiquetas elegidas aparecen solo en **Filtros activos**: quita cada una con **×** o pulsa **Limpiar etiquetas**, a la derecha de esa fila, sin cambiar los demás filtros.

El número del menú cuenta los movimientos que coinciden con la búsqueda y los filtros activos, incluido el periodo elegido. Es independiente del número de filas marcadas para acciones masivas.

Abre **Filtros**, junto al buscador de movimientos, para elegir los tipos y las fechas. En **Periodo**, elige **En lo que va de año** para incluir desde el 1 de enero hasta hoy, o selecciona entre los plazos disponibles de hasta 5 años. Los plazos por meses incluyen el mes natural actual. Los periodos predefinidos avanzan con el calendario; también puedes elegir **Todo el historial** o editar las fechas para fijar un intervalo personalizado.

En **Análisis del periodo**, despliega **Ver actividad mensual y desgloses** para ordenar el desglose por activo por número de movimientos (opción inicial) o nombre. En **Ver desglose por etiqueta**, ordena por volumen, flujo neto absoluto, número de movimientos o nombre. Estos controles solo cambian el orden, no los filtros ni los importes.

## Asigna una clase económica a cada etiqueta

En **Catálogo**, pulsa **Editar** y elige **Clase económica**: consumo, ingreso, inversión, renta de inversión, transferencia propia o **Sin clase**. El cambio se guarda al elegirlo y, si hay movimientos asignados, requiere confirmación. Afecta a todas tus carteras; las excepciones manuales prevalecen. Finanzas personales lo usa para el análisis personal y los límites de gasto; la dirección del efectivo sigue saliendo de cada movimiento. Un pago saliente sin clasificar también puede contar en un límite de su etiqueta.

Asigna clase a las etiquetas que describen una finalidad (*supermercado*, *nómina*) y deja sin clase las descriptivas (*vacaciones*, *compartido*). Si un movimiento tiene etiquetas con clases distintas, queda en conflicto y no cuenta hasta que lo resuelvas en **Finanzas personales → Excepciones**. Consulta [Finanzas personales](Finanzas-personales).

Renombrar una etiqueta conserva su clase; al fusionar, prevalece la clase de destino si existe y, si no, se conserva la de origen. Eliminarla elimina su clase. Las clases son privadas de tu usuario y no forman parte del archivo de etiquetas y reglas; las copias JSON de Brújula versión 12 las incluyen.

## Renombra y elimina con seguridad

Renombrar/eliminar desde Catálogo afecta a tus asignaciones en todas las carteras, aunque la búsqueda esté filtrada. La confirmación indica movimientos, reglas y vínculos afectados, así como la clase resultante. También pueden cambiar los límites actuales y futuros, cuyo recuento no está disponible; el historial pasado se conserva. Una regla o vínculo que quede sin etiquetas se elimina. Eliminar una etiqueta nunca borra movimientos; renombrarla como otra existente las fusiona sin duplicados.

Las etiquetas son privadas por usuario, también en carteras compartidas; el vocabulario se reutiliza entre tus carteras. Si una operación termina parcialmente, lo guardado se conserva y **Reintentar lo pendiente** continúa lo que falta.

**Relacionado:** [Importaciones](Importaciones) · [Privacidad](Privacidad-y-copias)
