# Mercado y asistente

[Inicio](Inicio) · [English](Market-and-assistant) · **Español**

## Comprende cada cifra antes de interpretarla

| Cifra | Qué describe |
| --- | --- |
| Coste registrado | Adquisiciones justificadas por tus registros y la convención de costes elegida. |
| Valor de mercado | Valoración con las cotizaciones disponibles, su moneda y su cobertura. |
| Resultado realizado | Resultado respaldado por ventas registradas y costes conocidos. |
| Patrimonio estimado | Efectivo y componentes de valoración disponibles, con las limitaciones indicadas. |

Una cotización ausente no equivale a precio cero. Un coste desconocido no se convierte en una ganancia inventada. Revisa las explicaciones sobre fuente, fecha, cobertura parcial y moneda propuesta.

## Encuentra y vincula datos de mercado

1. En la aplicación unificada para móvil/escritorio, obtén una [clave personal gratuita de Alpha Vantage](https://www.alphavantage.co/support/#api-key).
2. Abre **Preferencias → Mercado**, guarda la clave y mantenla privada. Brújula la conserva solo en ese navegador; no la sincroniza con Drive.
3. Busca la cotización adecuada y comprueba símbolo/mercado y moneda.
4. Añade/selecciona solo los activos que quieras seguir y vincula posiciones compatibles cuando corresponda.

La clave gratuita normal permite 25 consultas al día. Brújula solicita datos al pulsar Buscar o Actualizar y conserva resultados en caché durante 24 horas. Al abrir una cartera también inicia una actualización automática de cierres si hay un proveedor configurado y faltan cotizaciones guardadas utilizables o tipos EUR/USD para posiciones abiertas enlazadas compatibles. Reutiliza los cierres completos guardados, aunque sean antiguos, y no programa actualizaciones periódicas ni reintenta automáticamente los fallos durante la misma apertura. Cada símbolo sin caché puede consumir una consulta de historial diario, incluida esta actualización inicial. El proveedor puede devolver resultados limitados; acota por nombre, símbolo o mercado.

Guardar una clave o dirección de proxy distinta y no vacía en **Preferencias → Mercado** también actualiza los cierres de posiciones abiertas enlazadas compatibles, respetando la misma caché y cuotas. Escribir, guardar el mismo valor o quitar un proveedor no solicita cotizaciones. Preferencias muestra la carga y los posibles errores; conserva los cierres anteriores, y guardar la configuración no garantiza que el proveedor responda ni que las cotizaciones sean más recientes.
Cada dirección de proxy tiene su propia caché de búsquedas e histórico; cambiar de dirección no reutiliza respuestas guardadas de otro proxy.

Las cotizaciones pueden estar retrasadas, no disponibles o no admitidas. Brújula envía a Alpha Vantage únicamente la búsqueda o símbolo elegido y tu clave API, nunca tus movimientos. Leer esta guía no requiere conectarse a un proveedor. Los tipos EUR/USD vienen del BCE a través de Frankfurter, sin clave ni cuota de Alpha Vantage. Si se agota el límite diario de Alpha Vantage o un proveedor no responde, Brújula muestra el último histórico guardado en lugar de fallar. Yahoo no se ofrece directamente en la PWA porque sus endpoints no oficiales bloquean CORS y sus condiciones restringen la recogida automatizada sin permiso previo. El repositorio incluye un Worker gratuito de Cloudflare listo para desplegar (`workers/market-proxy`) que ofrece búsqueda e histórico de Yahoo, incluidas ISIN europeas; despliégalo con tu propia cuenta gratuita e indica su dirección https en **Ajustes → Mercado**. El proxy recibe el texto buscado y los símbolos guardados, nunca movimientos ni importes.

Al actualizar la comparación o los cierres en la PWA, los cierres USD de Yahoo o Alpha Vantage se valoran en EUR con tipos históricos para incluir las posiciones enlazadas compatibles en el total de la cartera. Las cotizaciones guardadas conservan su moneda de origen; la conversión se aplica al calcular la valoración o mostrar los gráficos. Comprueba el recuento de cobertura: las posiciones sin cotización siguen excluidas, no se valoran a cero.

Elige el periodo de comparación en **Mercado** para actualizar el gráfico. En el análisis detallado de mercado del resumen, **Periodo cargado** analiza solo datos ya cargados; las fechas reales observadas y exclusiones se muestran junto al control.

**En lo que va de año** (desde el 1 de enero) es la opción por defecto para las comparaciones de mercado, la evolución de cartera y el análisis del periodo cargado, salvo que se restaure una elección guardada. Puedes elegir otros periodos, incluidos 2 o 5 años. Los demás intervalos de mercado son móviles: el análisis del resumen cuenta desde la última observación cargada, mientras que la consulta de Mercado cuenta desde la fecha actual. Mercado muestra solo los cierres cargados dentro del periodo elegido; actualiza para solicitar datos más recientes. No se ofrece **Todo el historial** porque el proveedor puede limitarlo. Seleccionar un periodo no garantiza que existan cotizaciones suficientes; comprueba las fechas y la cobertura mostradas. Del 1 al 15 de enero aparece un acceso opcional a los últimos 12 meses. Al elegirlo en Mercado se sigue el comportamiento habitual de consulta al proveedor.

## Cuándo aparece Mercado en el Resumen

El Resumen muestra la pestaña Mercado cuando la cartera activa tiene posiciones abiertas o movimientos de mercado, como compras, ventas o recepciones gratuitas. Los dividendos por sí solos no añaden secciones de mercado. La página principal **Mercado** sigue disponible en la navegación.

Si todas las posiciones están cerradas, el Resumen conserva una vista histórica de Mercado y un acceso a Movimientos, pero oculta la composición y la rentabilidad actuales. La evolución histórica y la comparación aparecen solo si sus datos ya están cargados; el Resumen no consulta ni actualiza cotizaciones solo para completar esta vista.

### Compara tu cartera con el mercado

1. En **Mercado**, enlaza las cotizaciones de tus posiciones abiertas, selecciona los activos de referencia y actualiza la comparación.
2. Abre **Resumen → Mercado → Ver comparación de mercado cargada**. La línea de tu cartera aparece automáticamente junto a las referencias seleccionadas; no necesita una casilla adicional.
3. Revisa el recuento de posiciones incluidas y las variaciones porcentuales desde la primera observación cargada de cada serie. El Resumen usa el mismo periodo, moneda mostrada y cálculo de comparación que Mercado, sin solicitar más datos.

La línea de cartera aplica **las cantidades actuales a los cierres históricos**. Excluye efectivo y no reconstruye operaciones, ingresos ni retiradas del pasado: compara la composición actual con las referencias, no tu rentabilidad histórica real. Las posiciones sin enlaces compatibles quedan excluidas y se indica la cobertura parcial. La comparación histórica necesita al menos dos fechas de cierre comunes dentro del periodo elegido para todas las posiciones enlazadas compatibles, con los tipos de cambio necesarios. Si faltan esos datos, no se dibuja la línea de cartera y el Resumen explica qué hace falta. La comparación de cartera en directo mantiene la limitación a posiciones enlazadas en EUR.

### Sigue el coste invertido y el valor de mercado en el tiempo

Abre **Resumen → Mercado → Ver evolución histórica · solo inversiones**. Este gráfico independiente reconstruye las cantidades y el coste de adquisición restante que tenías **en cada fecha**, usando compras, ventas y saldos de posiciones confirmados registrados. El valor de mercado usa esas cantidades históricas y cierres diarios compatibles, con conversión histórica de moneda. Las posiciones hoy cerradas pueden contribuir mientras las tenías si conservan sus enlaces de mercado y cotizaciones.

Elige el periodo histórico para examinar datos ya cargados. Si no hay al menos dos fechas utilizables, pulsa **Cargar cierres históricos** en esta sección; es una consulta manual al proveedor. Actualizar la comparación o los cierres también pone esas cotizaciones a disposición del gráfico histórico. Las cotizaciones guardadas permanecen en este navegador al recargar, hasta las últimas 2.000 observaciones de cada serie; las instalaciones anteriores que guardaban solo un cierre necesitan primero una actualización manual.

Revisa la cobertura: se excluyen posiciones sin enlace, divisa compatible o histórico utilizable. Se omiten fechas sin un cierre necesario para una posición activa incluida; no se valoran a cero. El coste desconocido sigue siendo desconocido y los saldos confirmados pueden limitar hasta dónde se reconstruyen las posiciones. La diferencia entre líneas es el valor no realizado frente al coste restante, **no las aportaciones acumuladas ni la rentabilidad total**: no suma ganancias realizadas, dividendos ni efectivo.

En **Ganancias y pérdidas por posición**, usa **Ordenar por** para mostrar primero el mayor resultado monetario (opción inicial), la mayor rentabilidad o las posiciones de la A a la Z. Las barras mantienen una escala monetaria común. Al ordenar por rentabilidad, los porcentajes no disponibles aparecen después de los disponibles; las posiciones sin datos suficientes siguen visibles y no cuentan como resultado cero.

### Clasifica todas las posiciones abiertas

1. En **Resumen → Mercado**, abre **Análisis detallado → Configurar exposición por sector, región y divisa**.
2. Pulsa **Sugerir clasificaciones** para abrir la lista editable de todas las posiciones abiertas. En cada fila aparecen los valores guardados en este navegador; introduce o actualiza el sector, la región y la exposición a divisa que correspondan.
3. En una acción vinculada compatible —incluidas las cotizaciones estadounidenses admitidas a través del proxy de Yahoo— pulsa **Sugerir** en su fila para completar solo el sector y el país del emisor que estén vacíos. Se usa tu clave personal de Alpha Vantage guardada en **Preferencias → Mercado**. Revisa las sugerencias y pulsa **Guardar todas las clasificaciones**.

Las sugerencias son opcionales y se consultan de una en una; abrir la lista no solicita datos para todas las posiciones. Cada consulta sin caché consume una petición del mismo cupo diario personal que los datos de mercado, y los resultados correctos se guardan en la caché del navegador durante 24 horas. Si falla la actualización y hay una sugerencia anterior en caché, la aplicación indica que tiene más de 24 horas para que la revises antes de guardarla. La cobertura depende de la cotización. El país del emisor no indica dónde obtiene sus ingresos la empresa. No se infieren desgloses de fondos o ETF ni la exposición a divisa; clasifica esos campos manualmente.

## Utiliza el asistente con criterio

El asistente explica la información disponible de la cartera seleccionada. Su configuración está en **Preferencias → Asistente**; se mantienen los controles de propiedad del perfil.

La disponibilidad del modelo depende de tu instalación y dispositivo. Un modelo local habilitado puede requerir descarga y recursos del equipo. No ejecuta operaciones ni sustituye asesoramiento profesional: contrasta las cifras importantes con tus registros y sus explicaciones de cálculo.

**Relacionado:** [Finanzas personales](Finanzas-personales) · [Ayuda](Ayuda)
