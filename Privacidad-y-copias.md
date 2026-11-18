# Privacidad y copias

[Inicio](Inicio) · [English](Privacy-and-backups) · **Español**

## Distingue qué se comparte

- La aplicación unificada guarda la base activa en el navegador de cada dispositivo. No la protege una cuenta de la aplicación ni se copia al servidor de Hosting.
- Google Drive contiene únicamente instantáneas cifradas que solicitas expresamente.
- La antigua aplicación de Windows conserva SQLite en `%LOCALAPPDATA%\Brujula\data`. Traslada sus datos con una exportación JSON; el modo navegador no restaura directamente las instantáneas SQLite antiguas de Drive.
- La dirección alojada anterior sigue disponible durante la migración y mantiene su almacenamiento Firestore autenticado.
- Las actualizaciones de la PWA utilizan el alojamiento estático. Los símbolos consultados pueden enviarse al proveedor de cotizaciones seleccionado; los movimientos de la cartera no se envían a proveedores de cotizaciones.
- Las etiquetas y asignaciones siguen privadas por usuario.
- Leer esta wiki pública no inicia sesión ni concede acceso a carteras.

No publiques extractos, identificadores de cuenta, capturas con identidades reales, credenciales ni copias de seguridad.

## Conserva dos tipos de copia

1. Exporta los datos admitidos de la cartera desde **Preferencias → Datos y copias**, incluidas las etiquetas de movimientos y los límites mensuales por etiqueta.
2. Exporta aparte las preferencias de finanzas personales desde su panel.
3. Guarda ambos archivos de forma segura, identificando cartera y fecha.
4. Antes de restaurar, revisa el alcance y los avisos: no presupongas que se incluyen todos los ajustes.

Las copias pueden contener información financiera sensible. Las excepciones de finanzas personales, privadas del navegador, requieren su archivo independiente. Las clases económicas de las etiquetas (versión 12) y los límites mensuales de gasto por etiqueta se incluyen en las copias compatibles de Brújula; no forman parte de ese archivo de excepciones.

La versión 10 de la copia JSON incluye los límites mensuales por etiqueta. Las copias versión 9 siguen siendo compatibles; sus límites heredados inicializan el mes actual y el siguiente. Las versiones anteriores no contienen límites mensuales por etiqueta. Las instantáneas cifradas de la aplicación unificada capturan la base IndexedDB completa, incluidos los vínculos entre carteras y los límites mensuales. Las instantáneas antiguas contienen SQLite y requieren la aplicación anterior.

Una exportación JSON de una cartera linkada contiene los registros visibles en esa vista, pero no conserva los vínculos con sus fuentes; al restaurarla no se recrea una cartera linkada. Usa una instantánea cifrada de Drive para conservar esas relaciones. Antes de depender de una recuperación entre dispositivos, restaura una instantánea en otro dispositivo local y comprueba que la cartera linkada y sus fuentes estén disponibles.

La restauración local de archivos de cartera admite hasta 10.000 cierres de efectivo y 10.000 regularizaciones por solicitud, con validación, comprobación de duplicados/conflictos y rollback de SQLite ante fallos. Estos límites no cambian las restricciones de escritura alojadas ni los límites del historial cifrado de Drive. Las asignaciones de etiquetas se recuperan por lotes de hasta 10.000 en local o 200 en alojado; sigue vigente el máximo de cinco etiquetas por movimiento. La recuperación puede quedar parcial entre tipos de datos o lotes: revisa todos los avisos antes de reintentar.

## Copia cifrada opcional en Google Drive

La base del navegador en el dispositivo actual sigue siendo la copia activa. Drive es un historial opcional de instantáneas manuales, no una sincronización automática ni un sustituto de otra copia de seguridad.

1. En la aplicación instalada o abierta en el navegador, entra en **Preferencias → Datos y copias**. Revisa los avisos de privacidad y coste; despliega **Privacidad, límites y restauración** para consultar los detalles. Elige una frase de cifrado única de al menos 12 caracteres, confírmala y acepta expresamente la carga.
2. Al abrir **Datos y copias** se carga el acceso de Google para que normalmente baste un clic. Google recibe tu dirección IP al cargarlo; no se inicia sesión ni se transmite la cartera hasta que pulses **Conectar y guardar primera copia**. Después, elige la cuenta donde guardar la copia. Brújula cifra cada instantánea en el dispositivo antes de subirla al espacio privado de datos de la aplicación en Drive. Google recibe el contenido cifrado y metadatos visibles de archivos/revisiones; Brújula nunca envía ni guarda la frase.
3. En otro dispositivo local, usa la misma cuenta de Google y la misma frase, y solicita la sincronización. Si las copias difieren, elige la local o una rama de Drive; cada rama muestra su fecha de creación y un ID corto. Brújula nunca las combina.
4. Solicita la sincronización manualmente cuando la necesites. Desconectar un dispositivo solo elimina su vínculo local; no borra el historial cifrado de Drive.
5. Para volver a una versión concreta, abre **Gestionar copias y versiones**. En un dispositivo aún no vinculado a Drive, primero confirma la frase de cifrado y acepta guardar copias cifradas; después, elige la cuenta de Google que contiene las copias. Esto autoriza la lectura del historial, pero no crea una copia. Las revisiones aparecen por fecha e ID corto; puedes restaurar incluso una versión histórica. La restauración sustituye la base activa del navegador, no combina datos, y conserva la anterior como recuperación. Una instantánea SQLite antigua debe migrarse mediante JSON en la aplicación anterior.
6. Desde el mismo gestor puedes eliminar una rama actual. Brújula elimina sus revisiones exclusivas y conserva las que comparten otras ramas. Si esa rama contiene todo el historial, confirmar puede borrar todas las copias remotas. La eliminación puede quedar parcial si Drive cambia o falla; cierra Brújula en los demás dispositivos y vuelve a autenticar el historial antes de continuar.

