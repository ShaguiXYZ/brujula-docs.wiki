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

### Mostrar logotipos de activos

1. Abre **Ajustes → Mercado**.
2. Activa **Permitir solicitudes de imágenes a Logo.dev** para autorizar al navegador a solicitar esas imágenes.

La solicitud va directamente a Logo.dev y usa el ISIN de la posición enlazada o, si no está disponible, el símbolo de mercado guardado. El proveedor recibe ese identificador y la dirección IP del navegador, no tus movimientos ni importes. Los logotipos pueden aparecer en posiciones, movimientos asociados a posiciones enlazadas, resultados de búsqueda, activos de comparación, desgloses de composición y análisis por posición. La elección se guarda solo en este dispositivo; desactívala para impedir solicitudes a Logo.dev, aunque un proveedor de mercado configurado puede seguir mostrando sus propios logotipos. Si no hay una imagen disponible, Brújula mantiene el monograma. En fondos, la consulta por ISIN puede mostrar el logotipo del emisor en vez del diseño específico del fondo.

La opción solo está disponible si quien mantiene la instalación configura una clave publicable de Logo.dev. El CDN Community gratuito incluye 500.000 solicitudes de imágenes al mes; al alcanzar su límite estricto, dejan de cargarse hasta el mes siguiente, sin cambio ni cargo automático a un plan de pago. Revisa las condiciones de atribución de Logo.dev antes de un uso comercial.

Las cotizaciones pueden estar retrasadas, no disponibles o no admitidas. Brújula envía a Alpha Vantage únicamente la búsqueda o símbolo elegido y tu clave API, nunca tus movimientos. Leer esta guía no requiere conectarse a un proveedor. Los tipos EUR/USD vienen del BCE a través de Frankfurter, sin clave ni cuota de Alpha Vantage. Si se agota el límite diario de Alpha Vantage o un proveedor no responde, Brújula muestra el último histórico guardado en lugar de fallar. Yahoo no se ofrece directamente en la PWA porque sus endpoints no oficiales bloquean CORS y sus condiciones restringen la recogida automatizada sin permiso previo. El repositorio incluye un Worker gratuito de Cloudflare listo para desplegar (`workers/market-proxy`) que ofrece búsqueda e histórico de Yahoo, incluidas ISIN europeas; despliégalo con tu propia cuenta gratuita e indica su dirección https en **Ajustes → Mercado**. El proxy recibe el texto buscado y los símbolos guardados, nunca movimientos ni importes.

El proveedor Yahoo y la dirección del proxy se guardan en tus preferencias privadas. Las URL de fuentes del asistente también se guardan por cuenta, y las clasificaciones de exposición y flujos se asocian al usuario y a la cartera. En la aplicación local/móvil, estas preferencias se incluyen en la copia cifrada de Google Drive; en las cuentas alojadas se guardan en registros privados de Firestore. Las claves API no se incluyen en copias remotas. Evita incluir contraseñas o tokens de acceso en las URL: las preferencias alojadas son privadas para tu cuenta, pero Brújula no las cifra por separado.

Al actualizar la comparación o los cierres en la PWA, los cierres USD de Yahoo o Alpha Vantage se valoran en EUR con tipos históricos para incluir las posiciones enlazadas compatibles en el total de la cartera. Las cotizaciones guardadas conservan su moneda de origen; la conversión se aplica al calcular la valoración o mostrar los gráficos. Comprueba el recuento de cobertura: las posiciones sin cotización siguen excluidas, no se valoran a cero.

Elige el periodo de comparación en **Mercado** para actualizar el gráfico. En el análisis detallado de mercado del resumen, **Periodo cargado** analiza solo datos ya cargados; las fechas reales observadas y exclusiones se muestran junto al control.

