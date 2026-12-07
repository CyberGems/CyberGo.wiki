[English](FAQ) · **Español**

# Preguntas frecuentes

## ¿Es realmente gratuito CyberGo?

Sí. CyberGo es software gratuito y de código abierto bajo la licencia GPL-3.0-only, incluido para uso comercial. No hay anuncios, no hay SDK de analítica y no hay niveles de pago.

## ¿Necesita CyberGo una cuenta?

No. No hay cuenta, no hay sincronización en la nube y no hay un panel web. Todo se ejecuta en tu máquina.

## ¿Se envían mis datos a algún sitio?

No. Tu agenda se almacena en una base de datos SQLite local gestionada por SQL.js, en la carpeta de datos de tu usuario. CyberGo no envía los datos de tu agenda a un servidor.

Consulta la lista pública de versiones de GitHub 20 segundos después del arranque y luego cada seis horas para mostrar información de actualizaciones. Esa petición no incluye datos de tu agenda, pero GitHub ve tu dirección IP.

Los archivos se descargan solo cuando eliges Actualizar ahora. Abrir un enlace en la app usa tu navegador y es una acción tuya. La lista completa está en PRIVACY.es.md.

## ¿Qué idiomas admite la interfaz?

Toda la interfaz está en inglés, español, alemán, francés, italiano y portugués (Brasil), incluida la ventana de recordatorios, el cajón de configuración, el menú de la bandeja y los menús contextuales de los campos editables. Eliges el idioma en **Ajustes**.

Agregado rápido lee frases en lenguaje natural en los seis idiomas, así que la fecha, la hora y la repetición funcionan con el idioma que elijas en **Ajustes**.

## ¿Qué opciones de recurrencia se admiten?

Diaria, semanal, mensual y anual. El campo de intervalo define cuántos periodos pasan entre repeticiones. Las repeticiones mensuales pueden mantener un día fijo del mes, y una fecha hasta opcional detiene la repetición.

## ¿Qué ocurre si el archivo de base de datos local se daña?

La aplicación sigue arrancando. CyberGo restaura la copia de seguridad utilizable más reciente, y un aviso en la parte superior del área de trabajo te dice qué tuvo que hacer la recuperación. CyberGo intenta conservar el archivo dañado junto a la base de datos antes de recuperarse. Si no puede leerlo ni copiarlo, inicia una agenda vacía y lo indica en el aviso. Si no se puede usar ninguna copia, se inicia una agenda nueva en su lugar.

La base de datos local también registra su propia versión, así que una actualización futura puede añadir campos sin romper una instalación existente.

## ¿Qué ocurre si descarto un elemento repetitivo?

Avanza a su próxima ocurrencia en lugar de completarse. Solo se elimina de la lista de pendientes un elemento repetitivo que no tiene más ocurrencias.

## ¿Puedo usar CyberGo solo con el teclado?

Sí. La tabla de elementos, la paleta de comandos y la ventana de recordatorios se pueden usar por completo con el teclado. La paleta de comandos, abierta con `Ctrl+K`, es la forma más rápida de llegar a cualquier acción.

## La ventana de recordatorios aparece en el monitor equivocado, ¿cómo lo arreglo?

Ve a **Ajustes**, luego **Avisos**, y elige un monitor específico o selecciona el monitor activo para que siga a la pantalla en la que trabajas. La ventana principal también recuerda su tamaño y posición y los restaura en el último monitor disponible.

## ¿Puedo importar mi calendario existente?

Sí. **Ajustes**, luego **Backup y datos**, exporta tu agenda a CSV e importa tanto CSV como ICS. Las importaciones validan el archivo e informan de lo que se leyó, así un archivo con formato incorrecto no corrompe tu agenda en silencio.

## ¿Cómo hago una copia de seguridad de mis datos?

**Ajustes**, luego **Backup y datos**, ofrece una copia automática según una programación, un botón manual **Hacer copia ahora** y una acción de restauración para cualquier copia que tengas. Las copias son archivos normales en tu propio disco. Consulta [Copias de seguridad](Backup-es) para el comportamiento de cada opción.

## ¿Qué ocurre si olvido mi contraseña o PIN?

Al definir un secreto se genera un código de recuperación, y te permite volver a entrar. Solo se muestra una vez, así que guárdalo en un lugar seguro. Si pierdes ambos, la única opción restante es restaurar desde una copia de seguridad.

## ¿El registro de accesos anota lo que hago dentro de la aplicación?

No. Solo registra los intentos de desbloqueo, tanto los fallidos como los con éxito. Puedes desactivarlo y borrarlo cuando quieras.

## ¿Está firmado el instalador?

Todavía no. Windows SmartScreen puede mostrar un aviso porque el archivo no tiene reputación de firma de código. Puedes inspeccionar el código fuente, comparar el valor SHA-256 publicado o compilar tú mismo el instalador.

## ¿Es esta una versión estable?

No, CyberGo se encuentra actualmente en alfa. Las funciones y los formatos de datos pueden cambiar, así que mantén una copia reciente antes de importar o actualizar.
