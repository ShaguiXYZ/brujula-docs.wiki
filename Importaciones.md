# Importar registros

[Inicio](Inicio) · [English](Imports) · **Español**

## Antes de empezar

Conserva el extracto original y realiza una copia antes de una importación importante. Utiliza un formato admitido por el importador de tu versión; la extensión del archivo no garantiza su compatibilidad.

## Importa con una identidad fiable

1. Selecciona la cartera de destino.
2. Abre la importación y elige el archivo.
3. En la vista previa, comprueba la **cartera de destino** destacada, el proveedor y una referencia de cuenta estable.
4. En una cartera combinada, selecciona el origen de la cuenta original.
5. Revisa fechas, importes, dirección del efectivo, duplicados y filas rechazadas.
6. Si lo necesitas, indica el efectivo esperado y revisa la convención de importes explicada abajo.
7. Guarda solo si la vista previa coincide con el extracto y comprueba el resultado.

Reutiliza el **mismo origen, proveedor y referencia de cuenta** al importar de nuevo esa cuenta. Otra cuenta real necesita una identidad distinta.

La aplicación no dispone actualmente de una anulación automática por archivo. Si cargas un extracto en la cartera equivocada, revisa los movimientos y cualquier conciliación de efectivo antes de corregirlos manualmente; no borres registros anteriores ajenos a la carga.

Si un nombre de activo o una descripción supera los 200 caracteres, Brújula lo acorta y añade una huella estable para distinguir textos largos. Si falta un identificador de origen, genera uno para reconocer ese movimiento al volver a importar, incluso después de editarlo. La parte final no se guarda: conserva el extracto original. El informe de importación indica cuántas filas procesadas se modificaron, incluidas las coincidencias omitidas, y muestra hasta 20 posiciones entre los movimientos leídos; no son necesariamente las filas del archivo. Los ISIN y los identificadores de origen demasiado largos se rechazan, no se recortan.

En **Mensajes**, abre el informe y selecciona **Editar movimientos ajustados** para revisar cada movimiento guardado que pueda vincularse con una fila modificada. El enlace abre su edición; los movimientos eliminados o no vinculados requieren una revisión manual del extracto.

Si una carga falla de forma inesperada, revisa **Mensajes → Errores de la aplicación** y utiliza **Copiar diagnóstico**. El aviso incluye la fase, el proveedor reconocido, la versión y el modo, pero no el nombre del archivo, mensajes originales, trazas, identidades ni datos financieros. Puedes añadir pasos para reproducirlo sin datos personales. Si falló el guardado, comprueba los movimientos antes de reintentar.

> Brújula no solicita credenciales del bróker ni se conecta extraoficialmente a tu banco para completar registros.

## Relaciona un nuevo tipo de movimiento del banco

Un nombre nuevo en un extracto reconocido no obliga a esperar una actualización del proveedor. En **Significado de los movimientos** aparecen primero los tipos desconocidos, con su número de filas y un ejemplo del archivo.

1. Contrasta el nombre del banco, el concepto y el importe con signo con el extracto original.
2. Elige **Importar como**: compra, venta, recepción gratuita, dividendo, ingreso, reintegro, comisión u otro. Selecciona **Excluir estas filas** solo si es intencionado.
3. Comprueba la vista previa y los recuentos actualizados antes de importar. El movimiento participa en los mismos cálculos de la cartera que cualquier otro del tipo elegido.

Los tipos automáticos quedan en segundo plano; **Revisar todos los tipos** permite inspeccionarlos o cambiarlos. Las listas largas se paginan sin perder elecciones. La importación universal conserva su selector de tipos en **Dales sentido**.

Con **Recordar ajustes y equivalencias en este navegador** activado (por defecto), completar la importación guarda las elecciones explícitas para **tu usuario, cartera de destino y proveedor en este navegador**. Incluye los nuevos tipos configurados en la importación universal. Al volver a abrir un extracto se recuperan y puedes cambiarlas antes de importar. Vacía la selección de un proveedor específico para recuperar su regla automática, o deja un nombre desconocido sin relacionar para excluirlo. Las equivalencias explícitas de los formatos universales con nombre tienen prioridad sobre las predeterminadas de la cartera.