**En lo que va de año** (desde el 1 de enero) es la opción por defecto para las comparaciones de mercado, la evolución de cartera y el análisis del periodo cargado, salvo que se restaure una elección guardada. Puedes elegir otros periodos, incluidos 2 o 5 años. Los demás intervalos de mercado son móviles: el análisis del resumen cuenta desde la última observación cargada, mientras que la consulta de Mercado cuenta desde la fecha actual. Mercado muestra solo los cierres cargados dentro del periodo elegido; actualiza para solicitar datos más recientes. No se ofrece **Todo el historial** porque el proveedor puede limitarlo. Seleccionar un periodo no garantiza que existan cotizaciones suficientes; comprueba las fechas y la cobertura mostradas. Del 1 al 15 de enero aparece un acceso opcional a los últimos 12 meses. Al elegirlo en Mercado se sigue el comportamiento habitual de consulta al proveedor.

## Cuándo aparece Mercado en el Resumen

El Resumen muestra la pestaña Mercado cuando la cartera activa tiene posiciones abiertas o movimientos de mercado, como compras, ventas o recepciones gratuitas. Los dividendos por sí solos no añaden secciones de mercado. La página principal **Mercado** sigue disponible en la navegación.

Si todas las posiciones están cerradas, el Resumen conserva una vista histórica de Mercado y un acceso a Movimientos, pero oculta la composición y la rentabilidad actuales. La evolución histórica y la comparación aparecen solo si sus datos ya están cargados; el Resumen no consulta ni actualiza cotizaciones solo para completar esta vista.

### Explora la composición de tu cartera

Pasa el ratón por una posición de la lista de composición para destacar su sector del anillo: el sector aumenta suavemente de grosor, los demás se atenúan y la fila correspondiente muestra un acento de color. Al recorrer un sector del anillo se destaca su posición y la lista se desplaza suavemente para mostrarla, sin mover la página.

El centro muestra temporalmente el porcentaje y el importe de esa posición. Cuando tanto el ratón como el foco del teclado salen del gráfico, vuelve el total. Usa **Tab** para recorrer sectores y posiciones sin ratón; el desplazamiento bajo un puntero inmóvil no sustituye la selección del teclado.

Este resaltado no modifica posiciones ni valoraciones. Si tu dispositivo solicita reducir el movimiento, el énfasis y el desplazamiento de la lista se aplican sin animación.

### Compara tu cartera con el mercado

1. En **Mercado**, enlaza las cotizaciones de tus posiciones abiertas, selecciona los activos de referencia y actualiza la comparación.
2. Abre **Resumen → Mercado → Ver comparación de mercado cargada**. La línea de tu cartera aparece automáticamente junto a las referencias seleccionadas; no necesita una casilla adicional.
3. Revisa el recuento de posiciones incluidas y las variaciones porcentuales desde la primera observación cargada de cada serie. El Resumen usa el mismo periodo, moneda mostrada y cálculo de comparación que Mercado, sin solicitar más datos.

La comparación usa líneas finas continuas, una referencia de cero destacada y una leyenda con el color y el último porcentaje de cada serie. Solo queda marcado el último dato para que los históricos densos se lean con claridad; no se eliminan observaciones.

Mueve el ratón por el área del gráfico para comparar una fecha: una guía vertical se ajusta a la fecha observada más cercana y una tarjeta conjunta muestra el color, nombre, cierre en la moneda mostrada y variación porcentual normalizada de cada serie. Un cierre ausente aparece como **Sin observación**; no se interpola ni se sustituye por el de otra fecha. Enfoca el gráfico o un punto y usa **Izquierda/Derecha** para recorrer las observaciones, **Inicio/Fin** para ir a la primera/última y **Escape** para ocultar los detalles. En pantallas estrechas, el gráfico se desplaza horizontalmente para mantener legibles los ejes; la navegación con teclado también lleva la fecha seleccionada a la vista.

La tarjeta se desliza suavemente al lado opuesto para dejar libre la fecha seleccionada, sin oscilar cerca del centro. Los valores se actualizan de inmediato; si tu dispositivo solicita reducir el movimiento, la tarjeta cambia de lado sin animación.

