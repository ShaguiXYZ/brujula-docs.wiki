# Primeros pasos

[Inicio](Inicio) · [English](Getting-started) · **Español**

## 1. Distingue tu modalidad

| Uso local | Uso alojado |
| --- | --- |
| Los registros se guardan en una base de datos de tu dispositivo. No hay una sesión de Google que proteja el acceso local. | Inicia sesión con Google. La autorización de la aplicación y la pertenencia a cada cartera determinan lo que puedes abrir. |

Iniciar sesión no traslada automáticamente los datos locales al almacenamiento alojado.

## Usa la aplicación local para Windows

Elige esta opción si quieres mantener los datos de la cartera en tu dispositivo en vez de utilizar el servicio alojado.

1. Descarga la [aplicación local para Windows de 64 bits](https://shagui-finance.web.app/local-updates/brujula-windows-x64.zip) y extrae el ZIP.
2. Ejecuta `Install-Brujula.cmd`; no se requieren permisos de administrador.
3. Si usabas Brújula desde Visual Studio Code, introduce la ruta completa a su archivo `data\brujula.sqlite` cuando se solicite. El instalador lo verifica y lo copia; no modifica ni elimina el original.
4. Abre Brújula desde el menú Inicio de Windows.

La aplicación instalada guarda la base de datos en `%LOCALAPPDATA%\Brujula\data\brujula.sqlite`, separada de los archivos que se actualizan. No sincroniza con la web alojada, que sigue funcionando de forma independiente. Solo comprueba actualizaciones de producción; pregunta antes de descargarlas y respalda la base de datos antes de cambiar de versión. Se necesita Internet para comprobar y descargar actualizaciones. Los datos de la cartera permanecen en el dispositivo; los símbolos consultados pueden enviarse al proveedor de cotizaciones seleccionado.

### Actualiza mientras Brújula está abierta

Cuando haya una actualización de producción, un aviso ofrece **Actualizar** o **Más tarde**. Antes de actualizar, guarda los cambios pendientes en **todas las pestañas abiertas de Brújula**. La descarga se verifica mientras funciona la aplicación; después el servicio se reinicia brevemente y se recarga la pestaña que inició la actualización. Las demás pestañas pueden ofrecer la recarga al detectar la nueva página. Mantén abierta la ventana del servicio y revísala si falla la actualización; la versión anterior y la copia se restauran cuando es posible.

Si tu instalación es anterior a esta función, primero reinicia Brújula y acepta la actualización en su ventana de inicio habitual cuando esta función llegue a producción. Las siguientes actualizaciones podrán iniciarse desde la aplicación.

## 2. Inicia sesión cuando sea necesario

1. Abre tu dirección de Brújula.
2. Elige inglés o español.
3. Pulsa **Continuar con Google**.
4. Si no tienes acceso, utiliza la solicitud que ofrece la pantalla.
5. Tras su aprobación, utiliza el control de comprobación/reintento disponible o inicia sesión de nuevo.

La aprobación concede autorización; no significa que se haya enviado una invitación por correo. Tampoco comparte automáticamente la cartera de otra persona.

![Pantalla de acceso de Brújula con enlace a la guía pública](https://raw.githubusercontent.com/ShaguiXYZ/brujula-docs/main/assets/login-en.png)

*Apariencia del acceso alojado, sin identidad real. Captura en inglés; la pantalla también está disponible en español.*

## 3. Selecciona la cartera correcta

Comprueba la cartera activa antes de importar o editar. Una cartera creada correctamente queda seleccionada automáticamente. Empieza con un extracto pequeño y completo y revisa la vista previa.

**Después:** [Importar tus primeros registros](Importaciones) · [Privacidad y copias](Privacidad-y-copias)