Las equivalencias no completan unidades, importes ni fechas, no evitan la validación del formato original ni reescriben movimientos guardados. Un extracto de efectivo sigue sin aportar las unidades necesarias para una compra o venta. Si cambiar el significado contradice una operación ya guardada, se mantiene la revisión de identidad existente. Las copias JSON de Brújula conservan sus tipos validados y no se reclasifican.

En **Ajustar mapeo de columnas**, cada campo indica si es obligatorio para el formato, opcional o necesario según el movimiento. Las compras y ventas necesitan activo, unidades e importe o precio; un dividendo necesita activo e importe y una recepción gratuita necesita activo y unidades. El proveedor puede obtener algunos datos de otras columnas o completar el concepto de efectivo. Sus comprobaciones originales siguen vigentes.

Las recepciones gratuitas añaden unidades con coste cero y no modifican el efectivo. Su importe, comisiones e impuestos no se aplican al coste ni al efectivo, aunque algunos datos se conserven en el movimiento. La revisión avisa de este tratamiento; contrasta el extracto antes de importar cargos por separado para evitar omisiones o duplicados. La aplicación no deduce el tratamiento fiscal de una operación corporativa.

Si una fila no aporta datos válidos, abre **Datos que necesitan revisión** en el resumen para ver el tipo, la información ausente y las columnas relacionadas. Una misma fila puede aparecer en varios motivos; estos recuentos no se suman. Corrige el archivo o el mapeo y comprueba la vista previa actualizada. Las filas inválidas no se importan. En la importación universal, los motivos aparecen por fila en la revisión.

Solo continúan las filas válidas; un tipo desconocido sin relacionar se excluye sin bloquear las compatibles. Nunca se adivina que un tipo desconocido significa «Otro». Las equivalencias son preferencias privadas de este dispositivo/navegador: no se comparten con colaboradores, se sincronizan con otros dispositivos ni se incluyen en las copias de cartera. Si no pueden leerse, puedes importar manualmente sin sobrescribir reglas ilegibles. Si falló su guardado después de guardar los movimientos, el resultado lo indica: revisa los tipos la próxima vez en lugar de repetir una importación ya completada.

## Reutiliza la configuración de importación de una cartera

La misma opción guarda las columnas asociadas (incluida la de comentario opcional), el apodo de cuenta, el origen y la convención bruto/neto. En la importación universal conserva también los formatos de fechas/números, la columna de moneda, la hoja/fila de cabeceras y la referencia opcional de una celda de saldo, nunca su importe.

Al abrir otro archivo compatible, **Configuración recordada aplicada** identifica la cuenta. Comprueba la vista previa y modifica cualquier campo normalmente. La aplicación automática requiere cabeceras exactamente coincidentes y una única cuenta/hoja compatible con un origen disponible. Los nuevos nombres de movimientos no cambian las cabeceras: relaciónalos sin volver a configurar el resto.

- Si coinciden varias cuentas u hojas, elige una configuración en **Opciones de reutilización y privacidad**, o selecciona expresamente **Configurar esta cuenta manualmente**. No se elige una cuenta por ti.
- Si cambian las cabeceras o falta un origen guardado, no se aplica ninguna configuración. Revisa los campos; al completar la importación puede recordarse la nueva estructura por separado.
- Desmarcar el recuerdo evita guardar cambios de esa importación, pero no borra ajustes anteriores. Para retirar un perfil aplicado, utiliza **Opciones de reutilización y privacidad → Olvidar esta configuración y restablecer campos** y confirma una sola vez. Se restablecen los campos y se desactiva el recuerdo para esa importación. Los movimientos y las equivalencias recordadas por separado se conservan.
- Una cuenta o estructura nueva no sustituye la configuración de otra cuenta. Se conservan hasta 20 configuraciones por cartera/proveedor, privadas para tu usuario en este navegador, sin sincronización entre dispositivos ni inclusión en las copias de cartera.

Estos perfiles automáticos nunca guardan saldos, filas, aprobaciones de duplicados/conflictos, permisos sobre apariciones idénticas ni la confirmación de revisión de moneda. Revisa la moneda en cada importación universal y vuelve a leer cualquier celda de saldo. El saldo recién detectado por un lector bancario sigue disponible para revisarlo: no es el de la importación anterior. Los formatos universales con nombre siguen siendo independientes y utilizables entre carteras.