La línea de cartera aplica **las cantidades actuales a los cierres históricos**. Excluye efectivo y no reconstruye operaciones, ingresos ni retiradas del pasado: compara la composición actual con las referencias, no tu rentabilidad histórica real. Las posiciones sin enlaces compatibles quedan excluidas y se indica la cobertura parcial. La comparación histórica necesita al menos dos fechas de cierre comunes dentro del periodo elegido para todas las posiciones enlazadas compatibles, con los tipos de cambio necesarios. Si faltan esos datos, no se dibuja la línea de cartera y el Resumen explica qué hace falta. La comparación de cartera en directo mantiene la limitación a posiciones enlazadas en EUR.

### Sigue el coste invertido y el valor de mercado en el tiempo

Abre **Resumen → Mercado → Ver evolución histórica · solo inversiones**. Este gráfico independiente reconstruye las cantidades y el coste de adquisición restante que tenías **en cada fecha**, usando compras, ventas y saldos de posiciones confirmados registrados. El valor de mercado usa esas cantidades históricas y cierres diarios compatibles, con conversión histórica de moneda. Las posiciones hoy cerradas pueden contribuir mientras las tenías si conservan sus enlaces de mercado y cotizaciones.

Elige el periodo histórico para examinar datos ya cargados. Si no hay al menos dos fechas utilizables, pulsa **Cargar cierres históricos** en esta sección; es una consulta manual al proveedor. Actualizar la comparación o los cierres también pone esas cotizaciones a disposición del gráfico histórico. Las cotizaciones guardadas permanecen en este navegador al recargar, hasta las últimas 2.000 observaciones de cada serie; las instalaciones anteriores que guardaban solo un cierre necesitan primero una actualización manual.

Revisa la cobertura: se excluyen posiciones sin enlace, divisa compatible o histórico utilizable. Se omiten fechas sin un cierre necesario para una posición activa incluida; no se valoran a cero. El coste desconocido sigue siendo desconocido y los saldos confirmados pueden limitar hasta dónde se reconstruyen las posiciones. La diferencia entre líneas es el valor no realizado frente al coste restante, **no las aportaciones acumuladas ni la rentabilidad total**: no suma ganancias realizadas, dividendos ni efectivo.

Este gráfico usa la misma guía vertical y tarjeta comparativa para mostrar el coste neto restante, el valor de mercado y la diferencia estimada de la observación seleccionada. El coste conserva su línea discontinua y el relleno del valor de mercado es tenue. El coste y la diferencia desconocidos siguen como **Desconocido**, sin marcador de coste cero ni líneas que unan costes ausentes. Los controles de ratón y teclado funcionan como se explica arriba.

En **Ganancias y pérdidas por posición**, el resumen permanece visible. Despliega **Ver resultados por posición** y usa **Ordenar por** para mostrar primero el mayor resultado monetario (opción inicial), la mayor rentabilidad o las posiciones de la A a la Z. Las barras mantienen una escala monetaria común. Al ordenar por rentabilidad, los porcentajes no disponibles aparecen después de los disponibles; las posiciones sin datos suficientes siguen visibles y no cuentan como resultado cero.

### Analiza los flujos y la rentabilidad de toda la cartera

1. Abre **Resumen → Mercado → Análisis detallado → Analizar flujos y rentabilidad de toda la cartera** y elige un **Periodo cargado**. Esta vista usa los datos disponibles en el navegador; no solicita cotizaciones a un proveedor.
2. Confirma un saldo de efectivo fechado para cada cuenta y comprueba que todas las inversiones tengan cierres EUR compatibles. La cartera activa incluye una vez sus fuentes linkadas; se excluyen los activos y deudas externos del balance patrimonial.
3. Clasifica cada entrada o salida ambigua. Elige **Aportación/retirada externa** solo si el dinero entra o sale de esta cartera, **Ingreso de inversión** para intereses u otros ingresos, y **Gasto o comisión de cartera** para un gasto. Marca **Traspaso dentro de esta cartera** solo si ambas cuentas están incluidas en la cartera activa.
4. Revisa las fechas de valoración y la cobertura antes de interpretar el resultado. Si falta un saldo de efectivo, el histórico completo de precios o la clasificación de algún flujo, Brújula no muestra la rentabilidad total en vez de presentar una cifra parcial.

