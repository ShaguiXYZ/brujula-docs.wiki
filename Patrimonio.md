# Patrimonio neto

[Inicio](Inicio) · [English](Wealth) · **Español**

## Consulta tu balance

La pestaña **Resumen** muestra una tarjeta compacta con el **Patrimonio neto registrado**. Pulsa **Ver balance completo** o abre la pestaña **Patrimonio** para consultar y editar sus registros.

La cifra suma la cartera activa y los activos externos que registres, y resta las deudas pendientes que registres. Si todavía no has añadido saldos externos, muestra solo la cartera activa. Es una fotografía en EUR con fecha, no una rentabilidad ni un balance completo de la economía doméstica; las valoraciones externas pueden ser de fechas distintas.

Consulta las notas junto al balance y al histórico para conocer fechas de valoración, estimaciones y límites de cada cifra.

## Añade activos y deudas

1. En **Patrimonio**, elige **Añadir un activo externo** para registrar una vivienda, ahorro, plan de pensiones, vehículo u otro activo que no esté ya representado en la cartera activa.
2. En el diálogo, introduce su valor actual en EUR y la fecha a la que corresponde, y guarda. Usa **Editar** en el registro cuando tengas una valoración más reciente.
3. Elige **Añadir una deuda externa** e introduce en el diálogo el importe pendiente actual y su fecha. Para una hipoteca, usa el principal que queda según el banco, no el préstamo original ni la suma de las cuotas pagadas. Brújula no calcula la deuda restante a partir de los movimientos registrados.

El diálogo mantiene el balance en su sitio. Pulsa **Cancelar**, ciérralo o utiliza Escape para volver; si has modificado el formulario, confirma si quieres descartar los cambios sin guardar.

Si las cuotas de la hipoteca ya están registradas en la cartera, afectan a su saldo de efectivo. La deuda debe seguir reflejando el importe que queda por pagar: el principal amortizado se refleja en un saldo menor, no se añade de nuevo como activo. Las cuotas futuras previstas afectan a la previsión de efectivo de **Finanzas personales**; no reducen automáticamente la deuda ni calculan un patrimonio neto futuro.

## Entiende el valor de la cartera

La cartera activa usa el efectivo calculado y los precios de mercado disponibles. Una posición sin cotización utilizable puede usar el coste invertido conocido, que no equivale al valor de mercado. Revisa las fechas de cotización en **Cartera**. Si el efectivo es ambiguo, hay ventas de posiciones sin resolver o un importe no se puede calcular de forma segura, el total queda no disponible en lugar de sustituirse por un cero estimado. Sin un cierre de efectivo confirmado, puede partir de 0 EUR estimados más los movimientos registrados.

Si la cartera activa es linkada, los datos de sus fuentes ya están incluidos; no añadas ni sumes sus saldos por separado. Los registros solapados entre fuentes no se deduplican.

## Consulta la evolución del patrimonio

1. En **Patrimonio**, pulsa **Guardar fotografía de hoy** cuando quieras conservar el balance actual. Se guarda como máximo una fotografía por fecha; sustituir la de hoy requiere confirmación.
2. Consulta el gráfico y la última fotografía para comparar el patrimonio neto, la cartera activa, los activos externos y las deudas pendientes. Pasa el ratón por un punto o desplaza el foco del teclado hasta él para consultar la fecha y el patrimonio registrado. Pulsa **Fotografías anteriores** para consultar todas las anteriores en un diálogo. El histórico empieza con la primera fotografía guardada; Brújula no reconstruye valores anteriores.
3. Usa **Exportar patrimonio, histórico y previsiones** para incluir las fotografías en tu copia JSON privada.

Las fotografías solo se guardan en este navegador. Registran el valor calculado de la cartera y sus componentes de efectivo e inversiones, además de los totales de activos y deudas externos y la fecha más antigua introducida para cada grupo. El histórico identifica el efectivo inicial estimado, las posiciones valoradas por coste conocido en vez de por precio de mercado, los precios ausentes y las cotizaciones antiguas cuando corresponde. Si hay posiciones sin valor de mercado utilizable ni coste conocido, no se puede guardar una fotografía completa de la cartera.

