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

Tras la primera carga completa, la aplicación instalada se abre desde su propio icono y las vistas cargadas quedan disponibles sin conexión. Las importaciones, ediciones y la sincronización requieren un navegador compatible con almacenamiento local. Borrar los datos del sitio elimina la base local de ese dispositivo.

Cuando hay una versión nueva, Brújula puede ofrecer **Actualizar** o **Más tarde**. Guarda los cambios pendientes antes de actualizar. Si una instalación anterior no muestra el aviso, puede necesitar una recarga manual tras publicar la corrección; no borres los datos del sitio.

Para identificar la aplicación que tienes abierta, entra en **Preferencias → General** y pulsa **Ver información** en **Acerca de Brújula**. El diálogo muestra la versión, la edición y, cuando se ha incluido al compilar, un identificador abreviado de compilación. **No disponible** significa que no se proporcionó ese identificador; no indica un fallo de actualización. En un teléfono, entra primero en **Más → Abrir vista completa**.

### Elige la apariencia

Abre **Preferencias → General → Tema**, o **Más → Tema** en la vista de teléfono. **Sistema** es la opción predeterminada cuando no has seleccionado un tema: sigue la preferencia clara u oscura que comunica tu navegador o dispositivo y se actualiza automáticamente cuando cambia, sin recargar. Elige **Claro** u **Oscuro** para mantener una apariencia fija; se conserva cualquier selección explícita anterior.

La opción guardada **Sistema** sigue siendo automática cuando se incluye en una copia restaurada: cada dispositivo utiliza su propia apariencia, sin heredar el color que tenía el otro.

## 2. Sincroniza cada dispositivo de forma privada

Abre **Preferencias → Datos y copias**, elige una frase de al menos 12 caracteres y conecta tu cuenta de Google; en un dispositivo sin vincular, un aviso descartable **Configurar copia** en la parte superior te lleva allí. Brújula cifra cada copia en el dispositivo antes de guardarla en el espacio privado de datos de aplicación de tu Drive. Con la frase recordada y el acceso vigente, la sincronización es automática durante la misma sesión de página. Después de recargar, volver a abrir o caducar el acceso, pulsa **Reconectar con Google** para reanudarla. Brújula nunca abre la ventana de Google en segundo plano ni combina copias distintas.

Para trasladar una cartera existente a la aplicación unificada, exporta una copia JSON de Brújula desde la versión local o alojada anterior, abre la nueva dirección y pulsa **Importar copia**. Revisa la cartera activa y el informe antes de retirar o sobrescribir la copia antigua. Las instantáneas existentes de Drive contienen el formato SQLite anterior y el navegador no puede restaurarlas automáticamente; conserva la instalación antigua hasta comprobar la migración JSON.

## 3. Conserva una segunda copia

La sincronización con Google Drive es cómoda, pero no sustituye una exportación JSON independiente. Guárdala en un lugar seguro e identifica la fecha y la cartera.

## 4. Selecciona la cartera correcta

Comprueba la cartera activa antes de importar o editar. Una cartera creada correctamente queda seleccionada automáticamente. Empieza con un extracto pequeño y completo y revisa la vista previa.

En las listas de datos, un resaltado discreto sigue al ratón o al foco del teclado. No selecciona el registro; utiliza las casillas o acciones disponibles para hacerlo.

**Después:** [Importar tus primeros registros](Importaciones) · [Privacidad y copias](Privacidad-y-copias)

## 5. Lee el Resumen de un vistazo

**Resumen → Resumen** es la pantalla de inicio y no tiene secciones plegadas. Bajo tu patrimonio total agrupa todo en dos categorías: **Mercado** (composición por valor de mercado o coste, posiciones abiertas, evolución histórica si está cargada y actividad de compra; solo aparece si tienes actividad de mercado) y **Movimientos** (entradas, salidas y flujo neto de efectivo del mes frente a los mismos días del mes anterior, gráfico de seis meses, etiquetas con mayor gasto de los últimos tres meses —sin inversión ni traspasos propios— y tus últimos registros). El gráfico de compras conserva visibles los seis meses en pantallas estrechas con valores compactos; los importes exactos siguen disponibles al enfocar o pasar el ratón, y la referencia de media permanece separada de las barras. Una franja final de **Estado de los datos** muestra la cobertura de cotizaciones, los movimientos etiquetados y las ventas por revisar. Las cifras del mes son flujos de efectivo, no ahorro, y un bloque vacío explica qué falta en lugar de mostrar ceros.