La estimación usa **Dietz modificado**: combina las inversiones valoradas con el efectivo conciliado y pondera las aportaciones y retiradas externas según el tiempo que permanecieron invertidas. Las compras, ventas, dividendos, ingresos registrados y comisiones forman parte de la rentabilidad de la cartera; no se consideran aportaciones externas. Una recepción gratuita de títulos requiere un cierre EUR utilizable en la fecha de la operación. Las clasificaciones son privadas para cada usuario y cartera, se conservan en Brújula y se incluyen en la exportación de clasificaciones de mercado.

Pasa el ratón por un punto del gráfico de rentabilidad o desplaza el foco del teclado hasta él para comparar los flujos externos netos y el resultado de la cartera de esa fecha en la moneda mostrada.

Es una estimación, no una rentabilidad exacta ponderada por tiempo, anualizada, un resultado fiscal ni asesoramiento. Solo cubre la cartera activa, no los activos externos ni las deudas de **Patrimonio**. El índice de referencia solo refleja precios: excluye dividendos, costes y efectivo de la cartera, así que sirve de contexto, no como comparación equivalente.

### Clasifica todas las posiciones abiertas

1. En **Resumen → Mercado**, abre **Análisis detallado → Configurar exposición por sector, región y divisa**.
2. Pulsa **Editar clasificaciones** para abrir la lista editable de todas las posiciones abiertas. En cada fila aparecen los valores guardados para este usuario y cartera; introduce o actualiza el sector, la región y la exposición a divisa que correspondan.
3. Si lo deseas, autoriza la IA en **Preferencias → Asistente** y prepara Gemini Nano. Para una sola posición, usa su acción **Sugerir con IA**; para varias, selecciona las posiciones, abre **Sugerir clasificaciones con IA** y pulsa **Sugerir con IA**. Lee el aviso de privacidad, revisa los campos y sus fuentes y pulsa **Guardar todas las clasificaciones**.

Abrir la lista no inicia consultas. Al solicitar una sugerencia se consulta Wikipedia una vez por cada posición elegida con algún campo vacío, sin otra confirmación. Wikipedia recibe el nombre de la posición y tu IP, no el ISIN, símbolo, importes ni movimientos. Gemini Nano analiza los extractos localmente junto al nombre, ISIN y símbolo vinculado. Solo se rellenan valores presentes literalmente en un extracto que también menciona el nombre completo o ISIN; esa coincidencia no prueba que el artículo corresponda al activo ni que respalde la exposición. Cada campo sugerido muestra la fuente, fecha de última edición y extracto, que se conservan con el valor guardado y su archivo de exportación. Si modificas el valor, se descarta su procedencia anterior. La búsqueda y el análisis pueden tardar varios minutos; puedes cancelarlos. Si se interrumpen, las propuestas anteriores permanecen en el formulario.

Las sugerencias pueden ser erróneas, antiguas o faltar; no se verifican de forma independiente. No se sobrescriben campos existentes ni se guarda nada automáticamente. Wikipedia puede no identificar un fondo o no aportar su exposición geográfica o a divisas real; los campos vacíos siguen siendo manuales. Ni el país del emisor ni la moneda de cotización prueban la exposición subyacente. Contrasta los datos con fuentes fiables antes de guardar.

Las versiones anteriores de Brújula pueden no leer clasificaciones guardadas con detalles de fuente. Exporta tus clasificaciones antes de cambiar de versión y utiliza la versión más reciente para restaurarlas si es necesario.

Cada gráfico asigna todo el valor de cada posición cubierta a una sola categoría por dimensión; no desglosa las participaciones de un fondo. Si los filtros o las cifras cambian tras abrir una pregunta contextual, vuelve a abrirla para usar el resumen actualizado.