## Importación guiada · tu propio CSV o Excel

Cuando ningún proveedor específico reconoce un archivo, Brújula abre **Importación universal**. Los importadores bancarios y las copias de Brújula mantienen su propio flujo. Durante la preparación se muestra lo que se está haciendo y qué viene después, sin inventar porcentajes de avance.

Si hay filas introductorias, Brújula propone una posible cabecera y detecta el separador CSV a partir de los primeros registros, aunque el título use otro separador. Comprueba la cabecera y, si no es correcta, elige la hoja y la fila manualmente. Si las columnas no se separan bien, revisa el CSV y vuelve a guardarlo con un separador coherente. Esto no confirma la divisa ni la interpretación de los movimientos.

1. **Conecta columnas.** Revisa las sugerencias de fecha, tipo de operación, activo/concepto e importe. Despliega **Detalles de inversión** para unidades, precio, ISIN/símbolo y comisiones. Las fechas nativas de `.xlsx` se reconocen desde seriales 1900/1904, celdas ISO tipadas y resultados numéricos de fórmulas; las importaciones ISO, DD/MM/AAAA y MM/DD/AAAA existentes no cambian. Los errores de fórmula se rechazan como valores no válidos, nunca como movimientos. Utiliza **Hoja y fila de cabeceras** si el libro tiene varias hojas o texto introductorio. Introduce el número real de Excel, incluidas las filas vacías: una cabecera en la fila 9 es **9**, no su posición entre las filas no vacías. En CSV se usa la línea original donde comienza cada registro, también si contiene saltos de línea entre comillas. Las incidencias usan esas mismas referencias. **CSV de ejemplo** descarga una pequeña plantilla ficticia: sustituye sus filas, no importes los ejemplos como historial propio.
2. **Dales sentido.** Elige los formatos exactos de fechas y números y asigna cada tipo de operación. Los valores desconocidos no se importan como «Otros» sin avisar: elige un significado o exclúyelos expresamente. Los archivos de efectivo pueden usar un importe con signo o columnas separadas de entradas/salidas positivas. Esos modos crean ingresos/reintegros, no compras ni ventas de valores. Selecciona la columna de moneda, si existe, y confirma la interpretación. Se admiten EUR y USD; otras divisas se rechazan. Los importes USD se convierten a la base EUR con el cambio de cada fecha, conservando original, tasa y fecha. Si falta el cambio fiable, no se guarda ningún movimiento parcialmente convertido.
3. **Revisa e importa.** Contrasta la muestra interpretada con el original. Comprueba los recuentos, las coincidencias de identidad, el destino, el origen y un apodo estable de cuenta. Si un identificador o una huella guardada entra en conflicto con datos financieros distintos, la fila se marca como sospechosa. Las filas inválidas o no elegibles se excluyen siempre y se muestran como aviso, nunca como permiso de importación. En la confirmación final, las sospechosas se omiten solo con tu aprobación y continúa el resto seguro; no se sustituye ningún registro existente. La conciliación opcional tiene su propio apartado plegable y el informe guarda el recuento revisado.

**Atrás** conserva el formato dentro del asistente abierto. Volver a pasar por la interpretación requiere revisar las confirmaciones de seguridad y volver a leer el saldo de una celda. Cerrar requiere confirmación y descarta las elecciones de esta sesión, no el archivo original ni los formatos guardados. Recargar el navegador no restaura el archivo abierto. Si se interrumpió un guardado, revisa los movimientos antes de reintentar.

### Lee una celda de saldo opcional

En una importación universal `.xlsx`, despliega **Conciliar efectivo · opcional** en el último paso. Introduce una referencia como **C5** en **Celda del saldo en esta hoja** y pulsa **Leer celda del saldo**. Pertenece a la hoja seleccionada y usa las coordenadas originales de Excel, también por encima de las cabeceras. Se muestran hoja, celda e importe en la moneda detectada junto al campo **Efectivo esperado después de importar**, que puedes editar o borrar. El objetivo se expresa en la moneda del archivo; leer la celda no guarda movimientos ni crea un cierre.