Al gestionar las copias, el estado indica si se está comprobando el acceso o el historial. Si no queda ninguna copia de Brújula en la cuenta seleccionada, lo indica en lugar de abrir el selector: la base local se conserva y puedes crear una copia nueva mediante la sincronización manual.

Con el menú lateral contraído, **Drive ✓** junto al usuario indica que Drive está vinculado a este dispositivo. El indicador no confirma que la autorización de Google siga activa.

En **Recordar la frase en esta pestaña**, puedes conservarla en `sessionStorage` para que siga disponible tras recargar la página. Normalmente se elimina al cerrar la pestaña, aunque algunos navegadores restauran sus sesiones. No se guarda en el servidor ni en `localStorage`, pero este almacenamiento no está cifrado y un script del mismo origen podría leerlo; desactívalo en equipos compartidos. Al desactivarlo se borra la frase de la sesión. Tras autorizar a Google, Brújula mantiene el token OAuth de corta duración solo en la memoria de la página y lo reutiliza hasta poco antes de que expire; lo elimina al desvincular. No se escribe en `localStorage` ni en `sessionStorage`, ni sobrevive a una recarga o al cierre de la página. La primera operación de cada sesión de página, o una posterior a la expiración, puede abrir la ventana de Google; cuando sea posible, Google reutiliza la sesión activa y el consentimiento anterior. Al vincular por primera vez o reconectar tras desvincular, podrás elegir una cuenta. La sección del usuario indica que existe un vínculo local, no un token OAuth permanente. Para cambiar de cuenta, usa **Desvincular cuenta de Google de este dispositivo** en los ajustes; se conservan la base local y las copias cifradas remotas.

Si Drive está vinculado y no hay una restauración pendiente, selecciona el enlace discreto **He olvidado la frase**, junto al campo de frase, en **Preferencias → Datos y copias**. Tras elegir y confirmar una frase nueva, aceptar el almacenamiento cifrado y reconocer la pérdida, Brújula te mostrará cuántas copias va a borrar. La operación elimina únicamente las revisiones cifradas de Brújula encontradas en los datos privados de la cuenta de Google seleccionada; no borra otros archivos de Drive ni la base SQLite local. Después, la base local se cifra y se carga con la frase nueva. Cierra Brújula en los demás dispositivos: también tendrán que conectarse otra vez con la frase nueva. Si Drive cambia durante el borrado o falla una solicitud, puede quedar una eliminación parcial; vuelve a ejecutar este reinicio y no uses la sincronización normal hasta completar la limpieza. Una restauración local pendiente debe resolverse antes de reiniciar. El historial sigue sujeto al límite de verificación de 256 revisiones.

Guarda la frase en un lugar seguro: Google no puede recuperarla. La copia usa el espacio de tu cuenta de Google. Google describe actualmente el uso estándar de Drive API como gratuito, pero en el futuro podrían cobrarse excesos; este proyecto no tiene una cuenta de facturación y Drive no ofrece un límite de gasto automático. No actives la facturación. Brújula no borra revisiones automáticamente; la verificación se detiene al superar 256 revisiones o 256 MiB cifrados.

Si eliges la copia local, Brújula guarda una revisión de resolución cifrada que reconoce todas las ramas actuales de Drive y mantiene intactos los datos locales. Si eliges una rama de Drive, restaura esa instantánea y conserva la base local anterior en las recuperaciones verificadas; las demás ramas remotas permanecen en el historial cifrado. El gestor también permite restaurar una versión histórica: Brújula crea una nueva revisión de resolución basada en el contenido elegido, sin borrar las versiones anteriores. Es una elección, no una combinación, y solo se aplica tras autenticar el historial completo y comprobar que no haya cambiado. Si la verificación falla o supera sus límites, la sincronización se detiene sin seleccionar ni reemplazar ninguna copia. El estado indica si no se pudo leer el listado, descargar o descifrar una revisión, o validar el historial. Si falla el descifrado, comprueba que todas las revisiones usen la misma frase; una revisión dañada o incompleta también podría ser la causa. La verificación no restaura ni elimina copias. Guarda una exportación independiente antes de resolver datos importantes.

## Límite importante de las combinaciones

Las copias compatibles conservan las cuentas financieras, pero no los recibos del historial de combinaciones. Tras restaurar, no añadas de nuevo fuentes restauradas/clonadas con identificadores distintos para eludir avisos. Las combinaciones antiguas/restauradas pueden bloquear ampliaciones sin historial fiable.

## Diagnósticos y páginas externas

Algunos fallos inesperados pueden generar un diagnóstico limitado para administradores, sin registros financieros ni mensajes originales del error. Su entrega depende de la modalidad y disponibilidad; no se garantiza capturar todos los fallos.

La guía se abre en otra pestaña de GitHub, que aplica su propia política de privacidad y puede registrar visitas. La aplicación no añade tus registros ni tu identidad a la URL.

**Relacionado:** [Carteras](Carteras) · [Ayuda](Ayuda)