## Utiliza el asistente con criterio

Las respuestas siguen el idioma seleccionado en Brújula (inglés o español), no una detección automática del idioma de la pregunta. Cambia el idioma de la aplicación para elegir el idioma de respuesta.

El asistente utiliza **solo Gemini Nano** y explica la información disponible de la cartera seleccionada. Si el navegador es compatible, abre **Preferencias → Asistente** y autoriza la IA para mostrar el chat, las preguntas contextuales y las sugerencias en formularios. El permiso describe los datos que puede usar cada función; activarlo no inicia consultas. Al revocarlo se detienen las solicitudes activas y se borra la conversación. Sin autorización el chat queda oculto, incluso para cálculos directos que no usan IA; Resumen y Movimientos siguen disponibles. Se mantienen los controles de propiedad del perfil. Si falta la Prompt API local o Nano no está disponible, las preferencias del asistente no aparecen y el resto de Brújula sigue disponible. Una vista Asistente guardada anteriormente abre las preferencias generales. Comprobar la compatibilidad no descarga ni inicia el modelo.

Sin una cuenta de Google vinculada, la autorización dura la sesión y finaliza al cambiar de cuenta o cartera, o al recargar. Para conservarla entre dispositivos, pulsa **Conectar Google**, elige tu cuenta y autoriza la IA. Repite la conexión en cada dispositivo; en instalaciones alojadas, la cuenta de Google debe coincidir con la usada para entrar en Brújula. Este vínculo es independiente de la sincronización de copias cifradas. Al cambiar de cartera se conserva el permiso de cuenta, pero se borra la conversación.

La decisión se guarda en datos privados de aplicación de Google Drive, separada de las copias, y se conserva en caché en el navegador. Brújula comprueba el estado en segundo plano cuando dispone de un token válido; no espera a Drive antes de cada consulta. Los tokens de Google caducan y reconectar puede requerir iniciar sesión. Sin conexión o sin token se usa la última decisión guardada: una revocación en otro dispositivo puede permanecer sin detectar indefinidamente hasta reconectar. Desactivar la IA surte efecto inmediato aquí; si la sincronización está pendiente, reconecta Google y revisa el estado. Si el resultado de una autorización es incierto, usa **Desactivar IA y reintentar la revocación** antes de volver a intentarlo. Desconectar este navegador no revoca el permiso remoto; desactiva primero la IA para revocarlo también en otros dispositivos. Los fallos de almacenamiento se notifican y pueden impedir que una revocación sobreviva a la recarga.

El historial del permiso no está cifrado por separado y no contiene datos de la cartera. Está limitado a 1.000 cambios; al alcanzarlos no se sincronizan más cambios y una revocación local queda pendiente.

Si Chrome indica que el modelo aún necesita descargarse, abre el chat y pulsa **Preparar modelo** antes de preguntar. Chrome solo lo inicia tras esa acción; la preparación no necesita datos de cartera. El chat muestra el progreso cuando Chrome lo facilita, seguido de una fase de preparación y un aviso de que está listo. El envío de preguntas se desactiva temporalmente durante la preparación; el resto de la aplicación sigue disponible. **Cancelar preparación** detiene la solicitud de Brújula, aunque Chrome podría continuar su propia descarga. Si falla, puedes reintentar. Chrome puede requerir una conexión sin límite de datos y espacio libre suficiente; el navegador gestiona el modelo y puede volver a descargarlo tras una actualización o limpieza.

El chat tiene un único botón **Enviar** y no necesita seleccionar un modo ni un modelo. Pregunta de forma natural: un coordinador local elige herramientas exactas de cartera, una explicación, una aclaración o una propuesta de búsqueda externa. Las consultas exactas reconocidas, como «mis posiciones», «coste invertido» y «saldo de efectivo», se ejecutan directamente con código, sin llamar ni descargar el modelo, aunque el acceso al chat sí requiere autorización. Las demás preguntas usan Gemini Nano; interpretar y explicar una pregunta puede requerir dos llamadas al modelo. El coordinador usa un contexto acotado de la conversación y un plan estructurado que Brújula valida antes de usar herramientas. No se añade otro modelo ni un servicio en la nube.