Comprueba que sea el **efectivo actual del origen seleccionado en la moneda del archivo**, incluidos sus movimientos ya guardados, no el total de movimientos del archivo ni un saldo histórico por fila. El apodo de proveedor/cuenta no crea una cuenta de efectivo independiente. Antes de ajustar se mantienen la validación y confirmación de conciliación habituales, explicadas más abajo.

En una importación universal configurada, los movimientos inválidos y los totales al pie se excluyen automáticamente y puedes revisar su número de fila y motivo. La confirmación final indica hasta 30 exclusiones (y el recuento de las restantes), el efectivo esperado, la previsión del cierre calculado y los cierres que se sustituirán. Solo se importan los movimientos válidos: **cuadrar el saldo no recupera los movimientos excluidos ni garantiza un historial completo**. Deja vacío el efectivo esperado para importar sin conciliar. Los otros importadores específicos mantienen sus protecciones ante exclusiones.

El texto se interpreta con el formato numérico del paso 2. Se admiten cero y saldos negativos, con hasta dos decimales. Se rechazan con un aviso las celdas vacías, el texto etiquetado en otra moneda, las referencias inválidas y las fórmulas sin resultado guardado. No se calculan fórmulas; incluso un resultado guardado puede estar desactualizado, por lo que debes comprobarlo con el original. Una celda numérica no demuestra su moneda: revisa la columna de moneda y el cambio antes de confirmar. Cambiar hoja, interpretación u origen de destino borra el objetivo leído de una celda. La entrada manual sigue disponible para CSV y los demás importadores. Los formatos recuerdan la referencia de celda, **nunca su saldo**: lee y comprueba la celda del archivo nuevo cada vez. Leerla conserva los permisos de exclusión o apariciones idénticas ya aceptados para ese archivo.

### Revisa movimientos idénticos

Si varias filas válidas tienen los mismos datos, revisa el recuento de apariciones adicionales. Por defecto siguen considerándose duplicados. Marca **Son movimientos distintos: conservar todas las apariciones de este archivo** solo si representan movimientos reales diferentes. La elección se aplica a esta importación y no se guarda con el formato.

Con esa elección, reimportar el archivo completo en el mismo origen conserva las identidades por aparición sin añadir copias. La primera aparición mantiene la compatibilidad con importaciones anteriores; una carga completa confirmada puede recuperar apariciones adicionales omitidas antes. Los contadores no son IDs bancarios: los archivos parciales o solapados aún pueden ocultar otro pago idéntico. Conserva el original, prefiere extractos completos y no alteres fechas ni importes para eludir las comprobaciones.

### Reutiliza un formato la próxima vez

En el último paso, revisa la cuenta y los ajustes opcionales de efectivo, despliega **Guardar este formato para la próxima vez**, ponle nombre y pulsa **Guardar formato**. Se guardan la estructura y posición de cabeceras, las asociaciones de columnas, los formatos de fechas/números, las reglas de tipos, la elección de EUR, el apodo de cuenta, la referencia de celda y la convención bruto/neto. Se capturan los campos tal como están introducidos; no necesitas leer antes el saldo. Nunca se guardan filas de movimientos, importes de efectivo, cartera/origen de destino ni permisos para excluir filas o conservar apariciones idénticas.

- Un archivo posterior con las mismas cabeceras, orden y posición recibe automáticamente la configuración si coincide exactamente un formato guardado y una hoja. Un aviso identifica el formato aplicado; revisa el nuevo archivo antes de importar.
- Los nuevos formatos guardan la fila original de cabeceras. Los anteriores conservan la interpretación por filas no vacías por compatibilidad y muestran la fila real al encontrar una coincidencia.
- Si coinciden varios formatos u hojas, Brújula no adivina. Elige la hoja y un formato guardado en el primer paso. Las cabeceras cambiadas también pueden requerir ajustes manuales.
- La aplicación automática y la selección manual recuperan los mismos ajustes disponibles. Contrástalos con el archivo nuevo, especialmente EUR, el apodo y la convención bruto/neto. Los formatos anteriores siguen funcionando; vuelve a guardar el formato para añadir los nuevos ajustes.
- Acepta las exclusiones y apariciones idénticas por separado para cada archivo. Leer un saldo o actualizar la revisión mantiene esas elecciones; volver a pasar por la interpretación, cambiar hoja/cabeceras o aplicar otro formato requiere revisarlas de nuevo.
- Los formatos pertenecen a tu usuario en este navegador: no se sincronizan entre dispositivos ni se incluyen en las copias de cartera. Puedes guardar hasta 20; el mismo nombre sustituye ese formato. **Eliminar formatos guardados** borra los de este usuario en este navegador, tras confirmación.
- Los nombres de columnas, las etiquetas de tipos y el apodo de cuenta forman parte de la configuración. Usa un apodo neutro, sin datos bancarios ni personales, y no incluyas datos personales en nombres ni reglas de tipo.