En los gráficos que ofrecen detalles, pasa el ratón por una barra o punto —o desplaza el foco del teclado hasta él— para consultar su fecha o periodo y valor. Las leyendas y notas cercanas explican cada serie; los datos ausentes no se completan.

Si Gemini Nano está disponible, autoriza la IA en **Preferencias → Asistente** para mostrar las acciones opcionales de IA. Elige **Preguntar sobre el resumen** debajo de las cifras de cartera o **Preguntar sobre esta actividad** en la actividad de la cuenta. Brújula prepara una pregunta editable usando solo las cifras visibles y sus limitaciones indicadas. Revísala y pulsa **Enviar**; no se genera una respuesta hasta que la envíes. Esta explicación local no utiliza tu perfil, el historial de conversación ni fuentes externas.

## 6. Utiliza la vista de teléfono

La próxima versión incorpora automáticamente una vista más sencilla en pantallas de teléfono. Tablet y ordenador conservan la aplicación completa. Es la misma aplicación y base de datos, no otra cuenta ni una copia separada de tus registros.

| En la barra inferior | Qué puedes hacer |
| --- | --- |
| **Inicio** | Consultar el efectivo calculado, las entradas/salidas registradas del mes y los cinco últimos movimientos. |
| **Movimientos** | Buscar, elegir un periodo y abrir los detalles de un registro para editarlo o eliminarlo. La lista se carga progresivamente. |
| **Añadir** | Registrar un gasto/retirada o ingreso/entrada con importe, concepto y fecha. Elegir el origen de la cuenta cuando haya varios. |
| **Más** | Abrir la cartera resumida a coste, los mensajes, el tema, las copias o la aplicación completa. |

La lista de movimientos muestra el periodo y el número de resultados en el idioma seleccionado.

![Inicio para teléfono con cifras ficticias de efectivo y navegación fija Inicio, Movimientos, Añadir y Más](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/phone-home-en.png)

*Vista de teléfono en inglés, con datos ficticios de demostración. El efectivo calculado no es una consulta al saldo bancario.*

Entra en **Más → Abrir vista completa** para importar extractos, registrar inversiones, clasificar, conciliar y utilizar análisis avanzados. En un teléfono, el botón **Vista móvil** de la cabecera completa recupera el diseño sencillo. La elección se recuerda en el navegador actual, sin sincronizarla con otros dispositivos.

Cuando las pestañas no caben, un borde difuminado indica que hay más en esa dirección. Desliza o desplaza horizontalmente para verlas; con el teclado, usa las flechas, Inicio o Fin.

Detalles importantes:

- Las entradas y salidas incluyen transferencias y operaciones de inversión: no equivalen automáticamente a salario, consumo o ahorro.
- Sin un cierre confirmado, el efectivo parte de cero estimados. Los flujos desconocidos y los resúmenes incompletos se identifican expresamente.
- Introduce un importe positivo en EUR. Incluye los cargos en el total rápido; este formulario no añade una comisión aparte. El gasto se registra como retirada, sin clasificarlo automáticamente como consumo.
- Movimientos conserva los filtros avanzados existentes y muestra un aviso cuando se aplican. **Restablecer búsqueda y filtros** los elimina y recupera el periodo predeterminado.
- Las carteras de solo lectura y las enlazadas no ofrecen creación rápida ni modificación directa de registros en esta vista sencilla.
- El diseño no conecta dispositivos por sí solo. Utiliza el flujo existente de copias cifradas en Drive o una copia JSON verificada, y conserva otra copia independiente.