Pregunta «¿Cuál es el sector, la región y la divisa de mis posiciones?» para consultar las clasificaciones guardadas del usuario y la cartera activos, sin llamada a la IA ni búsqueda externa. Brújula marca los campos vacíos como sin clasificar y muestra hasta 20 posiciones; en **Resumen → Mercado → Análisis detallado** puedes revisarlas o completarlas todas. Las etiquetas guardadas no se verifican de forma independiente. La exposición a divisa no es necesariamente la moneda de cotización, y no se infieren componentes de fondos ni exposiciones subyacentes. Otras formulaciones, filtros o peticiones adicionales pueden requerir la coordinación normal.

En Resumen, **Preguntar sobre el resumen** y **Preguntar sobre esta actividad** abren el chat con una pregunta editable basada en las cifras visibles y las limitaciones de la sección. Brújula no genera una respuesta hasta que revises la pregunta y pulses **Enviar**. Esta ruta contextual utiliza solo el resumen visible acotado en el dispositivo, no el perfil de cartera, el historial del chat ni el contexto general de la aplicación, y no consulta fuentes externas. Sigue siendo necesario autorizar el acceso a la IA; mostrar o abrir la acción no inicia una consulta de IA.

Cuando una explicación de IA utiliza cálculos locales, las cifras aparecen por separado como **Datos de Brújula**, para distinguir registros e interpretación. La conversación muestra las fases de preparación. Las búsquedas externas se detienen siempre en una propuesta: revisa los términos, identificadores y proveedores exactos y pulsa **Confirmar conexión** antes de enviar cualquier solicitud. Los datos que falten se aclaran en el chat; el catálogo personal de fuentes sigue disponible en esas opciones. El coordinador no ejecuta operaciones ni modifica registros. Las consultas por periodo no admitidas requieren aclaración en vez de omitir el periodo silenciosamente.

El campo de escritura permanece en la parte inferior mientras se desplaza la conversación. Al cambiar de sección se conserva la posición de lectura; si estás siguiendo la última respuesta, esta permanece visible. Al enviar una pregunta se vuelve al mensaje más reciente. Por defecto, Enter introduce un salto de línea; activa **Enter envía** junto a Enviar para enviar con Enter y utilizar Mayús+Enter para un salto de línea. La elección dura hasta recargar la página. Las conexiones externas siguen requiriendo su botón de confirmación explícito. Los errores aparecen en la conversación y, si falla una pregunta, queda en el campo para corregirla o reintentarlo. Revoca el acceso en **Preferencias → Asistente**.

El identificador **Gemini Nano · local** aparece junto a **Ver perfil de la cartera**, encima de la conversación. En pantallas estrechas el enlace muestra **Perfil** para dejar más espacio al chat.

### Sigue la respuesta y consulta sus tiempos

Las explicaciones aparecen progresivamente cuando el navegador admite esta función. **Respuesta de IA · generando** identifica texto sin terminar; revisa la respuesta completada. Si falla la generación, se retira el texto incompleto y aparece un error en el chat, con tu pregunta preparada para reintentarlo.

1. Consulta la línea discreta de tiempos bajo una respuesta completada. **Sin IA** identifica un cálculo directo; las demás respuestas muestran el tiempo total de procesamiento y el número de consultas a la IA.
2. Selecciona esa línea para desplegar preparación, coordinación, generación, llegada del primer fragmento y reutilización de sesión. Vuelve a seleccionarla para plegarla; también puedes usar el teclado.

Son mediciones locales temporales, redondeadas en segundos, no telemetría de datos financieros ni una promesa de rendimiento del equipo. El primer fragmento indica cuándo empieza a llegar texto, no cuándo termina toda la respuesta. El tiempo total puede incluir otras tareas, como obtener fuentes que hayas confirmado por separado.

