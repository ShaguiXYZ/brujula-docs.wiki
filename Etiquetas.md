# Etiquetas y reglas automáticas

[Inicio](Inicio) · [English](Labels) · **Español**

## Dos tareas, dos espacios

| Catálogo | Automatización |
| --- | --- |
| Crea, encuentra, renombra o elimina tu vocabulario. | Define reglas por nombre o vínculos a activos para futuros movimientos. |

Abre **Preferencias → Etiquetas**. Ambas listas ofrecen búsqueda y páginas de diez resultados. Automatización permite filtrar por nombre o activo y buscar nombres, etiquetas e ISIN.

En **Catálogo**, escribe parte del nombre para ver sugerencias y elige una con las flechas y Enter, o pulsa con el ratón. La lista se filtra por la etiqueta elegida; también puedes seguir escribiendo para buscar.

En **Automatización**, busca por nombre de movimiento o activo, ISIN o etiqueta. Separa los términos con comas para mostrar coincidencias de cualquiera; un solo término sigue funcionando como hasta ahora.

Usa las pestañas **Catálogo** y **Automatización** para cambiar de espacio. Con una pestaña enfocada, también puedes cambiar la selección con las flechas, Inicio y Fin.

![Catálogo con etiquetas ficticias y controles separados para crear y buscar](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/labels-catalog-en.png)

*Catálogo de demostración en inglés. Los recuentos corresponden a tus asignaciones, no a las de otros usuarios.*

## Crea una regla sin perder el borrador

1. Crea una etiqueta en **Catálogo**, sin escribir el prefijo visual `#`.
2. Abre **Automatización → Crear o configurar una regla**.
3. Elige nombre de movimiento o activo e indica su identidad.
4. Selecciona hasta cinco etiquetas existentes y guarda.

Puedes volver a Catálogo para crear una etiqueta que falte: el borrador se conserva y la nueva etiqueta aparece inmediatamente al regresar.

![Editor de reglas automáticas con un nombre exacto y una etiqueta ficticia](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/labels-automation-en.png)

*Demostración en inglés. Las reglas etiquetan automáticamente los movimientos nuevos; solo cambian el historial si eliges Aplicar a existentes.*

En las reglas por nombre de movimiento, marca **Interpretar como expresión regular** para usar patrones JavaScript sin distinguir mayúsculas y sin barras `/.../`. Usa `dividendo|interés` para **OR** (cualquiera de los términos) o `^(?=.*dividendo)(?=.*interés)` para **AND** (ambos términos, en cualquier orden). Sin `^` o `$`, el patrón puede coincidir dentro del nombre.

Se muestran hasta veinte sugerencias, sin repetir las elegidas. Escribe para acotar todo el catálogo, usa flechas y Enter para seleccionar o Escape para cerrar. Tras elegir se cierra el desplegable para no tapar Guardar.

## Etiqueta movimientos existentes con una regla

En la lista de reglas, pulsa **Aplicar a existentes** junto a una regla por nombre de movimiento. Brújula busca los movimientos de la cartera activa que la cumplen, indica cuántos coinciden y a cuántos les falta alguna de sus etiquetas, y pide confirmación. Solo añade las etiquetas que faltan: conserva las existentes. Si un movimiento ya tiene cinco etiquetas, las sobrantes se omiten y se avisa. En una cartera linkada, las etiquetas se guardan en las carteras de origen. Si la operación se interrumpe, vuelve a aplicar la regla: los movimientos ya etiquetados no se modifican dos veces. Los vínculos a activos no participan en esta acción.

## Traslada etiquetas y reglas entre instalaciones

En **Preferencias → Etiquetas → Catálogo**, pulsa **Exportar configuración** para descargar un JSON versionado o **Importar configuración** para seleccionar uno. Solo se aceptan archivos de configuración de etiquetas de Brújula de hasta 20 MB; antes de guardar se pide confirmación.