**Alcance admitido:** CSV UTF-8 separado por comas, punto y coma o tabuladores, y libros `.xlsx`; hasta 20 MB, 50.000 filas no vacías y 128 columnas por hoja, con límites adicionales de descompresión de Excel. Convierte los `.xls` genéricos a `.xlsx` o CSV UTF-8 antes de cargarlos. Las fechas numéricas de Excel admiten los calendarios 1900/1904. No se ejecutan fórmulas: comprueba sus valores guardados en el libro original.

Los importadores bancarios comprueban primero la cabecera de su formato; sus límites y validaciones específicos se aplican tras reconocerlo. Los libros `.xlsx` no reconocidos continúan por la importación universal y sus propios límites.

La importación universal admite importes en EUR y USD. Las compras/ventas necesitan unidades e importe, o unidades y precio para calcularlo. El asistente asocia los campos indicados, no impuestos, acciones corporativas ni IDs específicos de cualquier bróker. Confirma las apariciones idénticas tras revisar su significado; los archivos parciales mantienen la ambigüedad de identidad. No se garantiza interpretar automáticamente cualquier hoja de cálculo.

## Extractos de ING · XLS binario

Selecciona el `.xls` original de ING; renombrar otro formato no lo convierte. Brújula reconoce una sola hoja de movimientos tras sus filas introductorias, con **F. VALOR, CATEGORÍA, SUBCATEGORÍA, DESCRIPCIÓN, COMENTARIO, IMPORTE (€) y SALDO (€)**. También admite unidades EUR explícitas. El límite es de 20 MB, 50.000 filas físicas y 32 columnas; se rechazan filas inválidas, otras divisas y varias hojas.

- **Fecha valor, no de operación.** Conserva las columnas originales F. VALOR e IMPORTE. La vista previa muestra fecha, descripción, importe y saldo acumulado.
- **Solo movimientos de efectivo.** Los importes positivos son ingresos; los negativos, reintegros. Los pagos no se convierten en compras de valores. Se proponen importes netos en EUR.
- **Tus clasificaciones siguen siendo tuyas.** Se usa la descripción como nombre, con el límite indicado arriba; las categorías y comentarios bancarios no crean etiquetas ni reglas automáticas.
- **Sin inventar un cierre.** El saldo por fila ayuda a comparar movimientos, pero no declara el efectivo global. El objetivo queda vacío; indícalo solo si puedes comprobar el total actual del origen seleccionado, siguiendo la conciliación común explicada abajo.
- **Reimporta con coherencia.** Las coincidencias usan fecha, descripción normalizada, importe firmado, saldo y número de apariciones. Cambiar una categoría o comentario bancario no crea otro movimiento. Las filas idénticas se conservan por separado; un archivo parcial o solapado aún puede omitir una aparición distinta. Reutiliza el mismo alias y prefiere el extracto completo.

El lector XLS es gratuito, funciona localmente y solo se descarga al abrir un XLS binario. Analizar el archivo no requiere credenciales ni subirlo al banco o a un servicio externo. El guardado utiliza tu cartera local. El formulario enlaza la licencia del lector.

## Extractos de Banco Santander · XLSX

Selecciona el `.xlsx` original de exportación de la cuenta; cambiar la extensión de otro archivo no lo convierte. Brújula busca en la primera hoja una única fila con **Fecha operación, Fecha valor, Concepto, Importe, Saldo y Divisa**, aunque haya filas introductorias. El extracto debe tener una sola hoja, hasta 50.000 filas físicas y 32 columnas, y no superar 20 MB.

