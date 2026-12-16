[English](Settings) · **Español**

# Configuración

Ajustes se abre como un cajón con una navegación por iconos a la izquierda y el contenido de la sección a la derecha. Hay cuatro secciones: **General**, **Avisos**, **Seguridad** y **Backup y datos**.

Los cambios se guardan en cuanto los confirmas, y el cajón muestra una breve confirmación de estado guardado para que sepas que el cambio se aplicó.

---

## Buscar ajustes

El cajón de configuración tiene un campo de búsqueda en la parte superior de la columna de navegación. Permanece visible mientras se desplazan las secciones, y recibe el foco al abrir Ajustes.

Escribe una palabra o parte de una palabra para filtrar todas las secciones en el sitio. La búsqueda no distingue mayúsculas ni acentos, y todas las palabras deben coincidir en el mismo ajuste.

- La búsqueda cubre las etiquetas de las opciones, las pistas, los textos de ayuda, los nombres de las opciones y los títulos de las secciones.
- Nunca busca valores actuales, rutas de archivo, secretos ni los datos de tu agenda.
- Solo pueden coincidir los controles disponibles en ese momento, así que los campos condicionales aparecen cuando su interruptor principal está activo.
- Los resultados conservan el orden original de las secciones, con un contador de resultados y un mensaje cuando no hay coincidencias.
- Los controles que coinciden siguen visibles y editables; al limpiar la búsqueda se restaura la vista completa.

Pulsa `Ctrl+F` para enfocar y seleccionar el campo de búsqueda desde cualquier parte de Ajustes. `Escape` limpia primero una consulta no vacía y mantiene Ajustes abierto; un segundo `Escape` cierra el cajón.

---

## General

| Opción | Descripción |
|---|---|
| **Idioma** | Inglés, español, alemán, francés, italiano o portugués (Brasil). Toda la interfaz, incluida la ventana de recordatorios, el menú de la bandeja y los menús contextuales, sigue esta elección |
| **Tema** | Tres temas: **CyberGo** (oscuro), **Gris** (un oscuro de menor contraste) y **Claro** |
| **Tinte de acento** | Cambia el color de acento sin editar el tema. Cada tinte está medido para el contraste; **Gris** conserva su neutro |
| **Iniciar con Windows** | Lanza CyberGo al iniciar sesión en Windows |
| **Iniciar minimizado** | Abre CyberGo en la bandeja en vez de la ventana cuando Windows lo inicia al iniciar sesión. Aparece cuando Iniciar con Windows está activo |
| **Avisos de actualización** | Controla los avisos automáticos. El mismo interruptor está en Acerca de; puedes buscar, descargar e instalar versiones manualmente aunque esté apagado |

---

## Avisos

### Sonido

| Opción | Descripción |
|---|---|
| **Sonido** | Enciende o apaga el sonido de la alerta; el interruptor señala **Activado** |
| **Elegir archivo** | Selecciona un archivo de audio personalizado (mp3, wav u ogg) que usar |
| **Usar el sonido de serie** | Vuelve a la campana integrada |
| **Probar** | Reproduce el sonido actual para que lo oigas antes de guardar |

### Pantalla y posición

| Opción | Descripción |
|---|---|
| **Monitor de avisos** | Elige en qué pantalla aparece la ventana de avisos, o el monitor activo |
| **Posición en el monitor** | Selecciona una de seis posiciones de pantalla dentro de esa pantalla |
| **Previsualizar** | Muestra la ventana de avisos con datos de ejemplo para comprobar la colocación |
| **Siempre encima** | Mantiene la ventana de avisos por encima de otras aplicaciones |

---

## Seguridad

### Bloqueo

| Opción | Descripción |
|---|---|
| **Nivel de bloqueo** | **Visible** muestra los recordatorios y su contenido mientras la aplicación está bloqueada. **Suave** deja pasar el recordatorio, con su sonido, pero no su contenido: la ventana de recordatorios muestra el bloqueo, para que el usuario pueda desbloquear desde allí. **Duro** bloquea todo hasta que lo desbloquees |
| **Pedir clave al abrir** | Pide la contraseña o el PIN cuando CyberGo arranca |

### Contraseña o PIN

Define una contraseña de al menos cuatro caracteres o un PIN numérico de cuatro a ocho dígitos. Puedes añadir una **pista** para ayudarte a recordarla, cambiar el secreto más tarde o eliminarlo por completo.

Al definir un secreto se genera un **código de recuperación**. Te permite volver a entrar si olvidas la contraseña o el PIN, y solo se muestra una vez, así que guárdalo en un lugar seguro.

### Registro de accesos

El registro de accesos anota los desbloqueos con éxito y los intentos fallidos. Puedes desactivarlo y borrar las entradas existentes. El registro conserva las 100 entradas más recientes.

---

## Backup y datos

### Copias de seguridad

Las copias automáticas, la retención, **Crear copia ahora** y la restauración están documentadas en [Copias de seguridad](Backup-es).

### Importar y exportar

| Acción | Formato |
|---|---|
| **Exportar CSV** | Exporta tus elementos a un archivo CSV |
| **Importar CSV** | Importa elementos desde un archivo CSV |
| **Importar ICS** | Importa eventos desde un archivo de calendario |

**Copiar ahora** crea una copia manual y **Abrir carpeta de datos** muestra dónde se guardan las copias.

Las importaciones validan el archivo primero e informan de qué se importó y qué no se pudo leer, así un archivo con formato incorrecto nunca corrompe tu agenda en silencio.

---

## El pie de configuración

En la parte inferior de la columna de navegación se muestran el icono de CyberGo, el nombre y la versión instalada. Al hacer clic se abre el diálogo **Acerca de**, que enumera la versión, la información del sistema y un botón que copia un resumen de diagnóstico al portapapeles para informes de error.