El archivo contiene tu catálogo privado, las reglas automáticas por nombre y los vínculos a activos. Estos vínculos pueden incluir nombres de activos e ISIN; guarda el archivo de forma segura. **No** contiene asignaciones a movimientos, movimientos ni otros datos financieros. Para trasladar asignaciones y datos de una cartera, usa la copia de seguridad de la cartera.

La importación combina la configuración con la cuenta activa: añade etiquetas, reglas y vínculos nuevos; si ya existe una etiqueta, un nombre de regla normalizado o una clave de activo, conserva la entrada existente. No reetiqueta el historial.

## Etiqueta movimientos existentes

En **Movimientos**, pulsa **+ Etiqueta** y selecciona una etiqueta existente. Busca una o varias separando los términos con comas; se muestran las coincidencias de cualquiera de ellos para que puedas seleccionarlas. Para crear una etiqueta que falte, busca su nombre sin comas y elige **Crear y asignar**; la etiqueta nueva y la asignación se guardan juntas al pulsar **Guardar etiquetas**. Si cancelas, no se guarda. Desmarcar quita la asignación, no la entrada del catálogo. Cada movimiento admite hasta cinco etiquetas. Las acciones masivas afectan a los movimientos seleccionados de la cartera activa; revisa la acción antes de guardar.

Usa las casillas de las filas o **Seleccionar filtrados** para elegir hasta **10.000 movimientos en local** o **200 en la web alojada**. La selección incluye las filas que coinciden con los filtros aunque aún no se hayan mostrado en la lista. Si superas el límite, acota los filtros; no se hace una selección parcial silenciosa.

El editor permite asignar o quitar las etiquetas elegidas, sin borrar otras asignaciones ni movimientos. Las tarjetas del desglose por activo permiten conjuntos mayores, previa confirmación si superan el tamaño de lote. En local se guardan hasta 10.000 asignaciones por lote, en una transacción SQLite; en alojado se mantienen los lotes de 200. El autoetiquetado, la recuperación de asignaciones de una copia y la importación del catálogo usan estos mismos tamaños. Varios lotes no forman una única operación atómica: si uno falla, revisa el progreso y reintenta lo pendiente.

## Asigna una clase económica a cada etiqueta

En **Catálogo**, cada etiqueta tiene un selector **Clase económica**: consumo, ingreso, inversión, renta de inversión, transferencia propia o **Sin clase**. El cambio se guarda al momento y se aplica a todos los movimientos con esa etiqueta, en todas tus carteras. Finanzas personales lo usa para el análisis personal y los límites de gasto; la dirección del efectivo sigue saliendo de cada movimiento.

Asigna clase a las etiquetas que describen una finalidad (*supermercado*, *nómina*) y deja sin clase las descriptivas (*vacaciones*, *compartido*). Si un movimiento tiene etiquetas con clases distintas, queda en conflicto y no cuenta hasta que lo resuelvas en **Finanzas personales → Excepciones**. Consulta [Finanzas personales](Finanzas-personales).

Renombrar una etiqueta conserva su clase; fusionarla con otra existente conserva la clase de la de destino; eliminarla elimina su clase. Las clases son privadas de tu usuario y no forman parte del archivo de etiquetas y reglas; las copias JSON de Brújula versión 12 las incluyen.

## Renombra y elimina con seguridad

Renombrar/eliminar desde Catálogo afecta a tus asignaciones en todas las carteras, aunque la búsqueda esté filtrada. Confirma el alcance indicado. Eliminar una etiqueta nunca borra movimientos; renombrarla como otra existente las fusiona sin duplicados.

Las etiquetas son privadas por usuario, también en carteras compartidas; el vocabulario se reutiliza entre tus carteras. Si una operación termina parcialmente, lo guardado se conserva y **Reintentar lo pendiente** continúa lo que falta.

**Relacionado:** [Importaciones](Importaciones) · [Privacidad](Privacidad-y-copias)
