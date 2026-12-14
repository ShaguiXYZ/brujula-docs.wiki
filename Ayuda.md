# Ayuda y preguntas frecuentes

[Inicio](Inicio) · [English](Help) · **Español**

## Aprobaron mi acceso, pero no puedo entrar

Utiliza el control de comprobación/reintento o inicia sesión con la cuenta de Google autorizada. Aprobar el acceso no significa enviar un correo de invitación ni compartir automáticamente una cartera existente.

## Dónde está Administración

Abre **Preferencias → Administración**. La pestaña solo está disponible en modo alojado para administradores activos de la aplicación, incluso si no tienen cartera. No aparece en modo local ni para usuarios normales o desactivados; ser propietario de una cartera no concede acceso de administrador.

Las invitaciones, autorizaciones de acceso y permisos de usuario conservan su funcionamiento. Administración no comparte carteras ni concede acceso a los datos privados de otras personas.

## La cartera combinada no refleja cambios en una original

Es lo esperado: las combinaciones son instantáneas. Importa los registros posteriores en el origen correcto de la cartera combinada. Consulta [Carteras](Carteras) antes de añadir otro origen.

## No veo las etiquetas de otro miembro

Las etiquetas son privadas por usuario. Compartir registros financieros no hace visibles las etiquetas personales.

## Las cifras son parciales o no están disponibles

Lee su explicación antes de interpretar el total. Comprueba costes ausentes, dirección del efectivo, fechas/monedas de las cotizaciones y cobertura de importación. Lo desconocido no equivale a cero.

Los avisos importantes en la pantalla utilizan un recuadro coherente. Lee el mensaje y las acciones sugeridas: el texto, no solo el color, explica si la información es parcial, una operación está en curso o un error requiere atención.

Los avisos flotantes usan un fondo ligeramente translúcido cuando es compatible; mantienen un fondo sólido si se solicita reducir la transparencia. Los mensajes con el mismo texto y presentación se muestran una sola vez mientras permanecen visibles. Los mensajes de éxito repetidos indican cuántas veces se confirmó la acción. Los mensajes diferentes y los avisos con acciones distintas siguen apareciendo por separado; un mensaje puede volver a aparecer después de cerrarlo o de que caduque.

Las confirmaciones de éxito desaparecen después de unos segundos. Las indicaciones breves, como seleccionar una cartera fuente o una restricción de solo lectura, también desaparecen y pueden cerrarse antes; su temporizador se pausa al situar el puntero encima o enfocar el botón de cierre. Los errores, las operaciones incompletas y otras advertencias importantes permanecen hasta que se cierran, para dar tiempo a actuar.

En escritorio, los avisos flotantes acompañan al menú lateral al plegarlo o desplegarlo, manteniendo una separación clara durante el mismo movimiento suave. Las pantallas estrechas conservan su posición compacta y la preferencia de movimiento reducido del sistema también se aplica a este desplazamiento.

Los recordatorios flotantes opcionales ofrecen una acción discreta **No volver a mostrar** en un pie separado, debajo de los botones principales: la invitación a Google Drive, los recordatorios de reconexión/desbloqueo y los de comprobación de actualizaciones no disponible. Ocultar un recordatorio de Drive no oculta conflictos ni errores de sincronización; el indicador de cuenta y las preferencias siguen mostrando su estado. **Ahora no** descarta la invitación hasta que recargues.

Los avisos de nuevas versiones ofrecen **No recordar esta versión**, de modo que una versión posterior pueda anunciarse. Los resultados temporales de operaciones, las explicaciones de acciones bloqueadas, los conflictos/errores de sincronización y el progreso de actualización/reinicio no permiten ocultarse permanentemente.

Las decisiones afectan a tu usuario en este navegador; no se sincronizan ni se incluyen en las copias. Para recuperar los recordatorios, elige **Preferencias → General → Restablecer mensajes** y recarga para reiniciar también los aplazamientos de sesión. Puedes seguir conectando Drive o comprobando su estado desde Preferencias.

## El texto de búsqueda aparece antes de cambiar los resultados

Los filtros de texto permiten escribir de inmediato y actualizan los resultados tras una pausa breve, para no reconstruir la lista con cada pulsación. Pulsa **Intro** o vacía el campo para omitir esa pausa; la interfaz conserva una oportunidad de mostrar el procesamiento antes de aplicar el filtro.

El campo de búsqueda muestra actividad local mientras su filtro está pendiente, sin desplazar los controles cercanos. Puedes seguir escribiendo para sustituir la consulta pendiente. Cerrar un diálogo o cambiar el contexto de trabajo cancela las tareas obsoletas; la composición de texto termina antes de buscar.

Seleccionar un elemento o cambiar un filtro no textual sigue siendo inmediato. Las búsquedas en proveedores de mercado conservan su acción explícita: escribir no añade peticiones remotas automáticas.

Cuando la navegación tarda, una luz recorre el contorno del botón del menú que la inicia, también con el lateral plegado. Se conservan el texto, el contador, las dimensiones y el nombre accesible; no se abre otro popup.

## Analizar el rendimiento localmente

Un analizador oculto y opcional permite investigar pantallas lentas sin añadir retardos artificiales.

1. Pulsa **cinco veces seguidas y rápidamente el logotipo Brújula del menú lateral**, o utiliza **Alt+Mayús+P**.
2. Déjalo activo y recarga para medir las operaciones del arranque. Utiliza la aplicación para recoger tiempos de renderizado y peticiones.
3. Minimízalo para conservar un indicador compacto del último renderizado, o elige **Reiniciar muestras** para empezar una nueva ventana de medición.
4. Ciérralo, repite el atajo o los cinco toques para detener la captura y borrar las muestras. Escape también lo cierra si el foco está dentro del panel.