El cambio entre fotografías es una variación absoluta del patrimonio registrado, no una rentabilidad de inversión: puede incluir aportaciones, retiradas, cambios en saldos externos, variaciones de precios y diferencias entre fechas de valoración. No se infiere ningún histórico anterior. Los JSON de versiones previas siguen siendo importables, pero no contienen fotografías; al importarlos, el histórico actual se sustituye por uno vacío.

## Planifica objetivos financieros

1. En **Patrimonio**, elige **Añadir un objetivo financiero**. Introduce el nombre, el importe objetivo, la aportación mensual, el día del mes y la fecha objetivo. Elige **Manual** para actualizar tú el saldo, o **Seguir etiquetas** para calcularlo a partir de movimientos etiquetados.
2. Consulta la tarjeta de progreso. Muestra cuánto falta, la aportación mensual necesaria para alcanzar la meta y el resultado del plan que has indicado. Edita el objetivo si cambian el saldo, las aportaciones o las fechas; elimínalo cuando ya no lo necesites.

En modo manual, indica el saldo ahorrado y la fecha a la que corresponde. En modo automático, selecciona una o varias etiquetas e introduce el saldo inicial y su fecha. Solo coinciden los movimientos que tienen **todas** las etiquetas del objetivo; cada movimiento admite hasta cinco etiquetas. Brújula suma los movimientos de efectivo coincidentes que salen de la cartera y resta los que entran, siempre que sean posteriores a la fecha inicial. Cada movimiento se cuenta una sola vez por objetivo. Usa importes netos registrados en EUR: no cuenta tasas, impuestos, comisiones, movimientos «Otros» ni recepciones gratuitas. No verifica que el dinero haya llegado a una cuenta de ahorro; revisa los movimientos relacionados. Si un movimiento admitido también contribuye a otro objetivo automático, ambos muestran un aviso: evita contar dos veces el mismo ahorro. Si las entradas superan el saldo inicial, el saldo se limita a cero y aparece un aviso. Al cambiar de automático a manual, se copia el saldo calculado actual como saldo manual de hoy.

Al actualizar desde una versión anterior, revisa los objetivos automáticos con varias etiquetas: antes bastaba con una coincidencia, por lo que su saldo calculado y su progreso pueden cambiar. La actualización no modifica las etiquetas ni los movimientos guardados. Actualiza todos los dispositivos que uses para consultar estos objetivos: las versiones anteriores seguirán aplicando el criterio antiguo.

El alta y la edición se realizan en un diálogo. La página permanece en su sitio mientras está abierto; si es necesario, desplázate dentro del diálogo. Pulsa **Cancelar**, **Cerrar** o Escape para volver al balance; si has cambiado el formulario, Brújula pregunta antes de descartar los cambios.

El escenario cuenta aportaciones mensuales en el día elegido, desde la próxima fecha disponible hasta la fecha objetivo, incluida si coincide; en los meses más cortos usa su último día. El importe mensual necesario divide lo que falta entre esas fechas y se redondea al céntimo superior. El importe proyectado solo usa el saldo ahorrado y esas aportaciones: no supone intereses, rentabilidad de inversiones, inflación ni impuestos, y no es una predicción ni asesoramiento de inversión. Si el plazo ya pasó o no queda ninguna fecha de aportación, actualiza el objetivo; no interpretes el resultado como una previsión.

Los saldos de los objetivos se introducen por separado, no se vinculan a los saldos de la cartera ni se suman al patrimonio neto. Evita contar el mismo ahorro en ambos lugares al interpretar las cifras.

### Relaciona movimientos con un objetivo