- **Solo efectivo en EUR.** La divisa debe ser EUR. Los importes positivos son ingresos y los negativos, reintegros; no se crean compras ni ventas de valores.
- **Valores con símbolo de euro.** Las celdas de importe y saldo pueden incluir `€` al final.
- **Fecha de operación.** Se usa para fechar el movimiento; la fecha valor también se conserva para reconocer reimportaciones.
- **El saldo por fila no es un cierre de cartera.** Se usa para identificar filas; el efectivo esperado queda vacío hasta que lo compruebes e indiques.
- **Sin ID de operación.** Las coincidencias se calculan con fechas, concepto, importe firmado, saldo, divisa y número de apariciones. Reutiliza el mismo alias de cuenta y prefiere el extracto completo: un archivo parcial solapado puede omitir una aparición distinta.

El archivo se analiza localmente en el navegador. La importación conserva el concepto como nombre del movimiento y usa la conciliación de efectivo común descrita abajo.

## Extractos de BBVA · XLSX

Selecciona el informe original `.xlsx`. Brújula reconoce la estructura **Informe BBVA** después de las filas de título y fecha de generación, incluidas sus dos columnas **Divisa**. El libro debe tener una hoja, hasta 50.000 filas físicas y 32 columnas, y no superar 20 MB.

- **Solo efectivo en EUR.** Ambas columnas de divisa deben indicar EUR. Los importes positivos son ingresos; los negativos, reintegros. No se convierten en compras o ventas de valores.
- **Fecha de operación.** **Fecha** fecha el movimiento; **Fecha valor** se conserva para reconocer reimportaciones.
- **Descripción y notas.** **Concepto** se usa como nombre; **Movimiento** y **Observaciones** se guardan en la nota del movimiento.
- **El saldo acumulado no es un cierre.** **Disponible** ayuda a reconocer reimportaciones, pero no inicializa el efectivo esperado ni crea un saldo de cartera.
- **Sin ID de operación.** Las coincidencias usan ambas fechas, concepto, movimiento, importe firmado, disponible y divisas. Las filas idénticas se conservan según su número de apariciones. Reutiliza el mismo alias de cuenta y prefiere el informe completo.

El informe se procesa localmente en el navegador. El efectivo esperado queda vacío hasta que compruebes e indiques el total actual del origen contable seleccionado.

## Duplicados y archivos incompletos

La reimportación utiliza las identidades disponibles y comparaciones conservadoras. Los extractos sin identificadores estables pueden ser ambiguos, sobre todo si solo se solapan parcialmente. Prefiere el extracto original completo; no cambies la referencia para eludir avisos.

Las coincidencias se limitan a la cartera, origen contable, proveedor y referencia de cuenta; no identifican una misma operación entre fuentes diferentes. Todos los proveedores aplican la misma revisión previa: una identidad coincidente con datos financieros contradictorios queda marcada como sospechosa, se muestra para revisión y se omite solo tras tu confirmación mientras se importa el resto seguro. Los registros existentes no se sustituyen y el resultado queda en **Mensajes**. Las notas no forman parte de la comparación y se conservan. El formato EUR anterior, sin metadatos de moneda, sigue siendo compatible cuando coinciden todos los campos canónicos; USD o una diferencia real de importe/cambio nunca se considera equivalente. Corrige los movimientos afectados y vuelve a importarlos después.

En ING, Openbank, Santander y BBVA, si una fila tiene fecha, concepto, tipo e importe coincidentes con un movimiento guardado de la misma cuenta, pero una huella distinta, Brújula pide revisarla antes de guardar. Puede ocurrir, por ejemplo, si Santander o BBVA modifica la fecha valor o el saldo de una operación ya exportada. Marca únicamente las filas que quieras incorporar; las demás se omiten, sin modificar los movimientos ni etiquetas existentes. Las identidades exactamente coincidentes siguen omitiéndose automáticamente: un extracto parcial puede ocultar una operación realmente distinta. Si hay más de 500 posibles coincidencias, divide el extracto para revisarlas. Si omites alguna, no se puede conciliar el efectivo esperado en esa carga; revisa el extracto o deja el objetivo vacío. Las apariciones adicionales de filas bancarias idénticas también requieren revisar que sean movimientos reales antes de continuar.