El panel translúcido conserva hasta 120 muestras en memoria y muestra las 12 más lentas. Solo retiene categorías técnicas y tiempos: no guarda URL, identificadores de cartera, cifras financieras ni cuerpos de peticiones. No envía ni incluye las medidas en copias. Únicamente la preferencia de activación sobrevive a las recargas en la misma pestaña; las muestras empiezan de nuevo. Cerrado el panel, no funcionan observadores, temporizadores de muestreo ni capturas del analizador.

**Interpreta las cifras con cautela:** la carga del documento no incluye los datos asíncronos de la cartera; las peticiones se miden hasta Response, antes de leer el JSON; el renderizado no incluye la disposición ni el pintado posteriores. Las peticiones alojadas de Firebase aparecen como recursos de red genéricos, no como operaciones de cartera identificadas. La compatibilidad del navegador, la caché, la ralentización de pestañas ocultas y el pequeño coste de medir afectan al resultado. Las tareas de más de 50 ms indican trabajo del hilo principal, no necesariamente de un widget concreto; es una ayuda diagnóstica, no una puntuación completa de carga.

## ¿Qué se conserva al recargar?

En la misma pestaña del navegador, Brújula recupera filtros, pestañas seleccionadas y secciones desplegadas para el mismo usuario y cartera. También restaura los borradores sin terminar de movimientos manuales y ediciones; guardar o cancelar los elimina. No recupera archivos importados, credenciales ni casillas de selección de movimientos. Los selectores de fechas muestran por defecto **En lo que va de año** (desde el 1 de enero hasta hoy), salvo que se restaure una elección guardada. En la vista completa de Movimientos, las fechas predeterminadas aparecen bajo los controles de búsqueda; las demás selecciones se muestran entre los filtros activos. Elige **Todo el historial** para incluir registros anteriores; a principios de año puede resultar más útil un periodo más largo.

Cuando Brújula detecta un formulario sin terminar, una importación pendiente o una operación compatible en curso, el navegador puede avisar antes de recargar o salir. Elige permanecer en la página y guarda o termina la operación. El navegador decide el texto y puede no mostrar el aviso, especialmente en móviles o ante un cierre brusco; el aviso no guarda los cambios. No se detectan todas las selecciones temporales de pantalla, así que guarda el trabajo importante antes de salir.

## La lista de movimientos no cabe en la pantalla

En pantallas amplias, la lista conserva sus columnas y permite que los detalles largos del activo se ajusten dentro de la fila. En pantallas estrechas, cada movimiento se reorganiza como una tarjeta compacta para leer el importe, la fecha y el tipo sin desplazamiento horizontal.

Al cambiar de página en una lista paginada, Brújula vuelve al inicio de sus resultados y sitúa el foco allí, indicando la página actual. Las listas que ofrecen **Cargar más** añaden elementos sin volver al principio.

## Una operación ha fallado

En **Mensajes**, los recuentos por tipo corresponden al estado de lectura seleccionado y solo incluyen los registros cargados. Si falla una fuente, la bandeja avisa de que puede estar incompleta; utiliza el reintento correspondiente en lugar de suponer que está vacía.

1. Lee el error y cualquier aviso sobre progreso guardado.
2. Conserva el borrador y los archivos originales.
3. Utiliza el reintento específico cuando se ofrezca.
4. Si el aviso dice que los datos ya se guardaron, recarga y revisa en lugar de repetir una creación o combinación.
5. Al contactar con un administrador, indica pantalla, acción, hora aproximada y resultado esperado, sin datos financieros ni identidades. Utiliza el diagnóstico saneado ofrecido cuando exista.

Nunca envíes contraseñas, extractos originales ni copias en un informe público. No presupongas que el reporte automático capturó todos los fallos.

### Elige qué copiar de un aviso de error

En **Mensajes → Errores de la aplicación**, cada aviso ofrece **Copiar resumen seguro** para una primera consulta. Solo contiene la categoría del evento, la clase de error, la pantalla y la hora, además de categorías acotadas de importación cuando corresponda.

Los nuevos avisos guardados localmente también pueden ofrecer **Diagnóstico técnico local**, cerrado inicialmente. Ábrelo para revisar la versión, el identificador de compilación cuando esté disponible, la familia del navegador, el entorno, la sección de Preferencias cuando corresponda y las posiciones disponibles en el código generado de la aplicación. Hasta cinco clics, cambios o envíos de formulario genéricos de los dos minutos anteriores aportan contexto, no una prueba de la causa. No se registran valores de campos ni interacciones con contraseñas.

Elige **Copiar diagnóstico técnico** solo si quieres compartir ese contexto adicional. Se captura al producirse el fallo, no al leer o copiar el aviso, y permanece en este navegador; no se envía automáticamente a administradores ni se incluye en las copias financieras. Ninguna copia contiene el texto original del error, la traza completa, URLs, rutas locales, credenciales, datos financieros ni identidades.

Los avisos antiguos no pueden recuperar detalles ausentes. Las posiciones del código pueden no estar disponibles y se conservan el límite de 20 avisos locales y los límites de frecuencia existentes; el reporte automático no es un historial completo de actividad. El diagnóstico técnico puede ayudar a investigar sin pasos de reproducción, pero no garantiza identificar la causa.

## La captura de la guía no coincide con mi pantalla

Los ejemplos son ficticios. Las capturas pueden estar en inglés y la guía adelantarse a tu versión publicada. Sigue los controles y avisos que realmente muestre tu instalación.

**Continuar:** [Primeros pasos](Primeros-pasos) · [Privacidad y copias](Privacidad-y-copias)