1. Asigna etiquetas personales a los movimientos pertinentes en **Movimientos**. En el formulario del objetivo, busca etiquetas existentes y elige una sugerencia o escribe la etiqueta completa y pulsa **Añadir**; para quitar una selección, pulsa su etiqueta. Los movimientos relacionados deben tener todas las etiquetas seleccionadas. En modo manual solo se muestran como contexto; en automático determinan el saldo calculado.
2. Pulsa **Ver movimientos** en el objetivo para revisar las coincidencias en un diálogo sin expandir la tarjeta. La lista muestra los importes registrados, también de movimientos fuera del periodo de cálculo; carga más si lo necesitas. Cierra el diálogo o pulsa Escape para volver al objetivo.
3. Edita el objetivo para cambiar o quitar etiquetas. Si renombras, fusionas o eliminas alguna, selecciona tú la actual correspondiente; el objetivo avisa si falta alguna.

La asociación usa el nombre de cada etiqueta: si la eliminas y vuelves a crear otra con el mismo nombre, coincidirá de nuevo. Las etiquetas y asignaciones son privadas para ti, también en carteras compartidas. Comprueba las coincidencias: las carteras linkadas pueden contener registros solapados y un importe etiquetado no demuestra que sea ahorro disponible. Si falta alguna etiqueta seleccionada o los datos de la cartera no están disponibles, el saldo automático aparece como no disponible en lugar de mostrar un resultado parcial o el saldo inicial.

## Define una asignación objetivo

1. Abre **Resumen → Mercado** y despliega **Asignación objetivo**, que aparece plegada por defecto. Introduce el porcentaje que quieres para cada clase de activo. La suma debe ser del 100 %; puedes dejar todos los valores en cero hasta que tengas un plan.
2. Despliega **Clasificar posiciones abiertas** y asigna manualmente una clase a cada posición. Brújula no deduce la exposición subyacente de fondos o valores. Pulsa **Guardar asignación objetivo** para conservar los porcentajes y las clasificaciones en esta cartera y usuario.
3. Compara el porcentaje actual, el objetivo y la diferencia en puntos porcentuales de cada clase. Los porcentajes actuales se normalizan entre las posiciones clasificadas que tienen un cierre de mercado compatible ya cargado; no representan toda la cartera. El indicador de cobertura muestra qué parte del valor cotizado se incluye.

Se excluyen el efectivo y las posiciones sin un cierre compatible cargado; no se estima su valor de mercado. Las fechas de cierre pueden variar y la comparación usa la moneda de visualización. No consulta datos de mercado, ejecuta operaciones, recomienda cambios ni constituye una valoración completa. Las clasificaciones se conservan aunque una posición no tenga temporalmente un cierre compatible.

## Guarda una copia privada

Los activos externos, las deudas, las fotografías, los objetivos financieros y sus modos de seguimiento, las asignaciones objetivo y las previsiones de efectivo son privados para tu usuario y cartera activa. Se guardan localmente y se incluyen en la copia cifrada opcional de Google Drive cuando se sincroniza. Usa **Exportar patrimonio privado, objetivos, asignación y previsiones** para crear un JSON independiente o trasladar los datos manualmente; al importarlo, solo sustituye esos registros privados, no los movimientos, las etiquetas ni los saldos de la cartera. Los JSON de patrimonio antiguos siguen siendo importables, pero no incluyen objetivos ni asignación objetivo; al importarlos, esos datos actuales se sustituyen por una lista de objetivos vacía y una asignación sin configurar. Los objetivos antiguos con etiqueta siguen en modo manual. Guarda ambos archivos de forma segura.

Los objetivos con una sola etiqueta se migran automáticamente. Las versiones anteriores de Brújula no pueden leer el nuevo formato de patrimonio; actualiza todos los dispositivos antes de restaurar o sincronizar una copia que lo contenga.

**Relacionado:** [Finanzas personales](Finanzas-personales) · [Carteras](Carteras) · [Privacidad y copias](Privacidad-y-copias)