## Conciliar el efectivo esperado · opcional

Todos los proveedores y la importación de copias ofrecen la misma sección de efectivo.

![Campo opcional de efectivo esperado y selector de importes brutos o netos, con un objetivo ficticio de 70 EUR](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/import-cash-en.png)

*Formulario común de importación, mostrado en inglés con datos ficticios. Indicar un objetivo no certifica el saldo histórico del documento.*

1. **Comprueba el alcance.** Indica el efectivo actual en la moneda del archivo para el origen contable seleccionado, incluidos los movimientos ya guardados en esa divisa hasta hoy. Sin orígenes separados, corresponde al efectivo de la cartera en esa moneda. El alias de proveedor/cuenta identifica las importaciones; no crea un registro de efectivo independiente.
2. **Introduce o revisa el objetivo.** Un saldo documental compatible en EUR, como la cabecera de Openbank, inicializa el campo. Sin ese dato, o si está en otra divisa, queda vacío. Comprueba su fecha y cobertura; después corrígelo o bórralo. No se usa el saldo acumulado de una fila. Vacío omite la conciliación; **cero es un objetivo válido**.
3. **Elige importes brutos o netos.** Con brutos se restan aparte comisiones e impuestos; con netos se consideran incluidos. También afecta al coste de compra y los resultados. Sigue la convención del documento, no una suposición.
4. **Revisa y confirma.** Brújula enumera los cierres activos de ese origen y moneda desde la fecha más antigua importada. En una importación universal configurada, esa misma confirmación incluye las exclusiones aceptadas y la previsión del cierre calculado, sin contar dos veces las identidades existentes. Los avisos de solapamiento con saldos de posiciones también se reúnen en esa confirmación. Continuar anula los cierres revisados y guarda el sustituto calculado; cancelar no cambia los datos financieros. Se conservan los otros orígenes, los saldos de otras divisas y los cierres anteriores.

### Por qué el cierre puede diferir del objetivo

La fecha de cierre es el **día más antiguo importado en esa cuenta/divisa**, incluidas las filas duplicadas. El cierre incluye ese día completo y la actividad anterior; solo se suman los flujos nominales posteriores de la misma moneda, guardados y deduplicados, hasta hoy.

**Cierre calculado = efectivo esperado − flujos posteriores.**

Por ejemplo, con un objetivo de 69,10 EUR y una retirada posterior de 30,90 EUR, el cierre del primer día será 100,00 EUR. Aplicar esa retirada posterior permite llegar a 69,10 EUR sin contar dos veces la actividad del primer día.

En efectivo USD, el objetivo y los flujos posteriores permanecen en USD aunque sus tipos de cambio sean distintos. Solo el cierre calculado se convierte a la contabilidad EUR en su fecha, conservando el importe original USD. Un cierre extranjero no nulo necesita FX fiable y fechado; un cero conocido no. La comprobación final compara el efectivo nominal de la moneda seleccionada, no los totales históricos EUR. Un archivo con varias monedas no admite este único objetivo opcional: importa sin conciliación y confirma cada divisa de efectivo por separado.

También funciona en carteras con datos previos. Es una conciliación calculada, no un saldo histórico certificado por el banco. La importación universal configurada permite exclusiones aceptadas expresamente con el aviso anterior; los otros importadores siguen bloqueando las filas inválidas u omitidas. Los flujos posteriores desconocidos, las fechas importadas inválidas o futuras y las sustituciones inseguras de cierres siguen impidiendo conciliar. El cierre se recalcula con los movimientos guardados y deduplicados y se comprueba que el efectivo final coincide con el objetivo. No edites la cuenta durante la revisión y el guardado.

## Si falla la comprobación del efectivo

Los movimientos pueden haberse guardado aunque falle el cierre; perder la respuesta también puede dejar su estado incierto. Lee el aviso, recarga el efectivo y revisa el registro de saldos antes de continuar. Reimportar el mismo archivo con la misma identidad omite duplicados y solicita una nueva confirmación de conciliación. No borres movimientos válidos ni cambies la referencia para reintentar.

