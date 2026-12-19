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

Las posiciones actuales de Resumen, Cartera, Mercado y la cartera móvil usan la
fecha local del dispositivo: las compras, ventas y regularizaciones futuras no
modifican las posiciones de hoy. Los gráficos históricos usan sus propias fechas.

## Encuentra y vincula datos de mercado

1. En la aplicación de navegador/PWA, obtén una [clave personal gratuita de Alpha Vantage](https://www.alphavantage.co/support/#api-key).
2. Abre **Preferencias → Mercado**, guarda la clave y mantenla privada. Brújula la conserva solo en ese navegador; no la sincroniza con Drive.
3. En **Mercado → Gestionar activos de mercado → Buscar y añadir activos**, busca la cotización adecuada y comprueba símbolo/mercado y moneda.
4. En **Enlazar posición**, escribe el nombre o ISIN y elige una sugerencia. **Solo seguimiento** aparece siempre primero; el resto se ordena alfabéticamente e incluye posiciones históricas disponibles. Se excluyen las que ya están enlazadas. Borra el campo para usar **Solo seguimiento**. Puedes elegir con las flechas y Enter, o recuperar la selección anterior con Escape.
5. Añade los activos que quieras seguir. En **Periodo y referencias → Elegir referencias de comparación**, selecciona los que quieras comparar; la lista se ordena por nombre.

Abre **Elegir referencias de comparación** para buscar en tu lista guardada por nombre,
símbolo o mercado. Los resultados conservan el orden alfabético y se muestran en
páginas de 10, con el intervalo y la página junto a **Anterior/Siguiente**.
Buscar vuelve a la primera página; usa el botón de borrado del campo para
recuperar la lista completa.
Las selecciones siguen activas aunque una búsqueda u otra página las oculte.
Al cambiar de página se conserva la posición si todos los resultados ya están
visibles. Esta búsqueda es local y no consulta datos de mercado.

### Confirma el ISIN de una cotización guardada

Conserva una copia independiente y evita editar los mismos datos a la vez en
varios dispositivos.

1. En **Mercado → Gestionar activos de mercado → Gestionar activos guardados**, pulsa **ISIN** en la cotización guardada
   (o **ISIN · Sin determinar** cuando sea necesario comprobar si aplica).
2. Comprueba la cotización y su ISIN en un documento del emisor o fondo, o en un
   registro fiable de identificadores. Escribe
   el ISIN, confirma que lo has comprobado y guarda. Déjalo vacío para eliminarlo.
3. La cotización muestra el identificador, la fuente manual y la fecha de
   confirmación. El dígito de control valida el formato, no que corresponda a
   esa cotización; Brújula no lo obtiene ni verifica automáticamente.

La acción depende del proveedor y del tipo de instrumento guardados:

- **ISIN** sigue disponible para valores reconocidos, incluidas acciones,
  ETF y fondos. No significa que se haya encontrado su identificador.
- **ISIN · No aplica** sustituye la edición en cotizaciones reconocidas de
  pares de divisas al contado. Enfócalo o pasa el puntero para leer la explicación;
  no se excluyen derivados de divisas ni productos cotizados por su nombre.
- **ISIN · Sin determinar** mantiene la verificación manual cuando falta el
  proveedor o tipo, no se reconoce, o se trata de criptoactivos o índices.
  Que falte un ISIN no demuestra que no exista. ANNA asigna
  ISIN a criptoactivos, incluidos identificadores XT;
  no lo sustituyas por el de un ETF/ETP o fondo que siga ese activo.

Los identificadores guardados o de posiciones enlazadas siguen siendo revisables,
aunque el proveedor clasifique la cotización de otra manera. La clasificación es
local, no hace consultas adicionales de mercado ni de IA y nunca asigna ni elimina
identificadores.

El identificador pertenece a la cotización de esta cartera. No modifica
movimientos ni claves de posición. Se incluye en la base local, las copias de
Drive y las exportaciones JSON; una copia JSON que lo contenga requiere una
versión compatible. Al importar en una cartera existente no se sobrescriben
identificadores contradictorios y se informa de las importaciones incompletas.

Mientras se procesa una acción, su botón muestra un indicador discreto en lugar
del contenido, sin añadir otra columna ni desplazar los controles vecinos.
Buscar, actualizar la comparación, cargar históricos, actualizar la valoración y
Enviar en el asistente comparten este tratamiento. El control queda
temporalmente inactivo y los lectores de pantalla reciben el mensaje de
progreso. El asistente conserva la etapa de trabajo dentro de la conversación.

El icono informativo junto a **Divisa** está disponible desde que aparecen los resultados. Pasa el puntero, enfócalo o púlsalo para consultar si procede del proveedor, de una selección manual o de un valor predeterminado. Para divisas distintas de EUR/USD, al mostrar los resultados se consulta el catálogo público de Frankfurter y su intervalo general queda disponible en el tooltip; esa información no garantiza que exista un cambio EUR válido para cada fecha. Los cambios se verifican al cargar los cierres. Si el catálogo no responde, puedes seguir seleccionando y el tooltip explica la limitación. La consulta descarga el catálogo completo, sin enviar la divisa elegida, símbolos, posiciones ni importes; se guarda en caché durante 24 horas.

La clave gratuita normal permite 25 consultas al día. Brújula conserva los resultados en caché durante 24 horas. Si hay un proveedor configurado, comprueba los cierres de las posiciones abiertas enlazadas al abrir o recuperar la aplicación y periódicamente mientras está visible; consulta los activos cuya caché ha caducado o cuyos cierres faltan. No se ejecuta en segundo plano con la aplicación cerrada. Cada símbolo consultado puede consumir una petición de histórico diario; verificar divisas distintas de EUR/USD con Alpha Vantage también puede requerir una búsqueda adicional. El proveedor puede devolver resultados limitados; acota por nombre, símbolo o mercado.

El aviso junto al título de Mercado indica el proveedor configurado, la fecha del cierre más reciente entre los activos cargados y si hay un flujo en directo. Otros activos pueden tener cierres anteriores; esa fecha no garantiza que todos estén actualizados.

Si una actualización falla para parte de los activos o cambios, Brújula conserva los cierres válidos nuevos y los guardados anteriormente. Revisa sus fechas y la cobertura antes de interpretar gráficos o rentabilidades: el aviso no garantiza que los datos anteriores estén actualizados. En la tarjeta de valor de mercado, el icono junto a **Cierres pendientes** abre el detalle de los símbolos o divisas afectados. **Reintentar pendientes** solicita solo los activos o cambios pendientes; una cuota agotada puede obligar a esperar. Mientras la aplicación esté visible, Brújula también reintenta los pendientes automáticamente, con al menos seis horas entre intentos automáticos de la cartera. Las actualizaciones de la comparación y del histórico muestran sus propios avisos y reintentos.

**Actualizar cierres** en la tarjeta de valor solicita de nuevo al proveedor las posiciones abiertas enlazadas compatibles, sin usar la caché de precios del navegador. Se necesita un proxy actualizado para evitar también su propia caché; el proveedor puede limitar, retrasar o no actualizar los datos. Los cambios de divisa conservan su propia caché, salvo al reintentar cambios pendientes. Para incluir también inversiones vendidas, usa **Cargar cierres históricos** en la evolución y selecciona el periodo deseado. El proveedor puede no disponer de suficientes datos para ese periodo; revisa las fechas efectivas y los avisos de cobertura.

En la aplicación móvil y PWA, **Fuente de búsqueda** indica el proveedor configurado; después de buscar, **Fuente de resultados** identifica el proveedor que respondió, incluso si no hubo coincidencias. Si falla el proxy Yahoo y hay una clave de Alpha Vantage, se indica que Alpha Vantage se ha usado como alternativa. Los históricos pueden proceder de distintos proveedores según el activo.

Guardar una clave o dirección de proxy distinta y no vacía en **Preferencias → Mercado** también actualiza los cierres de posiciones abiertas enlazadas compatibles, respetando la misma caché y cuotas. Escribir, guardar el mismo valor o quitar un proveedor no solicita cotizaciones. Preferencias muestra la carga y los posibles errores; conserva los cierres anteriores, y guardar la configuración no garantiza que el proveedor responda ni que las cotizaciones sean más recientes.
Cada dirección de proxy tiene su propia caché de búsquedas e histórico; cambiar de dirección no reutiliza respuestas guardadas de otro proxy.
El histórico del proxy también se separa por moneda y solo se usa tras comprobarla con el proveedor. En proxys antiguos puede hacer falta una búsqueda adicional; para símbolos de una sola letra se busca por el nombre del activo y se comprueban igualmente símbolo, mercado y divisa. Esa búsqueda envía el nombre al proxy y al proveedor. Si no se puede verificar una única coincidencia, actualiza el Worker o revisa el enlace. Un Worker actualizado admite el cierre del mismo día cuando Yahoo informa de que la sesión regular de ese mercado ha terminado; no garantiza que el proveedor ya haya publicado el cierre definitivo. Sin esa comprobación se mantiene el límite conservador, por lo que un cierre reciente puede tardar en aparecer. Los proxys ya instalados no se actualizan automáticamente.

### Mostrar logotipos de activos

1. Abre **Ajustes → Mercado**.
2. Activa **Permitir solicitudes de imágenes a Logo.dev** para autorizar al navegador a solicitar esas imágenes.

La solicitud va directamente a Logo.dev y usa el ISIN de la posición enlazada, el ISIN confirmado manualmente de la cotización si la posición no tiene uno o, en ausencia de ambos, el símbolo guardado. El proveedor recibe ese identificador y la dirección IP del navegador, no tus movimientos ni importes. Los logotipos pueden aparecer en posiciones, movimientos asociados a posiciones enlazadas, resultados de búsqueda, activos de comparación, desgloses de composición y análisis por posición. La elección se guarda solo en este dispositivo; desactívala para impedir solicitudes a Logo.dev, aunque un proveedor de mercado configurado puede seguir mostrando sus propios logotipos. Si no hay una imagen disponible, Brújula mantiene el monograma. En fondos, la consulta por ISIN puede mostrar el logotipo del emisor en vez del diseño específico del fondo.

La opción solo está disponible si quien mantiene la instalación configura una clave publicable de Logo.dev. El CDN Community gratuito incluye 500.000 solicitudes de imágenes al mes; al alcanzar su límite estricto, dejan de cargarse hasta el mes siguiente, sin cambio ni cargo automático a un plan de pago. Revisa las condiciones de atribución de Logo.dev antes de un uso comercial.

Las cotizaciones pueden estar retrasadas, no disponibles o no admitidas. Brújula envía a Alpha Vantage únicamente la búsqueda o símbolo elegido y tu clave API, nunca tus movimientos. Los tipos EUR/USD vienen del BCE a través de Frankfurter, sin clave ni cuota de Alpha Vantage. Si un proveedor no responde, Brújula muestra el último histórico guardado cuando está disponible.

Las [condiciones de Yahoo](https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html) restringen la recopilación automatizada sin permiso expreso previo. El uso personal no concede ese permiso. El proxy opcional de Yahoo no es oficial; úsalo solo si dispones de la autorización adecuada. Recibe el texto buscado y los símbolos guardados, nunca movimientos ni importes. No se garantizan cobertura, disponibilidad ni condiciones futuras.

El proveedor Yahoo y la dirección del proxy se guardan en tus preferencias privadas. Las URL de fuentes del asistente también se guardan localmente, y las clasificaciones de exposición y flujos se asocian al usuario y a la cartera. Estas preferencias se incluyen en la copia cifrada de Google Drive. Las claves API no se incluyen en copias remotas. Evita incluir contraseñas o tokens de acceso en las URL.

Los cierres en otras divisas, como DKK, HKD, GBP o GBX, también pueden valorarse en EUR cuando el proveedor confirma la divisa y hay cambios históricos utilizables. GBX representa peniques: 100 GBX equivalen a 1 GBP. Actualiza los cierres después de enlazar el mercado correcto; los precios antiguos sin divisa verificada no se usan para estas nuevas conversiones. Un proxy Yahoo anterior puede necesitar una búsqueda adicional para comprobar la moneda o, si no puede hacerlo, una actualización del Worker.

Para estas divisas Brújula consulta Frankfurter: prefiere tipos del BCE y, cuando su cobertura es insuficiente, puede usar tipos combinados de otras fuentes oficiales si cubren más fechas. Si la combinación está anclada y sus proveedores figuran excluidos, puede consultar por separado una fuente oficial individual, cuya identidad se indica en la aplicación; no presenta ese tipo como una combinación. El servicio gratuito no requiere clave, no anuncia cuotas diarias o mensuales y puede limitar la frecuencia; no garantiza disponibilidad. La petición comunica los códigos de moneda y el intervalo, no símbolos, posiciones ni importes. La interfaz indica la fuente de los cambios cargados. Se usa el último cambio anterior o de la misma fecha, con una antigüedad máxima de siete días; para tipos combinados se comprueba también la fecha más antigua de las fuentes participantes. No se utilizan tipos futuros ni se inventan los ausentes.

Si solo faltan cambios para algunas fechas, se utilizan los cierres que sí tienen un cambio compatible y se advierte que el histórico es incompleto. La rentabilidad de toda la cartera permanece no disponible hasta contar con cobertura completa; revisa la fecha del último cierre valorado.

Son **estimaciones de referencia**, no necesariamente simultáneas al cierre ni iguales al cambio ejecutado por el bróker. La cobertura depende de las fechas y fuentes disponibles y no se garantizan todas las divisas. Las cotizaciones conservan su moneda de origen. El efectivo nominal se conserva por cuenta/divisa junto con la contabilidad EUR de los movimientos. La moneda de la cartera sigue siendo EUR o USD y el directo conserva su limitación a posiciones EUR. Comprueba la cobertura: las posiciones sin datos compatibles se excluyen, no se valoran a cero.

En **Resumen → Mercado**, elige **Periodo de análisis histórico** en la cabecera. Controla la evolución de las inversiones, la rentabilidad histórica detallada y las comparaciones con las mismas fechas solicitadas. Cambiarlo solo recalcula cierres cargados; no consulta proveedores. **Cargar cierres históricos** solicita expresamente ese periodo para las inversiones enlazadas, incluidas las vendidas. Los valores actuales, la composición, la distribución objetivo y los resultados de inversión registrados siguen siendo fotografías, no totales del periodo. Las fechas reales de valoración pueden ser más cortas por la cobertura; revisa las fechas y los avisos de cada sección histórica.

Mientras se recalcula el periodo histórico, las secciones afectadas muestran un aviso de actualización en lugar del resultado anterior. La fotografía actual y los controles independientes siguen disponibles. Si falla el cálculo, se recupera el periodo anterior y puedes reintentarlo. Las secciones de histórico y comparación también avisan mientras se solicitan cierres; al terminar, revisa cualquier aviso de cobertura parcial o fallo.

**En lo que va de año** (desde el 1 de enero) es la opción por defecto, salvo que se restaure una elección guardada. Puedes elegir otros periodos, incluidos 2 o 5 años. El periodo compartido del Resumen y el de la página principal Mercado cuentan los intervalos móviles desde hoy, no desde un cierre cargado antiguo. Comparten la selección, pero solo el control principal de Mercado sigue el comportamiento de consulta al proveedor. En otros contextos, **Periodo cargado** conserva su análisis independiente de datos cargados desde la última observación. No se ofrece **Todo el historial** porque el proveedor puede limitarlo. Seleccionar un periodo no garantiza que existan cotizaciones suficientes; comprueba las fechas y la cobertura mostradas. Del 1 al 15 de enero aparece un acceso opcional a los últimos 12 meses; en el Resumen solo recalcula datos cargados. Los controles históricos del Resumen se pausan durante el modo directo.

## Cuándo aparece Mercado en el Resumen

El Resumen muestra la pestaña Mercado cuando la cartera activa tiene posiciones abiertas o movimientos de mercado, como compras, ventas o recepciones gratuitas. Los dividendos por sí solos no añaden secciones de mercado. La página principal **Mercado** sigue disponible en la navegación.

Si todas las posiciones están cerradas, el Resumen conserva una vista histórica de Mercado y un acceso a Movimientos, pero oculta la composición y la rentabilidad actuales. La evolución histórica y la comparación aparecen solo si sus datos ya están cargados; el Resumen no consulta ni actualiza cotizaciones solo para completar esta vista.

Con posiciones abiertas, la pestaña presenta primero el estado, la composición y los resultados por posición. Después agrupa en **Histórico y análisis** la carga de cierres, el análisis detallado de la cartera y la comparación de mercado. Los gráficos de inversión excluyen efectivo; el análisis de rentabilidad de toda la cartera sí incluye el efectivo conciliado o calculado desde una [apertura confirmada por ti](Carteras#confirma-el-historial-desde-la-apertura). Esta declaración no es un extracto y no sustituye la cobertura de precios necesaria.

En el Resumen, **Actividad de compra** muestra los seis meses naturales hasta hoy, incluido el mes en curso y los meses sin compras. La media divide el total entre esos seis meses; las compras no son ganancias ni rentabilidad.

### Explora la composición de tu cartera

En **Resumen → Resumen**, el widget de composición **Valor de mercado** ofrece **Comparar con efectivo**. La vista predeterminada sigue mostrando solo inversiones. Con la comparación activa, abre **Configurar** para elegir la fuente en un panel dentro del widget. En su cabecera puedes consultar las opciones de privacidad o cerrar el panel; también puedes cerrarlo con Escape.

1. Elige **Efectivo actual de la cartera** para comparar las posiciones valoradas con su efectivo calculado. El icono de origen explica los saldos iniciales estimados cuando los hay.
2. Como alternativa, elige **Ahorro por etiqueta**, selecciona una etiqueta existente e introduce **Saldo inicial** y **Fecha del saldo inicial** en la moneda de la cartera. Pulsa **Comparar**. La referencia se pliega al aplicarla; despliega el encabezado para revisarla.
3. Consulta **Inversiones valoradas**, el efectivo seleccionado y **Total comparado**. El efectivo tiene su propio sector neutro y fila; cada porcentaje usa las inversiones valoradas más ese efectivo. **Solo inversiones** recupera la vista inicial.

El ahorro por etiqueta suma el saldo inicial y las entradas de efectivo etiquetadas, y resta sus salidas **posteriores** a la fecha inicial hasta hoy; no incluye movimientos de la fecha inicial. Cada movimiento conserva la convención bruta o neta de su cuenta y se convierte en su fecha cuando difieren las monedas. Introduce cero solo si el historial etiquetado está completo desde esa fecha. Una etiqueta no acredita dinero disponible en el banco. El tooltip explica la referencia y los movimientos. El saldo inicial mantiene su moneda registrada y se valora en la fecha de comparación; las inversiones mantienen sus fechas de valoración.

Las dos fuentes son alternativas: nunca se suman. Las posiciones sin valoración siguen excluidas y las fechas de cierre pueden diferir; el icono de cálculo explica el denominador de los porcentajes. Si faltan efectivo, etiquetas, cambios necesarios o hay movimientos ambiguos, la comparación no está disponible, en lugar de mostrar cero. Los saldos negativos se indican pero no se representan como efectivo invertible; un saldo cero no ocupa un sector. Sin valoraciones de mercado compatibles, no se mezcla el coste con efectivo. No se compran inversiones ni se modifican registros, efectivo o rentabilidades.

La vista, fuente y etiqueta seleccionada se guardan de forma privada por cartera. El saldo inicial, su moneda y fecha se guardan al pulsar **Comparar**, no mientras editas un borrador. Al recargar o volver a la cartera se recupera la elección y se recalculan los importes con los registros y precios actuales; no se guardan el efectivo calculado ni los totales. Si falta un cambio necesario o se ha eliminado la etiqueta, se explica sin sustituir el dato.

La leyenda muestra el nombre, símbolo, fecha de cierre, porcentaje e importe de cada posición. El icono de información permite consultar su ISIN y mercado; cuando el ISIN se confirmó manualmente o falta, se indica junto a la posición.

Estas preferencias se incluyen en la **copia cifrada opcional de Google Drive**. Al restaurarla en otro dispositivo se recupera la elección junto con la cartera. No se activa Drive, no se crea una cuenta alojada ni se añade colaboración en tiempo real: se respetan la configuración de copia/sincronización y sus protecciones frente a conflictos. Sin Drive, la elección permanece en este navegador/dispositivo. Si falla el guardado, el widget lo indica y conserva la selección en la sesión para poder reintentar.

Pasa el ratón por una posición de la lista de composición para destacar su sector del anillo: el sector aumenta suavemente de grosor, los demás se atenúan y la fila correspondiente muestra un acento de color. Al recorrer un sector del anillo se destaca su posición y la lista se desplaza suavemente para mostrarla, sin mover la página.

El centro muestra temporalmente el porcentaje y el importe de esa posición. Cuando tanto el ratón como el foco del teclado salen del gráfico, vuelve el total. Usa **Tab** para recorrer sectores y posiciones sin ratón; el desplazamiento bajo un puntero inmóvil no sustituye la selección del teclado.

Este resaltado no modifica posiciones ni valoraciones. Si tu dispositivo solicita reducir el movimiento, el énfasis y el desplazamiento de la lista se aplican sin animación.

### Compara tu cartera con el mercado

1. En **Mercado → Gestionar activos de mercado**, busca y enlaza las cotizaciones de tus posiciones. En los controles compartidos, elige hasta ocho referencias, selecciona el periodo y actualiza las comparaciones.
2. Para la **rentabilidad histórica estimada**, abre **Resumen → Mercado → Ver rentabilidad histórica de la cartera** o consulta la sección equivalente de Mercado. Para comparar la composición actual como una cesta fija, abre **Ver comparación de mercado cargada · composición actual**.
3. Revisa el recuento de posiciones incluidas, el intervalo común y las variaciones porcentuales. El Resumen usa el mismo periodo, moneda mostrada y cálculo de comparación que Mercado, sin solicitar más datos.

En Mercado, **Periodo y referencias** aparece antes de las gráficas y controla por defecto las gráficas históricas de la página. La historia inversora lo sigue con **Seguir periodo de Mercado**; **Mi historia** permite elegir un intervalo según tus operaciones solo para esa tarjeta. Las referencias solo afectan a las comparaciones. Despliega **Elegir referencias de comparación** para marcarlas o desmarcarlas; esto no modifica las inversiones de tu cartera, aunque las fechas comunes pueden cambiar. En directo se oculta la rentabilidad histórica hasta detenerlo; la historia inversora sigue disponible con los cierres históricos cargados.

Las gráficas comparativas muestran un tooltip compacto junto al punto más cercano, con su fecha, serie, valor y contexto disponible. Haz clic o toca la gráfica para mantener el detalle abierto; selecciona **Comparar** para consultar todos los valores de esa fecha. Haz clic fuera o pulsa **Escape** para cerrarlo. Con el foco en la gráfica, usa **Izquierda/Derecha** para cambiar de fecha, **Arriba/Abajo** para cambiar de serie e **Intro** para alternar la comparación completa. Los tooltips de las gráficas usan un fondo opaco para que las etiquetas superpuestas no dificulten la lectura.

Si un detalle supera el espacio disponible, desplázate dentro de él. Con el teclado puedes enfocar el detalle desplazable y utilizar las teclas habituales de desplazamiento.

Al recorrer fechas o cambiar entre curvas con el ratón, la tarjeta se desplaza suavemente hasta su posición habitual; el punto consultado y los valores se actualizan al instante. El seguimiento continúa durante el recorrido y no se reinicia al permanecer sobre el mismo punto. Si la tarjeta necesita cambiar de lado, se coloca de inmediato en lugar de cruzar el punto consultado. Al pulsar o enfocar sus controles se detiene el movimiento. Al fijar con un clic, consultar mediante tacto o teclado, desplazar la página o cambiar su tamaño, el detalle se coloca de inmediato. La preferencia de movimiento reducido desactiva el efecto. Las curvas y los valores registrados no se animan ni se interpolan.

Cuando las curvas están visualmente próximas en la fecha consultada, el tooltip muestra automáticamente solo esas series en filas compactas, con sus nombres, colores, valores y contexto disponible. El selector indica cuántas series próximas se incluyen. La cercanía se mide en pantalla y se adapta al tamaño de la gráfica; los valores sin punto representado no se agrupan. Para deshacer un grupo se exige una separación mayor que para formarlo, evitando parpadeos cerca del límite. No se modifica ningún cálculo financiero.

Elige una serie directamente en el selector para consultarla sola, sin tener que acertar sobre una línea fina. Tu elección tiene prioridad al recorrer fechas con el puntero, pulsar otra fecha o usar las flechas de la gráfica. Elegir una serie no fija la fecha: solo lo hace un clic o toque en la gráfica. Si el punto ya estaba fijado, se conserva. Elige **Selección automática** o cierra el detalle para recuperar la selección automática. **Comparar** siempre muestra todas las series; **Volver** recupera el detalle individual o de series próximas. La acción de texto discreta, el selector sin recuadro y los importes alineados dan más protagonismo a los datos. El tooltip tiene en cuenta las curvas cercanas y el espacio disponible para elegir lado y alineación horizontal. Prioriza la estabilidad frente a pequeños cambios de posición, pero puede moverse cuando hace falta para mantener la lectura. El acento de color y el punto destacado identifican la serie seleccionada. En gráficas densas puede seguir siendo necesario tapar una parte.

### Descubre tu historia inversora

En **Mercado → Cada compra cuenta una historia**, usa el único campo **Inversión** para buscar por nombre, símbolo, mercado o ISIN y elige una sugerencia. El autocompletado funciona como el de etiquetas: combina palabras en cualquier orden, con o sin tildes; usa las flechas e **Intro** para elegir o **Escape** para cerrar las sugerencias. Estas incluyen los identificadores disponibles para distinguir nombres iguales. Escribir no cambia la gráfica; una búsqueda sin coincidencias conserva la inversión actual y lo indica.

Filtra por posiciones abiertas o **Sin posición abierta**, o usa los botones anterior y siguiente para explorar una historia cada vez, también de inversiones que ya has vendido. Desde una posición abierta en **Cartera**, selecciona **Historia inversora** para abrir directamente esa inversión en Mercado.

En **Periodo del gráfico**, elige:

- **Seguir periodo de Mercado** (por defecto): usa el periodo actual de **Periodo y referencias**. Al cambiar el periodo compartido, esta gráfica también se actualiza.
- **Mi historia**: usa un intervalo propio desde tu primera compra o venta registrada, con un pequeño margen de contexto. Las posiciones abiertas llegan hasta hoy; las demás terminan tras la última operación más el contexto, nunca en el futuro. La tarjeta muestra claramente sus límites propios; cambiar el periodo compartido no altera ese intervalo ni la configuración de las demás gráficas. Vuelve a **Seguir periodo de Mercado** para usar la selección compartida más reciente.

El periodo del gráfico filtra los cierres y marcadores visibles, no el historial completo ni el resultado realizado de todas las ventas registradas.
La tarjeta distingue las operaciones fuera del periodo elegido de la falta de cierres históricos compatibles; una inversión cerrada puede seguir mostrando cotizaciones posteriores sin marcadores de operaciones.

El margen de contexto es el 5 % del tiempo entre la primera y la última operación registrada, redondeado a días completos, con un mínimo de 7 y un máximo de 30 días. El botón de información junto al intervalo explica esta regla. Los ejes muestran el primer y el último cierre compatible realmente disponible dentro de ese intervalo, no necesariamente todos sus límites solicitados.

La línea representa cierres diarios; los círculos con un signo más indican compras y los que tienen un signo menos, ventas. Son precios de ejecución registrados, que pueden ser distintos del cierre. Sitúa el puntero o el foco sobre un marcador para ver sus detalles y, en una venta, el resultado realizado estimado si está disponible. Despliega **Historial de operaciones** para consultar fecha, unidades, precio por unidad, comisión registrada y resultado realizado de cada venta, incluso fuera del intervalo del gráfico. El historial muestra diez operaciones por página e indica la página y el tramo visible; cambiar de página no modifica la gráfica ni retira sus marcadores.

Selecciona un marcador con ratón, pantalla táctil o teclado para abrir su página del historial y destacar y enfocar el movimiento. Si varios marcadores coinciden, puedes consultar cada operación directamente en esa lista.

Recorre la gráfica para consultar el **cierre histórico de mercado** de la observación cargada más cercana. Una guía vertical tenue y un punto indican la fecha consultada; el tooltip no es una cotización en directo ni tu precio de ejecución. No se interpolan precios entre observaciones. Pulsa la gráfica para fijar el detalle, pulsa fuera o usa **Escape** para cerrarlo, o enfoca la gráfica y usa **Izquierda/Derecha** para consultar sus cierres.

Detente sobre operaciones solapadas para abrir un pequeño **abanico** hacia el espacio disponible. Las cadenas de marcadores solapados forman un mismo grupo estable, también al mover el puntero entre ellos. Sus botones vectoriales de compra/venta se conectan mediante flechas finas con sus posiciones originales; no se mueve la curva ni se cambian las coordenadas registradas. El abanico permanece abierto al recorrer sus botones y se contrae al salir. Pulsar su zona de conexión lo fija; usa su botón de cierre o **Escape** para cerrarlo. Elige un botón separado para abrir la operación en el historial. Con el foco en un marcador solapado, pulsa **Intro** o **Espacio** para abrir el grupo y enfocar su primer botón.

En gráficas estrechas, junto a bordes sin espacio o con más de siete operaciones próximas, una **lista compacta** desplazable sustituye al abanico. En pantalla táctil, toca un marcador solapado para abrir el grupo y elige una operación. Al abrirlo con teclado o tacto, los botones se colocan de inmediato; la preferencia de movimiento reducido también desactiva el desplazamiento del abanico. Los tooltips priorizan el espacio libre alrededor de los puntos originales, los botones separados y la cabecera del grupo, y pueden salir del área de la curva; en diseños muy estrechos puede seguir siendo necesario tapar alguna parte. En pantallas de poca altura el detalle del cierre puede desplazarse; en ese caso se puede enfocar y recorrer su contenido con el teclado.

El gráfico usa los cierres ya cargados y la moneda de la cartera. Abrir la tarjeta o elegir una historia no solicita datos. Si el intervalo disponible no cubre todas las operaciones, el aviso explica la limitación y **Ver todas las operaciones** abre el historial completo paginado. Mientras sigues el periodo de Mercado, **Ver mi historia** cambia al intervalo propio; no puede recuperar precios que no se hayan cargado. La falta de precios de ejecución o cambios compatibles se explica por separado.

En pantallas estrechas puedes desplazar horizontalmente la gráfica. Si falta un enlace, configúralo en **Gestionar activos de mercado**; para inversiones vendidas puedes usar **Cargar cierres históricos** en la evolución. Se necesitan al menos dos cierres compatibles y el proveedor puede limitar el intervalo. Las operaciones sin precio o cambio compatible no se dibujan; un guion indica el dato no disponible.

En posiciones cerradas, **Mi historia** termina poco después de la última operación registrada. Los cierres recientes pueden quedar fuera de ese intervalo antiguo. En la evolución histórica, elige un periodo que incluya esas operaciones y usa **Cargar cierres históricos**; cambiar el selector de historia no descarga precios. **Todas** en el filtro de posición incluye inversiones abiertas y cerradas, no todas las cotizaciones históricas del mercado.

Las líneas unen observaciones sin completar cierres ausentes. Los precios de ejecución excluyen comisiones y no se ajustan por operaciones corporativas; los cierres del proveedor pueden estar ajustados, por lo que la comparación tiene esa limitación. Las conversiones usan cambios históricos disponibles. El gráfico ofrece contexto, no mide rentabilidad ni recomienda operaciones.

El **resultado realizado** suma todas las ventas registradas de esa inversión, no solo las del intervalo gráfico. Se estima con coste medio por cuenta e importe neto de venta, aplicando los cargos registrados según la convención bruta o neta de la cuenta; si no está confirmada, se asume bruto. Puede incluir efecto divisa y excluye dividendos y resultados pendientes. No es un cálculo fiscal. Si alguna venta carece de coste, unidades o cambio compatibles, o no se carga la configuración de efectivo, el total no está disponible; revisa el resultado individual en el historial.

Al final, despliega **Gestionar activos de mercado** para buscar y añadir activos o administrar los guardados y sus identificadores. El buscador se abre automáticamente si la lista está vacía o hay una búsqueda en curso. Quitar un activo enlazado también desvincula su posición, previa confirmación, pero no borra movimientos. Despliega **Cómo se estima la rentabilidad histórica** o **Cómo interpretar la comparación** para leer el método junto a su gráfica y avisos.

La curva de rentabilidad histórica reconstruye las posiciones mantenidas en cada fecha, incluidas las ya vendidas, y añade el efectivo conciliado. Ajusta las aportaciones y retiradas externas clasificadas y encadena estimaciones de **Dietz modificado** entre valoraciones disponibles. Supone las aportaciones al inicio del día y las retiradas al final; entre valoraciones pondera los flujos por el tiempo transcurrido. Es una aproximación, no una rentabilidad ponderada por tiempo exacta ni anualizada. Los índices muestran variaciones de precios y pueden excluir dividendos, costes y efectivo, por lo que sirven como contexto y no son equivalentes a una rentabilidad total.

Confirma saldos de efectivo fechados y clasifica los movimientos ambiguos en **Movimientos → Organiza tus clasificaciones → Revisar entradas y salidas de efectivo**. Carga también los cierres de las posiciones vendidas desde **Ver evolución histórica · solo inversiones**. Si faltan cotizaciones, se muestra la cobertura parcial y se excluyen las operaciones asociadas también del efectivo; si faltan saldos, clasificaciones, divisas o fechas compatibles, la curva indica el problema en lugar de inventar resultados. La curva usa Dietz encadenado en la moneda mostrada; la cifra del análisis detallado usa una estimación para todo su periodo en EUR. También pueden diferir sus fechas, por lo que los resultados no tienen por qué coincidir. El índice de la cartera no es un importe monetario.

Si un cierre de efectivo no coincide con los movimientos registrados, la gráfica puede mostrar un **periodo parcial** a partir de la primera valoración disponible desde el último cierre con una diferencia inexplicada. El aviso y el intervalo indican que no representa todo el periodo seleccionado; la diferencia no se trata como ganancia ni como aportación. Se siguen necesitando al menos dos valoraciones fiables y los demás datos requeridos. El análisis detallado mantiene su comprobación para el periodo completo.

Si la gráfica pide clasificaciones, pulsa **Revisar pendientes de esta gráfica** para abrir ese grupo en Movimientos. La revisión sigue disponible aunque el análisis detallado esté bloqueado por una diferencia de efectivo en su propio periodo. Clasificar los movimientos correspondientes puede desbloquear el intervalo fiable de la gráfica sin dar por válido todo el periodo. Corregir el saldo actual no explica por sí solo las diferencias de efectivo anteriores: usa **Revisar salud de la cartera** para revisar cierres fechados y regularizaciones de posiciones.

Cuando se comparan varias series históricas, el intervalo empieza y termina en la primera y la última fecha de cierre compartidas por todas ellas dentro del periodo elegido. Cada porcentaje se calcula desde el cierre de esa misma fecha inicial hasta el cierre observado: `(cierre / cierre inicial − 1) × 100`, después de convertir a la moneda mostrada. El intervalo puede ser más corto que el elegido; no se rellenan los cierres intermedios que faltan. Si no existen al menos dos fechas comunes, la comparación no se muestra: actualiza los datos o cambia la selección o el periodo. Una sola serie conserva su propio intervalo disponible. El directo sigue usando los ticks recibidos, sin aplicar este recorte histórico.

La comparación usa líneas finas continuas, una referencia de cero destacada y una leyenda con el color y el último porcentaje de cada serie dentro del intervalo mostrado. Solo queda marcado el último dato para que los históricos densos se lean con claridad; se conservan las observaciones intermedias disponibles.

Mueve el ratón por el área del gráfico para comparar una fecha: una guía vertical se ajusta a la fecha observada más cercana y una tarjeta conjunta muestra el color, nombre, cierre en la moneda mostrada y variación porcentual normalizada de cada serie. Un cierre ausente aparece como **Sin observación**; no se interpola ni se sustituye por el de otra fecha. Enfoca el gráfico o un punto y usa **Izquierda/Derecha** para recorrer las observaciones, **Inicio/Fin** para ir a la primera/última y **Escape** para ocultar los detalles. En pantallas estrechas, el gráfico se desplaza horizontalmente para mantener legibles los ejes; la navegación con teclado también lleva la fecha seleccionada a la vista.

La tarjeta se desliza suavemente al lado opuesto para dejar libre la fecha seleccionada, sin oscilar cerca del centro. Los valores se actualizan de inmediato; si tu dispositivo solicita reducir el movimiento, la tarjeta cambia de lado sin animación.

La línea de cartera aplica **las cantidades actuales a los cierres históricos**. Excluye efectivo y no reconstruye operaciones, ingresos ni retiradas del pasado: compara la composición actual con las referencias, no tu rentabilidad histórica real. Las posiciones excluidas por tu selección histórica o sin enlaces compatibles quedan fuera y se indica la cobertura parcial. La comparación histórica necesita al menos dos fechas de cierre comunes dentro del periodo elegido para todas las posiciones enlazadas compatibles, con los tipos de cambio necesarios. Si faltan esos datos, no se dibuja la línea de cartera y el Resumen explica qué hace falta. La comparación de cartera en directo no aplica la selección histórica y mantiene la limitación a posiciones enlazadas en EUR.

### Sigue el coste invertido y el valor de mercado en el tiempo

Abre **Resumen → Mercado → Ver evolución histórica · solo inversiones**. Este gráfico independiente reconstruye las cantidades y el coste de adquisición restante que tenías **en cada fecha**, usando compras, ventas y saldos de posiciones confirmados registrados. El valor de mercado usa esas cantidades históricas y cierres diarios compatibles, con conversión histórica de moneda. Las posiciones hoy cerradas pueden contribuir mientras las tenías si conservan sus enlaces de mercado y cotizaciones.

El resumen del gráfico identifica su última fecha de valoración. Puede diferir de la tarjeta de valor actual: el gráfico usa las posiciones mantenidas en esa fecha histórica y exige cierres compatibles para las posiciones activas incluidas en ella; la tarjeta usa las posiciones actuales y el último cierre disponible de cada una. La tarjeta indica si mezcla fechas, y las exclusiones históricas pueden cambiar la cobertura incluso cuando coinciden las fechas. El coste de adquisición se reconstruye en la moneda de la cartera con los cambios de las operaciones, en lugar de revalorizar costes antiguos al cambio de cada punto. Si falta un cambio de adquisición, el coste queda no disponible.

Elige el periodo histórico para examinar datos ya cargados. Si no hay al menos dos fechas utilizables, pulsa **Cargar cierres históricos** en esta sección; es una consulta manual al proveedor. Actualizar la comparación o los cierres también pone esas cotizaciones a disposición del gráfico histórico. Las cotizaciones guardadas permanecen en este navegador al recargar, hasta las últimas 2.000 observaciones de cada serie; las instalaciones anteriores que guardaban solo un cierre necesitan primero una actualización manual.

Revisa la cobertura: se excluyen posiciones por tu selección o sin enlace, divisa compatible o histórico utilizable. Se omiten fechas sin un cierre necesario para una posición activa incluida; no se valoran a cero. El coste desconocido sigue siendo desconocido y los saldos confirmados pueden limitar hasta dónde se reconstruyen las posiciones. La diferencia entre líneas es el valor no realizado frente al coste restante, **no las aportaciones acumuladas ni la rentabilidad total**: no suma ganancias realizadas, dividendos ni efectivo.

Este gráfico usa la misma guía vertical y tarjeta comparativa para mostrar el coste neto restante, el valor de mercado y la diferencia estimada de la observación seleccionada. El coste conserva su línea discontinua y el relleno del valor de mercado es tenue. El coste y la diferencia desconocidos siguen como **Desconocido**, sin marcador de coste cero ni líneas que unan costes ausentes. Los controles de ratón y teclado funcionan como se explica arriba.

En **Ganancias y pérdidas por posición**, despliega **Ver resultados por posición** y usa **Ordenar por** para mostrar primero el mayor resultado monetario (opción inicial), la mayor rentabilidad o las posiciones de la A a la Z. El desglose permanece junto al resumen y las notas de cobertura. Las barras mantienen una escala común. Valor y coste se calculan en la moneda de la cartera antes de obtener P&L y porcentaje: cotizaciones en sus cierres y costes en las fechas de adquisición. Puede incluir efectos de divisa; no es rentabilidad histórica ajustada por flujos. Los porcentajes no disponibles se ordenan después de los disponibles; las posiciones sin datos suficientes siguen visibles y no cuentan como resultado cero.

### Analiza los flujos y la rentabilidad de toda la cartera

1. Abre **Resumen → Mercado → Análisis detallado → Analizar flujos y rentabilidad de toda la cartera** y elige un **Periodo cargado**. Esta vista usa los datos disponibles en el navegador; no solicita cotizaciones a un proveedor.
2. Confirma un saldo de efectivo fechado para cada cuenta y comprueba que todas las inversiones tengan cierres EUR compatibles. La cartera activa incluye una vez sus fuentes linkadas; se excluyen los activos y deudas externos del balance patrimonial.
3. Usa **Revisar clasificaciones en Movimientos** para abrir el único espacio de revisión. Elige **Aportación/retirada externa** solo si el dinero entra o sale de esta cartera activa, **Ingreso de inversión** para intereses o rendimientos similares, y **Gasto o comisión de cartera** para costes que reducen su resultado. Marca **Traspaso dentro de esta cartera** solo si ambas cuentas y ambos lados del traspaso están incluidos aquí. Una nómina no es un ingreso de inversión; un gasto personal que sale de una cartera solo de inversión es una retirada, no una comisión de inversión.
4. Revisa las fechas de valoración y la cobertura antes de interpretar el resultado. Si falta un saldo de efectivo o una clasificación de flujo, Brújula sigue bloqueando la rentabilidad de toda la cartera. Si falta histórico, pero los datos restantes permiten calcular, muestra un resultado parcial señalado y explica qué inversiones quedan fuera. Se avisa si la última valoración es antigua; la antigüedad natural no tiene en cuenta festivos bursátiles.

La tarjeta de cobertura histórica muestra cuántas inversiones se incluyen y si realmente hay un resultado disponible. Las inversiones sin histórico compatible se omiten junto con sus compras, ventas, dividendos y recepciones gratuitas; nunca se valoran como cero ni se sustituye su precio. En el resultado parcial de cartera, los saldos de efectivo confirmados se ajustan para revertir esas operaciones aunque se hayan registrado después: la cifra no es la rentabilidad de la cartera completa.

#### Revisa muchos movimientos de efectivo con agilidad

La revisión de efectivo es independiente del periodo de las gráficas y funciona sin histórico de mercado ni efectivo conciliado, aunque hay que resolver los importes no disponibles antes de guardar su tratamiento. Una clasificación guardada sirve para todos los periodos de la cartera activa. Las etiquetas y el tratamiento financiero son distintos: tener una etiqueta no significa que el movimiento esté preparado para calcular rentabilidad.

> **Próxima versión:** gestiona la revisión en **Movimientos → Organiza tus clasificaciones**; Mercado enlaza a este espacio en lugar de mostrar otro editor. Puedes preparar en un paso las propuestas coincidentes con los filtros actuales, incluidas todas las páginas. Un contador indica cuántas propuestas se han preparado; durante la comprobación y el guardado se muestra la fase actual, sin inventar porcentajes. No se sustituyen tratamientos guardados ni borradores; aún debes revisar y confirmar el guardado.

> **Próxima versión:** cuando hay contexto suficiente, el tratamiento se marca como **Sugerido**. Si eliges otro, la fila explica el contexto disponible y la confirmación final cuenta estas elecciones, incluidos borradores ocultos. Las demás opciones compatibles siguen disponibles. Al elegir un traspaso interno, comprueba también ambas cuentas y los dos lados del movimiento.

**Desde la gráfica:** **Revisar pendientes de esta gráfica (n)** abre solo los movimientos que bloquean ese cálculo, incluidas todas las páginas afectadas. El grupo usa el tramo real con valoraciones utilizables, que puede ser más corto que el periodo elegido. Se fija al abrir el enlace: vuelve a pulsarlo si cambias el periodo o los datos históricos. Un aviso visible diferencia el grupo de los pendientes de todo el historial. **Ver todo el historial** elimina el grupo y muestra todos los movimientos; **Ver todos los pendientes** lo elimina y muestra solo los pendientes. Abrir el enlace de la gráfica o cualquiera de estas dos acciones limpia la selección y los filtros anteriores, pero conserva todos los borradores.

1. Filtra por descripción o fecha, **Cuenta**, **Etiqueta**, **Dirección** y **Mostrar**. Empieza por **Pendientes**; usa **Guardados** para corregir decisiones anteriores o **Cambios sin guardar** para revisar el borrador.
2. Selecciona filas o pulsa **Seleccionar todas las coincidencias**. Incluye todas las páginas coincidentes del grupo actual, no solo las 25 filas visibles. La selección y las ediciones se conservan con los filtros ordinarios, al cambiar de página o volver a renderizar el panel en la misma sesión abierta; no son copias guardadas y no sobreviven a una recarga de la aplicación.

   **Próxima corrección:** **Anterior** y **Siguiente** siguen la navegación de las demás listas paginadas: el foco pasa a los nuevos resultados y, si no caben completos en la vista, sus primeras filas aparecen bajo la cabecera. Los resultados ya completamente visibles no se desplazan.

3. Elige un tratamiento masivo compatible y pulsa **Preparar seleccionados**, o edita filas individuales. Una selección mixta de entradas y salidas no puede convertirse entera en ingresos de inversión o gastos de cartera. Limpia la selección antes de preparar otro grupo.
4. Elige **Con propuestas** para aprovechar las clases económicas ya asignadas en **Preferencias → Etiquetas**, las excepciones de Finanzas personales y los ejemplos guardados coherentes. Cada fila explica su clase, la excepción si existe y el origen de la propuesta. Selecciona las filas y pulsa **Usar propuestas en pendientes seleccionados**. Las propuestas no sustituyen tratamientos guardados ni preparados manualmente. No se adivina nada por el nombre de la etiqueta, no se usa IA y no se envían datos fuera del dispositivo para generar propuestas.
5. Pulsa **Revisar y guardar clasificaciones**. Una única confirmación resume todos los cambios del borrador, incluidas las páginas ocultas. Solo se modifican preferencias privadas de rentabilidad, no etiquetas, movimientos, saldos ni carteras fuente. Se conservan las protecciones existentes de copias privadas y conflictos.
6. Usa **Ver todos los pendientes** para quitar filtros y continuar. Para deshacer un tratamiento guardado, búscalo en **Guardados**, elige **Pendiente de revisión** (o **Volver a pendiente de revisión** en bloque) y guarda. La rentabilidad puede volver a bloquearse hasta que lo clasifiques.

#### Cómo se conectan las clasificaciones

El tipo de movimiento determina la entrada o salida. Las clases de etiquetas describen la finalidad económica en tus carteras; las excepciones de Finanzas personales prevalecen, incluidas las heredadas de las fuentes en carteras vinculadas. El tratamiento de rentabilidad sigue siendo una decisión explícita para esta cartera activa, no una nueva clase de la etiqueta.

| Finalidad económica | Propuesta para revisar |
| --- | --- |
| Ingreso o consumo personal | Aportación externa en entradas; retirada externa en salidas. Incluye devoluciones e ingresos devueltos, no comisiones de inversión. |
| Renta de inversión | Ingreso de inversión en entradas. Las salidas requieren contexto. |
| Inversión o transferencia propia | No se convierte solo por la clase: comprueba los límites de la cartera. Una transferencia propia puede ser externa en una cartera fuente e interna en una vinculada solo si incluye ambas cuentas y ambos lados. |

Los ejemplos guardados coherentes ayudan en casos contextuales solo si coinciden libro, proveedor, cuenta de origen, dirección, conjunto completo de etiquetas y clase/dirección de excepción, si existe. En carteras vinculadas también debe conocerse y coincidir la cartera fuente; las referencias ambiguas no generan propuestas basadas en ejemplos. Un conflicto de etiquetas no resuelto, ejemplos contradictorios, discrepancias con la finalidad económica o una excepción de dirección contraria detienen la propuesta, no la revisión manual. **Requieren contexto** reúne estas filas, también decisiones guardadas que difieren de su clasificación económica actual. Una excepción de Finanzas personales puede resolver un conflicto de etiquetas; las excepciones explícitamente sin clasificar no generan propuestas.

> **Próxima versión:** cuando los ejemplos guardados discrepan, abre **Ver motivo** para consultar los tratamientos y el número de movimientos guardados con cada uno. **Ver movimientos** permite revisar los ejemplos del tratamiento elegido; **Volver al movimiento** recupera los filtros, la página, la selección y los borradores anteriores. Los recuentos no incluyen borradores y las diferencias no implican necesariamente errores.

Cambiar clases o excepciones nunca reescribe tratamientos de rentabilidad, etiquetas ni movimientos. Si faltan clases o excepciones privadas necesarias, las propuestas se pausan con una explicación. La barra de progreso cuenta clasificaciones guardadas, no la integridad del histórico financiero. Las diferencias reales de efectivo y las demás comprobaciones siguen vigentes. Al guardar se releen las clases y se comprueba el contexto disponible del movimiento, las excepciones y el tratamiento guardado; si cambió, se rechaza el borrador obsoleto. Si falla el guardado, el borrador se conserva para reintentar; descarta los cambios obsoletos para recargar los datos actuales antes de revisar de nuevo. Consulta [Etiquetas](Etiquetas) y [Finanzas personales](Finanzas-personales).

Despliega **Revisar inversiones sin histórico utilizable** o **Revisar inversiones omitidas** para identificar cada inversión afectada y distinguir una exclusión voluntaria de un problema de enlace, divisa, fechas incompatibles o cierre ausente en una recepción gratuita. Tener un ISIN o una cotización enlazada identifica la posición, pero no descarga por sí solo sus cierres: la cartera y el proveedor deben tener un histórico cargado. La cobertura incluye posiciones vendidas antes del periodo. Si no hay dos valoraciones comunes, Brújula usa como referencia una serie con al menos dos cierres, priorizando la más reciente y después la que tenga más observaciones; este subconjunto determinista no tiene por qué ser el mayor posible. En **Mercado**, comprueba cotización, mercado y divisa; después abre **Resumen → Mercado → Ver evolución histórica · solo inversiones** y pulsa **Cargar cierres históricos** para solicitar también el histórico de posiciones vendidas. El proveedor puede no ofrecer la cotización, los cambios o el histórico necesarios.

#### Excluye temporalmente una inversión del histórico

Si no encuentras un histórico fiable, primero revisa el enlace y los cierres. En la aplicación local o móvil puedes después:

1. Abrir **Cartera → Detalle de la cartera → Salud de la cartera → Revisar selección histórica**, o **Resumen → Mercado → Análisis detallado → Analizar flujos y rentabilidad de toda la cartera → Gestionar exclusiones históricas**.
2. Marcar las inversiones que no deseas incluir y pulsar **Guardar selección histórica**. Aparecen también inversiones vendidas; una misma inversión se excluye en todas las cuentas de la cartera activa. Una cartera vinculada guarda su propia selección sin modificar sus fuentes.
3. Para reincorporarlas, desmárcalas y vuelve a guardar. Si siguen sin histórico compatible, pueden continuar excluidas automáticamente: revisa la explicación de cobertura.

La selección afecta a la rentabilidad histórica, la evolución de coste y valor de inversión y la comparación histórica de composición actual. El resultado es **parcial**: se omiten las operaciones de esas inversiones y se ajusta el efectivo histórico, pero no se borran registros ni cambian posiciones, patrimonio, valoración actual o comparación en directo. Faltas de efectivo, flujos sin clasificar, cambios o valoraciones insuficientes pueden seguir impidiendo el cálculo.

La preferencia es privada por usuario y cartera. Se incluye en la copia cifrada de Drive y en la exportación de clasificaciones de mercado; utiliza versiones actualizadas de Brújula en todos tus dispositivos y cierra las pestañas antiguas antes de guardar o sincronizar. Los archivos de clasificaciones nuevos necesitan una versión compatible.

Si faltan saldos de efectivo confirmados, puede aparecer por separado una estimación de **Solo inversiones cubiertas**, sin efectivo, intereses y comisiones de efectivo ni flujos de toda la cartera. Las compras y recepciones gratuitas valoradas son entradas de inversión; las ventas y dividendos son salidas. Si no hay una convención de efectivo confirmada, asume importes brutos en las operaciones. **No es la rentabilidad de toda la cartera**. Si falla la carga del efectivo, la estimación no se muestra porque tampoco puede verificarse la convención de comisiones. Confirma saldos fechados que permitan al menos dos valoraciones; después también puede ser necesario clasificar movimientos.

La estimación de cartera usa **Dietz modificado**: combina las inversiones cubiertas y el efectivo conciliado, y pondera las aportaciones y retiradas externas según el tiempo que permanecieron invertidas. Las compras, ventas, dividendos, ingresos registrados y comisiones incluidos forman parte de la rentabilidad; no se consideran aportaciones externas. Una recepción gratuita dentro del periodo necesita un cierre EUR utilizable en su fecha; si es anterior, no se necesita ese cierre para reconstruir la cantidad inicial. Las clasificaciones son privadas para cada usuario y cartera, se conservan en Brújula y se incluyen en la exportación de clasificaciones de mercado.

Las entradas se suponen al inicio de su fecha y las salidas al final. Con esta convención diaria, una aportación el último día recibe el peso de un día, no el de todo el periodo. Se aplica el mismo criterio a la estimación separada de inversiones cubiertas y a los intervalos de la caída observada.

Pasa el ratón por un punto del gráfico monetario o desplaza el foco del teclado hasta él para comparar los flujos externos netos y el resultado de la cartera de esa fecha en la moneda mostrada. Cada valoración y cada flujo se convierten al cambio de su propia fecha antes de calcular el resultado; si faltan cambios históricos, el gráfico se oculta con una explicación. La rentabilidad y la caída máxima del análisis detallado se calculan en EUR y usan su propio periodo. Si las clasificaciones privadas no están disponibles o están en conflicto, se bloquea el cálculo hasta resolverlo.

Es una estimación, no una rentabilidad exacta ponderada por tiempo, anualizada, un resultado fiscal ni asesoramiento. Solo cubre la cartera activa, no los activos externos ni las deudas de **Patrimonio**. El índice de referencia solo refleja precios: excluye dividendos, costes y efectivo de la cartera, así que sirve de contexto, no como comparación equivalente.

### Clasifica todas las posiciones abiertas

1. En **Resumen → Mercado**, abre **Análisis detallado → Configurar exposición por sector, región y divisa**.
2. Pulsa **Editar clasificaciones** para abrir una tarjeta por posición abierta. Cada tarjeta muestra los valores guardados, el grado de clasificación y los cambios sin guardar; introduce o actualiza el sector, la región y la exposición a divisa. Los activos enlazados muestran símbolo, mercado y divisa de cotización. Si los movimientos no incluyen ISIN, se muestra el ISIN confirmado manualmente en la cotización enlazada indicando esa procedencia; si no existe ninguno, se señala la ausencia sin eliminar el enlace de mercado.
3. Usa **Buscar posición** para localizar por nombre, ISIN o símbolo y **Mostrar** para filtrar posiciones con campos vacíos, sugerencias de IA o cambios sin guardar. Los filtros no descartan ediciones ni selecciones. **Guardar todas las clasificaciones** incluye también las posiciones ocultas por el filtro.
4. Si lo deseas, autoriza la IA en **Preferencias → Asistente** y prepara Gemini Nano o configura tu clave personal de Gemini API. Para una sola posición, usa **Sugerir con IA**; para varias, selecciona las posiciones, abre **Sugerir clasificaciones con IA** y pulsa **Sugerir con IA**. El recuento y los controles de selección incluyen las posiciones filtradas. Lee el aviso de privacidad y revisa los campos y sus fuentes antes de guardar.

Abrir la lista no inicia consultas. Al solicitar una sugerencia se consulta Wikipedia por cada posición elegida con algún campo vacío, sin otra confirmación. En español, si ningún título coincide exactamente con el nombre de la posición, Brújula también consulta Wikipedia en inglés. Wikipedia recibe el nombre de la posición y tu IP, no el ISIN, símbolo, importes ni movimientos. El motor elegido analiza los extractos junto al nombre, ISIN y símbolo vinculado: Gemini Nano lo hace localmente, mientras que Gemini API los envía a Google con tu clave personal. Solo se rellenan valores presentes literalmente en un extracto cuyo título coincide con el nombre de la posición o cuyo título o extracto contiene su ISIN. Esa coincidencia no prueba que el artículo corresponda al activo ni que respalde la exposición; un título diferente puede dejar los campos vacíos. Cada campo sugerido muestra la fuente, fecha de última edición y extracto, que se conservan con el valor guardado y su archivo de exportación. Si modificas el valor, se descarta su procedencia anterior. La búsqueda y el análisis pueden tardar varios minutos; puedes cancelarlos. Si se interrumpen, las propuestas anteriores permanecen en el formulario.

Las sugerencias pueden ser erróneas, antiguas o faltar; no se verifican de forma independiente. No se sobrescriben campos existentes ni se guarda nada automáticamente. Wikipedia puede no identificar un fondo o no aportar su exposición geográfica o a divisas real; los campos vacíos siguen siendo manuales. Una cotización enlazada aporta solo símbolo, mercado y divisa de cotización; no demuestra sector, distribución geográfica ni exposición subyacente a divisas. Por eso esos campos siguen siendo editables. Contrasta los datos con fuentes fiables antes de guardar.

Las versiones anteriores de Brújula pueden no leer clasificaciones guardadas con detalles de fuente. Exporta tus clasificaciones desde **Preferencias → Datos y copias → Respaldos portátiles de datos privados** antes de cambiar de versión y utiliza la versión más reciente para restaurarlas si es necesario. El archivo también incluye las clasificaciones de flujos y está asociado al mismo usuario y cartera.

Cada gráfico asigna todo el valor de cada posición cubierta a una sola categoría por dimensión; no desglosa las participaciones de un fondo. Si los filtros o las cifras cambian tras abrir una pregunta contextual, vuelve a abrirla para usar el resumen actualizado.

## Utiliza el asistente con criterio

Las respuestas siguen el idioma seleccionado en Brújula (inglés o español), no una detección automática del idioma de la pregunta. Cambia el idioma de la aplicación para elegir el idioma de respuesta.

El asistente puede usar Gemini Nano en el dispositivo o Gemini API con tu clave personal. Ayuda a interpretar los datos disponibles de la cartera seleccionada, pero no ejecuta operaciones ni sustituye asesoramiento profesional. Para analizarla, pregunta por sus fortalezas, puntos de atención y qué conviene revisar: las sugerencias deben basarse en las métricas y limitaciones disponibles, no en predicciones ni en pesos objetivo. Gemini API está sujeta a las condiciones y límites de Google, que pueden cambiar; no habilites facturación si quieres mantener coste cero. Consulta **Preferencias → Asistente** para revisar el motor, la privacidad y los datos que se compartirán. El permiso describe los datos que puede usar cada función; activarlo no inicia consultas. Al revocarlo se detienen las solicitudes activas y se borra la conversación. Sin autorización el chat queda oculto, incluso para cálculos directos que no usan IA; Resumen y Movimientos siguen disponibles. Se mantienen los controles de propiedad del perfil. Si no está disponible Gemini Nano y no hay una clave personal configurada, las preferencias del asistente no aparecen y el resto de Brújula sigue disponible. Una vista Asistente guardada anteriormente abre las preferencias generales. Comprobar la compatibilidad no descarga ni inicia el modelo.

Al revisar posiciones, el asistente distingue coste invertido, valor de mercado cubierto y resultados realizados o no realizados. Las cotizaciones se acompañan de la fecha del último cierre histórico, no son datos en tiempo real; comprueba la cobertura y antigüedad antes de interpretar el valor. El resumen detallado incluye hasta 12 posiciones prioritarias: si hay más posiciones abiertas, la muestra no representa una revisión individual de toda la cartera. Las sugerencias prácticas se limitan a comprobaciones y hábitos de seguimiento, como revisar cotizaciones antiguas o completar el perfil y las clasificaciones.

Sin una cuenta de Google vinculada, la autorización se guarda para tu usuario en este navegador: se mantiene al recargar o cambiar de cartera hasta que la revoques, y no se aplica a otros usuarios ni dispositivos. Para conservarla entre dispositivos, pulsa **Conectar Google**, elige tu cuenta y autoriza la IA. Repite la conexión en cada dispositivo. Este vínculo es independiente de la sincronización de copias cifradas. Al cambiar de cartera se conserva el permiso de cuenta, pero se borra la conversación.

La decisión se guarda en datos privados de aplicación de Google Drive, separada de las copias, y se conserva en caché en el navegador. Brújula comprueba el estado en segundo plano cuando dispone de un token válido; no espera a Drive antes de cada consulta. Los tokens de Google caducan y reconectar puede requerir iniciar sesión. Sin conexión o sin token se usa la última decisión guardada: una revocación en otro dispositivo puede permanecer sin detectar indefinidamente hasta reconectar. Desactivar la IA surte efecto inmediato aquí; si la sincronización está pendiente, reconecta Google y revisa el estado. Si el permiso local ya no coincide con el historial existente en Drive, reconectar lo revoca de forma segura y conserva la IA desactivada hasta que la vuelvas a autorizar explícitamente. Si el resultado de una autorización es incierto, usa **Desactivar IA y reintentar la revocación** antes de volver a intentarlo. Desconectar este navegador no revoca el permiso remoto; desactiva primero la IA para revocarlo también en otros dispositivos. Los fallos de almacenamiento se notifican y pueden impedir que una revocación sobreviva a la recarga.

El historial del permiso no está cifrado por separado y no contiene datos de la cartera. Está limitado a 1.000 cambios; al alcanzarlos no se sincronizan más cambios y una revocación local queda pendiente.

Si Chrome indica que el modelo aún necesita descargarse, abre el chat y pulsa **Preparar modelo** antes de preguntar. Chrome solo lo inicia tras esa acción; la preparación no necesita datos de cartera. El chat muestra el progreso cuando Chrome lo facilita, seguido de una fase de preparación y un aviso de que está listo. El envío de preguntas se desactiva temporalmente durante la preparación; el resto de la aplicación sigue disponible. **Cancelar preparación** detiene la solicitud de Brújula, aunque Chrome podría continuar su propia descarga. Si falla, puedes reintentar. Chrome puede requerir una conexión sin límite de datos y espacio libre suficiente; el navegador gestiona el modelo y puede volver a descargarlo tras una actualización o limpieza.

El chat tiene un único botón **Enviar** y no necesita seleccionar un modo ni un modelo. Pregunta de forma natural: un coordinador local elige herramientas exactas de cartera, una explicación, una aclaración o una propuesta de búsqueda externa. Las consultas exactas reconocidas, como «mis posiciones», «coste invertido» y «saldo de efectivo», se ejecutan directamente con código, sin llamar ni descargar el modelo, aunque el acceso al chat sí requiere autorización. Las demás preguntas usan el motor activo (Gemini Nano local o Gemini API con tu clave personal); interpretar y explicar una pregunta puede requerir dos llamadas al modelo. El coordinador usa un contexto acotado de la conversación y un plan estructurado que Brújula valida antes de usar herramientas. No se añade otro proveedor ni se habilita facturación.

Pregunta «¿Cuál es el sector, la región y la divisa de mis posiciones?» para consultar las clasificaciones guardadas del usuario y la cartera activos, sin llamada a la IA ni búsqueda externa. Brújula marca los campos vacíos como sin clasificar y muestra hasta 20 posiciones; en **Resumen → Mercado → Análisis detallado** puedes revisarlas o completarlas todas. Las etiquetas guardadas no se verifican de forma independiente. La exposición a divisa no es necesariamente la moneda de cotización, y no se infieren componentes de fondos ni exposiciones subyacentes. Otras formulaciones, filtros o peticiones adicionales pueden requerir la coordinación normal.

En Resumen, **Preguntar sobre el resumen** y **Preguntar sobre esta actividad** abren el chat con una pregunta editable basada en las cifras visibles y las limitaciones de la sección. Brújula no genera una respuesta hasta que revises la pregunta y pulses **Enviar**. Esta ruta contextual utiliza solo el resumen visible acotado en el dispositivo, no el perfil de cartera, el historial del chat ni el contexto general de la aplicación, y no consulta fuentes externas. Sigue siendo necesario autorizar el acceso a la IA; mostrar o abrir la acción no inicia una consulta de IA.

Cuando una explicación de IA utiliza cálculos locales, las cifras aparecen por separado como **Datos de Brújula**, para distinguir registros e interpretación. La conversación muestra las fases de preparación. Las búsquedas externas se detienen siempre en una propuesta: revisa los términos, identificadores y proveedores exactos y pulsa **Confirmar conexión** antes de enviar cualquier solicitud. Los datos que falten se aclaran en el chat; el catálogo personal de fuentes sigue disponible en esas opciones. El coordinador no ejecuta operaciones ni modifica registros. Las consultas por periodo no admitidas requieren aclaración en vez de omitir el periodo silenciosamente.

El campo de escritura permanece en la parte inferior mientras se desplaza la conversación. Al cambiar de sección se conserva la posición de lectura; si estás siguiendo la última respuesta, esta permanece visible. Al enviar una pregunta se vuelve al mensaje más reciente. Por defecto, Enter introduce un salto de línea; activa **Enter envía** junto a Enviar para enviar con Enter y utilizar Mayús+Enter para un salto de línea. La elección dura hasta recargar la página. Las conexiones externas siguen requiriendo su botón de confirmación explícito. Los errores aparecen en la conversación y, si falla una pregunta, queda en el campo para corregirla o reintentarlo. Revoca el acceso en **Preferencias → Asistente**.

El identificador del motor activo aparece junto a **Ver perfil de la cartera**, encima de la conversación. En pantallas estrechas el enlace muestra **Perfil** para dejar más espacio al chat.

### Sigue la respuesta y consulta sus tiempos

Las explicaciones aparecen progresivamente cuando el navegador admite esta función. **Respuesta de IA · generando** identifica texto sin terminar; revisa la respuesta completada. Si falla la generación, se retira el texto incompleto y aparece un error en el chat, con tu pregunta preparada para reintentarlo.

1. Consulta la línea discreta de tiempos bajo una respuesta completada. **Sin IA** identifica un cálculo directo; las demás respuestas muestran el tiempo total de procesamiento y el número de consultas a la IA.
2. Selecciona esa línea para desplegar preparación, coordinación, generación, llegada del primer fragmento y reutilización de sesión. Vuelve a seleccionarla para plegarla; también puedes usar el teclado.

Son mediciones locales temporales, redondeadas en segundos, no telemetría de datos financieros ni una promesa de rendimiento del equipo. El primer fragmento indica cuándo empieza a llegar texto, no cuándo termina toda la respuesta. El tiempo total puede incluir otras tareas, como obtener fuentes que hayas confirmado por separado.

«¿Cuál es mi saldo de efectivo?» se calcula directamente en Brújula. Continuaciones inmediatas y claras, como «Explícame esa estimación» y «¿Y cuál es el principal límite de esa estimación?», también se resuelven directamente cuando el resultado coincide con los registros actuales y parte de un saldo inicial supuesto de cero. Brújula explica cómo se incluyen los movimientos registrados y por qué no es un saldo bancario confirmado. Estas preguntas no consultan el modelo, pero el acceso al chat requiere autorización.

Las explicaciones de otros cálculos locales necesitan una consulta autorizada al modelo cuando el resultado anterior sigue coincidiendo con los registros actuales. Si cambiaron los registros o la referencia es ambigua, se mantiene la coordinación normal. El modelo recibe los hechos verificados y el historial con la IA sin cálculos duplicados ni datos de perfil o concentración ajenos al cálculo. El análisis general de la cartera sigue recibiendo su contexto autorizado pertinente.

Cuando Chrome admite las comprobaciones necesarias, Brújula reutiliza la sesión de respuesta completada solo si todo su contexto coincide exactamente con los datos e historial actuales y cabe la siguiente pregunta. En caso contrario, entrega el contexto actual a una sesión aislada. Si el navegador indica que se desbordó el contexto, se descarta la respuesta en vez de omitir información anterior silenciosamente. Las sesiones permanecen temporalmente en memoria del navegador; revocar el acceso o reiniciar el asistente las libera sin reentrenar ni borrar el modelo descargado.

Para cada pregunta autorizada, Brújula selecciona un resumen acotado de la cartera actual, la conversación y los resultados locales recientes y lo entrega al motor activo. Gemini Nano se ejecuta localmente; Gemini API recibe el contexto autorizado según el nivel de privacidad elegido. Los resultados recientes pueden haber cambiado: contrástalos con los registros actuales. La IA ofrece explicaciones educativas que debes revisar. Los requisitos del modelo, privacidad, condiciones y límites de las fuentes están en **Preferencias → Asistente**.

En **Preferencias → Asistente → Fuentes externas**, puedes añadir hasta 12 páginas HTML públicas por HTTPS como fuentes personales. Cada una tiene un nombre y una URL exacta y se guarda en tus preferencias privadas locales; requiere confirmación propia antes de cada consulta. Se incluye en la copia cifrada de Google Drive. Brújula lee un extracto acotado y lo entrega al motor activo junto al resumen autorizado de la cartera; el proveedor externo recibe solo la URL de la página y tu IP, nunca posiciones, importes o movimientos. La página se consulta directamente desde el navegador, así que el sitio debe permitir el acceso entre dominios (CORS). No se admiten PDF, hosts privados, credenciales, localhost ni páginas bloqueadas por CORS.

Las fuentes sugeridas son puntos de partida, no conexiones de datos verificadas. Después de añadir una, usa **Probar lectura** para revisar el extracto disponible; una lectura correcta no garantiza datos completos, actuales ni pertinentes. La página del Valor de Referencia del Catastro es para consulta manual autenticada, no para acceder automáticamente al valor de un inmueble. No introduzcas referencias catastrales, NIF ni credenciales en Brújula.

**Gemini Nano** se ejecuta en la propia ventana del asistente mediante la Prompt API local del navegador, sin fallback de IA en la nube. Cuando Chrome lo descarga, queda en ese perfil y se reutiliza en sesiones posteriores; puede volver a descargarse si se actualiza, se borra el perfil o el navegador libera espacio. Si el modelo se puede descargar pero aún no está instalado, el asistente aparece y Chrome puede descargarlo o prepararlo en la primera consulta con IA autorizada, no al abrir Brújula. La disponibilidad depende de la compatibilidad del navegador, hardware, espacio y estado del modelo, no solo del nombre del navegador. Gemma y Qwen ya no se ofrecen: las preferencias antiguas no pueden activarlos y se conservan las demás preferencias guardadas.

La disponibilidad del modelo depende de tu instalación y dispositivo. Un modelo local puede requerir descarga y recursos del equipo. No ejecuta operaciones ni sustituye asesoramiento profesional: contrasta las cifras importantes con tus registros y sus explicaciones de cálculo.

**Relacionado:** [Finanzas personales](Finanzas-personales) · [Ayuda](Ayuda)
