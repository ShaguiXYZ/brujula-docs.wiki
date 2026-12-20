# Primeros pasos

[Inicio](Inicio) · [English](Getting-started) · **Español**

## 1. Abre la misma aplicación en todos tus dispositivos

Abre [brujulaxyz.web.app](https://brujulaxyz.web.app/) en Chrome, Edge o Safari. Brújula mantiene la base activa en ese navegador y dispositivo; la dirección sirve los archivos de la aplicación, no tus datos financieros.

1. Abre la dirección con HTTPS.
2. Elige **Instalar Brújula** cuando lo ofrezca el navegador.
3. En Android, abre el menú del navegador y selecciona **Instalar aplicación**.
4. En iPhone o iPad, abre **Compartir** en Safari y elige **Añadir a pantalla de inicio**.
5. En Windows o macOS, instálala desde la barra de direcciones o el menú del navegador.

En **Preferencias → General**, abre **Ver instrucciones** para consultar los pasos de tu dispositivo. El botón **Instalar** aparece ahí solo cuando el navegador ofrece la instalación.

Tras la primera carga completa, la PWA instalada se abre desde su propio icono y las vistas cargadas quedan disponibles sin conexión. Las importaciones, ediciones y la sincronización requieren un navegador compatible con almacenamiento local. Borrar los datos del sitio elimina los datos locales de ese dispositivo.

Al abrir Brújula, la pantalla de bienvenida describe la fase en curso: preparar el almacenamiento privado, abrir el espacio, cargar registros y preferencias o preparar la vista. Las fases no son un porcentaje ni una estimación del tiempo restante. Las carteras grandes pueden tardar en prepararse y la animación puede detenerse mientras el navegador está ocupado.

Cuando hay una versión nueva, Brújula puede ofrecer **Actualizar** o **Más tarde**. Guarda los cambios pendientes antes de actualizar. Si una instalación anterior no muestra el aviso, puede necesitar una recarga manual tras publicar la corrección; no borres los datos del sitio.

Para identificar la aplicación que tienes abierta, entra en **Preferencias → General** y pulsa **Ver información** en **Acerca de Brújula**. El diálogo muestra la versión, la edición y, cuando se ha incluido al compilar, un identificador abreviado de compilación. **No disponible** significa que no se proporcionó ese identificador; no indica un fallo de actualización.

### Elige la apariencia

Abre **Preferencias → General → Tema**. **Sistema** es la opción predeterminada cuando no has seleccionado un tema: sigue la preferencia clara u oscura que comunica tu navegador o dispositivo y se actualiza automáticamente cuando cambia, sin recargar. Elige **Claro** u **Oscuro** para mantener una apariencia fija; se conserva cualquier selección explícita anterior.

La opción guardada **Sistema** sigue siendo automática cuando se incluye en una copia restaurada: cada dispositivo utiliza su propia apariencia, sin heredar el color que tenía el otro.

## 2. Sincroniza cada dispositivo de forma privada

Abre **Preferencias → Datos y copias**, elige una frase de al menos 12 caracteres y conecta tu cuenta de Google; en un dispositivo sin vincular, un aviso descartable **Configurar copia** en la parte superior te lleva allí. Brújula cifra cada copia en el dispositivo antes de guardarla en el espacio privado de datos de aplicación de tu Drive. La sincronización automática está desactivada por defecto y puedes activarla si recuerdas la frase. Después de recargar, volver a abrir o caducar el acceso, **Reconectar con Google** solo renueva el permiso: pulsa **Sincronizar ahora** para sincronizar. Si activaste la sincronización automática, se reanuda tras el intervalo elegido y puede crear copias sin otra pulsación. Brújula nunca abre la ventana de Google en segundo plano ni combina copias distintas.

Para trasladar una cartera existente al navegador/PWA, exporta una copia JSON de Brújula desde la versión anterior, abre la nueva dirección y pulsa **Importar copia**. Revisa la cartera activa y el informe antes de retirar o sobrescribir la copia anterior. Algunas instantáneas antiguas de Drive usan un formato que el navegador/PWA no puede restaurar directamente; exporta y verifica una copia JSON desde la versión anterior.

## 3. Conserva una segunda copia

La sincronización con Google Drive es cómoda, pero no sustituye una exportación JSON independiente. Guárdala en un lugar seguro e identifica la fecha y la cartera.

## 4. Selecciona la cartera correcta

Comprueba la cartera activa antes de importar o editar. Una cartera creada correctamente queda seleccionada automáticamente. Empieza con un extracto pequeño y completo y revisa la vista previa.

En las listas de datos, un resaltado discreto sigue al ratón o al foco del teclado. No selecciona el registro; utiliza las casillas o acciones disponibles para hacerlo.

> **Próxima versión:** en las listas paginadas, utiliza las flechas junto al indicador central para ir a la página anterior o siguiente. También puedes enfocar las flechas con el teclado; las que no están disponibles aparecen desactivadas.

### Utiliza las acciones contextuales

Haz clic derecho en un elemento o sección compatible para acceder a acciones rápidas, como editar un movimiento, abrir un objetivo o gestionar una etiqueta. Con el teclado, enfoca el elemento o uno de sus controles y pulsa **Menú** o **Mayús + F10**; utiliza las flechas y **Esc** para desplazarte y cerrar. Las acciones dependen del elemento, tus permisos y la pantalla actual. Los diálogos y ventanas emergentes no ofrecen acciones de la pantalla que queda detrás; donde no hay ninguna acción pertinente, no aparece ningún menú.

Los campos de texto y otros controles de formulario conservan el menú del navegador. El menú rápido no está disponible mientras la privacidad de pantalla oculta datos. En dispositivos táctiles, utiliza los botones existentes; la disponibilidad del gesto de clic derecho depende del dispositivo y del navegador.

### Reconoce una operación en curso

> **Próxima corrección:** se está unificando el procesamiento en acciones y diálogos.

- Una luz recorre el contorno del botón que inicia la operación; las acciones de texto compactas utilizan un suave resplandor y un subrayado punteado. Se conservan el texto, el tamaño y el nombre accesible. Si has reducido el movimiento, se muestra un indicador estático.
- Una barra descriptiva discreta aparece solo cuando Brújula conoce la cantidad real completada y el total. No predice el tiempo restante.
- Si hay fases identificables pero no un total medible, una descripción cercana explica la fase actual, sin porcentaje ni un popup de procesamiento separado.

Tras cualquier confirmación necesaria, el indicador empieza antes de la preparación costosa cuando es posible. Las ventanas de autorización del navegador siguen abriéndose desde tu pulsación. No repitas la acción mientras su control esté ocupado; si falla, revisa el mensaje local y vuelve a intentarlo. Los borradores protegidos de los diálogos siguen disponibles.

Mientras se comprueba un filtro de clase económica en **Movimientos**, el área de resultados conserva su espacio y muestra una cubierta compacta y estructurada en lugar de una zona grande en blanco o coincidencias desactualizadas. En la primera carga, listas, gráficas y paneles usan formas de carga acordes con su contenido; si ya había datos, permanecen visibles pero atenuados, suavizados y bloqueados bajo una capa translúcida con luz en movimiento, para conservar contexto sin presentarlos como el resultado nuevo. La clasificación se procesa en este dispositivo; si no puede completarse, reinténtala desde el mensaje mostrado.

**Movimientos** separa los espacios de **Movimientos** y **Clasificación**. El primero conserva la búsqueda, los filtros, las acciones de filas y el análisis del periodo; el segundo abre la revisión de tratamientos de efectivo y los enlaces a etiquetas y reglas automáticas. Se conservan los filtros y el espacio seleccionado al navegar. **Mercado** aplica el mismo criterio entre **Análisis** y **Gestionar activos**. La gestión se presenta como un catálogo completo: resume activos guardados, enlazados y referencias, muestra una configuración explícita cuando falta proveedor y mantiene visible la gestión guardada sin desplegables anidados. Cada resultado donde procede puede aceptar un **ISIN de verificación manual** antes de añadirlo. Si el término buscado ya es un ISIN válido, se propone automáticamente y se identifica como dato procedente de la búsqueda; debes seguir confirmando que pertenece exactamente a esa cotización según un documento fiable, porque el dígito de control no lo demuestra por sí solo. Una posición enlazada puede rellenarlo con su ISIN registrado, y los pares de divisas omiten el campo porque no aplica.

En el planificador mensual, al cambiar el año, el histórico, la vista o el filtro del calendario, una cubierta oculta temporalmente el análisis mientras se actualiza. Los controles principales del planificador y los demás apartados del Resumen siguen disponibles; el análisis utiliza la selección más reciente.

### Encuentra información

Pulsa la lupa de la cabecera o **Alt + Shift + F** para buscar en la cartera activa desde este dispositivo. El índice se prepara en segundo plano y su progreso solo aparece dentro del buscador. Incluye movimientos, inversiones, etiquetas, objetivos, préstamos, activos y deudas externos, previsiones y algunas secciones. No indexa informes ni el contenido de copias. Muestra hasta 40 resultados: concreta las palabras si necesitas afinar. Si no se pueden cargar algunos datos privados, el buscador lo indica.

El buscador espera a que los datos privados terminen de actualizarse antes de indexar el patrimonio y descarta lecturas pendientes si cambias de cartera o sesión. Una actualización temporal no se trata como un fallo de almacenamiento; los fallos reales siguen mostrando el aviso de búsqueda parcial.

La búsqueda también encuentra secciones indexadas de la aplicación y apartados disponibles por su título o por términos relacionados en español e inglés. Los resultados identifican su tipo y muestran la ubicación de cada sección; los títulos exactos aparecen primero. Se omiten los apartados que dependen de datos o permisos no disponibles. Abre un resultado para seleccionar su pestaña y desplegar su contenido. Consulta **¿Qué puedo encontrar?** para conocer el alcance del índice.

El resultado seleccionado muestra un indicador discreto mientras se prepara su destino.

Abre un resultado para ir a su información. En movimientos, **Volver** recupera la vista y los filtros anteriores. En el buscador, usa el control de privacidad junto a **Cerrar** para ajustar la privacidad de pantalla, o despliega **Atajo de teclado** para cambiar la combinación o recuperar la predeterminada. Se guarda solo en este navegador; el navegador o el sistema pueden reservar algunas combinaciones.

**Después:** [Importar tus primeros registros](Importaciones) · [Privacidad y copias](Privacidad-y-copias)

## 5. Lee el Resumen de un vistazo

**Resumen → Resumen** es la pantalla de inicio y no tiene secciones plegadas. Bajo tu patrimonio total agrupa todo en dos categorías: **Mercado** (composición por valor de mercado o coste, posiciones abiertas, evolución histórica si está cargada y actividad de compra; solo aparece si tienes actividad de mercado) y **Movimientos** (entradas, salidas y flujo neto de efectivo del mes frente a los mismos días del mes anterior, gráfico de seis meses, etiquetas con mayor gasto de los últimos tres meses —sin inversión ni traspasos propios— y tus últimos registros). El gráfico de compras conserva visibles los seis meses en pantallas estrechas con valores compactos; los importes exactos siguen disponibles al enfocar o pasar el ratón, y la referencia de media permanece separada de las barras. **Estado de los datos** señala los problemas por revisar; el diagnóstico detallado está en Salud de la cartera. Las cifras del mes son flujos de efectivo, no ahorro, y un bloque vacío explica qué falta en lugar de mostrar ceros.

En los gráficos que ofrecen detalles, pasa el ratón por una barra o punto —o desplaza el foco del teclado hasta él— para consultar su fecha o periodo y valor. Las leyendas y notas cercanas explican cada serie; los datos ausentes no se completan.

Si Gemini Nano está disponible, autoriza la IA en **Preferencias → Asistente** para mostrar las acciones opcionales de IA. Elige **Preguntar sobre el resumen** debajo de las cifras de cartera o **Preguntar sobre esta actividad** en la actividad de la cuenta. Brújula prepara una pregunta editable usando solo las cifras visibles y sus limitaciones indicadas. Revísala y pulsa **Enviar**; no se genera una respuesta hasta que la envíes. Esta explicación local no utiliza tu perfil, el historial de conversación ni fuentes externas.

## 6. Utiliza teléfonos y tabletas

La aplicación completa está disponible en teléfonos y tabletas. Usa la navegación lateral para abrir Resumen, Cartera, Mercado, Movimientos y Preferencias; amplíala cuando necesites ver los nombres. En pantallas estrechas, abre **Opciones de cabecera** para cambiar el idioma o exportar una copia. La búsqueda y la privacidad de pantalla permanecen en la cabecera.

Cuando el asistente está autorizado en escritorio, **Brújula contigo** puede generar discretamente como máximo una idea motivacional habitual al día mientras el navegador está inactivo; los cambios de logros pueden generar anuncios adicionales. No se genera ni se muestra en móvil. Usa solo señales agregadas anónimas —nunca nombres, identificadores de activos, importes ni movimientos— y aparece junto al avatar animado con un gesto acorde a su intención.

El bocadillo se retira después de 20 segundos y vuelve al situar el cursor o el foco en el avatar. Al abrir el chat, busca **Una idea para ti** al principio de la conversación y despliega la frase si deseas leerla completa o elegir **Ocultar idea hasta mañana**; no forma parte del historial ni se envía como contexto de tus preguntas. La idea se conserva solo en memoria durante la sesión y el contexto actuales, no al recargar la aplicación. Se solicitan versiones en ambos idiomas en una misma generación para adaptarla al idioma elegido, aunque la calidad del texto depende del modelo. También puedes desactivar la función en **Preferencias → Asistente**. El modo de privacidad máxima no la envía a Gemini API: solo usa Gemini Nano local cuando está disponible.

Abre **Preferencias → Perfil personal** para revisar **250 logros privados** organizados en diez colecciones. Los objetivos avanzan de acciones sencillas y verificables a hábitos más amplios de organización y planificación financiera. Los hitos permanentes conservan su fecha aunque cambie después una condición; los objetivos vigentes solo se muestran activos mientras se cumple su requisito. El país de residencia y el enfoque de motivación son opcionales y nunca crean una clase social, un ranking por país ni requisitos diferentes. La galería usa trofeos originales, y el asistente de escritorio puede anunciar de forma amable las consecuciones o pérdidas de objetivos vigentes. Todo el progreso solo viaja en copias cifradas de Drive o portátiles.

Junto a los trofeos encontrarás **Una constelación de pequeños pasos**, un mapa lúdico con tres caminos: registros, organización y planificación. Despliega **Explorar tus misiones** para ver nueve misiones nuevas, independientes de los trofeos, que combinan datos como movimientos, etiquetas, presupuestos y saldos de la cartera activa. La barra muestra cuántas de esas nueve misiones están completadas. Cada camino avanza en orden del nivel 0 al 3; corto, medio y largo describen el esfuerzo, sin fechas límite. Puedes elegir los caminos que te resulten útiles. Los niveles se recalculan si cambian los datos, y las fechas importadas no demuestran actividad periódica. Es un resumen local de datos registrados, no una valoración de tus conocimientos ni de tu riesgo financiero.

Elige **Perfil personal** desde el avatar al final de la barra lateral. Puedes sustituir «Usuario local» por un nombre privado y elegir una imagen local o conservar las iniciales. Los PNG, JPEG y WebP se reducen en este navegador a una miniatura WebP; el nombre y la imagen no se envían a fuentes de mercado ni al asistente. Permanecen privados en el navegador y solo llegan a otro dispositivo cuando restauras la misma copia cifrada de Drive o portátil. La misma vista está disponible en **Preferencias → Perfil personal**.

En **Últimos movimientos**, las fechas, los tipos y las clases económicas se alinean con la descripción, dejando el icono en su propia columna. En las pantallas más estrechas, los importes pasan debajo de los detalles para conservar espacio de lectura; no cambian los registros ni los cálculos.

Mientras se carga un destino, una luz recorre su contorno e ilumina suavemente el texto y el contador; el indicador sigue visible con la navegación plegada. Se respeta la preferencia de movimiento reducido.
Al abrir o plegar la barra, sus iconos, nombres, contadores y datos de cuenta se reorganizan de forma coordinada. En escritorio, el aviso de privacidad aparece o desaparece sin reajustar su texto durante la transición.
En las tarjetas de límites de gasto, las acciones también se resaltan al pasar el cursor o enfocarlas con el teclado; eliminar un límite usa un tratamiento de advertencia diferenciado.

Cuando las pestañas no caben, un borde difuminado indica que hay más en esa dirección. Desliza o desplaza horizontalmente para verlas; con el teclado, usa las flechas, Inicio o Fin.

Los paneles desplazables usan una barra discreta adaptada al tema. Desplázate normalmente con el ratón o el dedo; con alto contraste se utiliza la barra del sistema.

El diseño no conecta dispositivos por sí solo. Utiliza copias cifradas en Drive o una copia JSON verificada, y conserva otra copia independiente.