## Registra una compra o venta manual

En el formulario completo **Añadir movimiento**, introduce fecha, origen de cuenta cuando esté disponible, unidades y precio por unidad en EUR. Deja vacío **Importe total**: para una compra o venta con convención bruta de la cuenta, un botón de destellos propone unidades × precio, redondeado a céntimos. Dale el foco o pasa el cursor para consultar el cálculo y actívalo para completar el borrador.

El importe excluye comisiones e impuestos; contrástalo con el extracto y registra los gastos correspondientes por separado. No se propone para otros tipos de movimiento ni para una cuenta con convención neta en esa fecha. Nunca se sustituyen importes introducidos. Son cálculos locales, no estimaciones de IA ni cotizaciones, y aplicarlos no guarda el movimiento. La edición histórica mantiene la introducción manual del importe.

## Después de importar

Comprueba los recuentos y la actividad de la cuenta. Si indicaste efectivo esperado, busca **Efectivo esperado comprobado**: el historial guardado y deduplicado debe alcanzar el objetivo al céntimo. Revisa el cierre calculado y los registros anulados en el historial de efectivo. Aplica etiquetas privadas y conserva el informe. Si el origen ya tiene un cierre activo y el historial ya alcanza tu efectivo esperado, Brújula no crea un cierre nuevo ni anula ninguno; el informe indica que el efectivo ya cuadraba. Una corrección no justifica borrar registros originales ajenos al problema.

En **Movimientos**, los registros nuevos confirmados muestran **Nuevo** durante siete días desde su importación. Sus filas responden al ratón y al foco del teclado como los demás movimientos. Usa la × junto a la marca para retirarla antes; el movimiento y sus etiquetas se conservan. Las marcas son privadas de tu usuario y cartera, permanecen al recargar y solo se guardan en este navegador: no se sincronizan ni se incluyen en copias. No se marcan duplicados, reparaciones ni adopciones de origen antiguo. En carteras enlazadas, consulta las marcas en la cartera donde importaste.

Elige **Estado de importación → Solo nuevos** junto al filtro de etiquetas para encontrar los registros marcados. Esta opción se combina con la búsqueda y los filtros de fecha, tipo, activo y etiquetas: ajusta el periodo si una importación contiene movimientos antiguos.

En pantallas estrechas, los filtros y las herramientas para etiquetar varios movimientos se colocan uno debajo de otro.


## Recorre el historial por fecha

En listas de al menos 12 movimientos con fechas distintas, **Movimientos** muestra una línea fina a la derecha, sin quitar anchura a los registros. Su altura acompaña al listado visible sin invadir la cabecera. Las referencias temporales se espacian según la altura disponible.

1. **Acerca el puntero a la propia línea**. Las referencias aparecen sobre una onda translúcida y la fecha bajo el cursor se muestra como un tooltip. Se desvanecen al apartarte: no cambian los registros ni bloquean los botones o las explicaciones que cubren.
2. **Pulsa o arrastra sobre la línea** con el ratón o el dedo para navegar. Las fechas más recientes están arriba. Los días, meses o años de la onda son informativos, no botones.
3. **Elige una fecha precisa** con el icono del calendario que aparece en el extremo inferior de la línea al activarla y pulsa **Ir**. Solo se buscan los movimientos de los filtros activos. Si no hay registros ese día, se muestra la fecha disponible más cercana; en un empate, la más reciente.
4. **Continúa leyendo** hacia abajo con el desplazamiento habitual o **Cargar más**. Tras un salto lejano, **Ver movimientos más recientes** permite volver al bloque anterior. El contador indica qué tramo del resultado se está mostrando.

También puedes enfocar el indicador y usar las flechas, **Inicio** y **Fin**. Los saltos muestran bloques de 40 movimientos sin dibujar todo el historial previo. No aplican filtros nuevos, no cambian selecciones ni importes y respetan la preferencia del dispositivo de reducir animaciones. Las distancias del navegador representan posiciones entre fechas con registros, no días vacíos.

**Relacionado:** [Carteras y orígenes](Carteras) · [Etiquetas](Etiquetas) · [Ayuda](Ayuda)