«¿Cuál es mi saldo de efectivo?» se calcula directamente en Brújula. Continuaciones inmediatas y claras, como «Explícame esa estimación» y «¿Y cuál es el principal límite de esa estimación?», también se resuelven directamente cuando el resultado coincide con los registros actuales y parte de un saldo inicial supuesto de cero. Brújula explica cómo se incluyen los movimientos registrados y por qué no es un saldo bancario confirmado. Estas preguntas no consultan el modelo, pero el acceso al chat requiere autorización.

Las explicaciones de otros cálculos locales necesitan una consulta autorizada al modelo cuando el resultado anterior sigue coincidiendo con los registros actuales. Si cambiaron los registros o la referencia es ambigua, se mantiene la coordinación normal. El modelo recibe los hechos verificados y el historial con la IA sin cálculos duplicados ni datos de perfil o concentración ajenos al cálculo. El análisis general de la cartera sigue recibiendo su contexto autorizado pertinente.

Cuando Chrome admite las comprobaciones necesarias, Brújula reutiliza la sesión de respuesta completada solo si todo su contexto coincide exactamente con los datos e historial actuales y cabe la siguiente pregunta. En caso contrario, entrega el contexto actual a una sesión aislada. Si el navegador indica que se desbordó el contexto, se descarta la respuesta en vez de omitir información anterior silenciosamente. Las sesiones permanecen temporalmente en memoria del navegador; revocar el acceso o reiniciar el asistente las libera sin reentrenar ni borrar el modelo descargado.

El modelo local no se entrena con tu base de datos ni recibe una copia permanente. Para cada pregunta autorizada, Brújula selecciona un resumen acotado de la cartera actual, la conversación y los resultados locales recientes y lo entrega al modelo que se ejecuta localmente. Los resultados recientes pueden haber cambiado: contrástalos con los registros actuales. La IA sigue siendo una explicación educativa que debes revisar. Los requisitos del modelo, privacidad, condiciones y límites de las fuentes están en **Preferencias → Asistente**.

En **Preferencias → Asistente → Fuentes externas**, puedes añadir hasta 12 páginas HTML públicas por HTTPS como fuentes personales. Cada una tiene un nombre y una URL exacta y se guarda en las preferencias privadas de tu cuenta; requiere confirmación propia antes de cada consulta. En la aplicación local/móvil se incluye en la copia cifrada de Google Drive; las cuentas alojadas usan registros privados de Firestore. Brújula lee un extracto acotado y lo entrega al modelo local junto al resumen autorizado de la cartera; el proveedor externo recibe solo la URL de la página y tu IP, nunca posiciones, importes o movimientos. No se admiten PDF, hosts privados, credenciales, localhost ni páginas bloqueadas por CORS.

**Gemini Nano** se ejecuta en la propia ventana del asistente mediante la Prompt API local del navegador, sin fallback de IA en la nube. Cuando Chrome lo descarga, queda en ese perfil y se reutiliza en sesiones posteriores; puede volver a descargarse si se actualiza, se borra el perfil o el navegador libera espacio. Si el modelo se puede descargar pero aún no está instalado, el asistente aparece y Chrome puede descargarlo o prepararlo en la primera consulta con IA autorizada, no al abrir Brújula. La disponibilidad depende de la compatibilidad del navegador, hardware, espacio y estado del modelo, no solo del nombre del navegador. Gemma y Qwen ya no se ofrecen: las preferencias antiguas no pueden activarlos y se conservan las demás preferencias guardadas.

La disponibilidad del modelo depende de tu instalación y dispositivo. Un modelo local puede requerir descarga y recursos del equipo. No ejecuta operaciones ni sustituye asesoramiento profesional: contrasta las cifras importantes con tus registros y sus explicaciones de cálculo.

**Relacionado:** [Finanzas personales](Finanzas-personales) · [Ayuda](Ayuda)
