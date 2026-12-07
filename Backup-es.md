[English](Backup) · **Español**

# Copias de seguridad

CyberGo guarda tu agenda en una base de datos local, así que las copias son archivos normales en tu propio disco que puedes llevar a cualquier parte. Todo está en **Ajustes → Backup y datos**.

## Copias automáticas

| Opción | Comportamiento |
|---|---|
| **Copia automática** | Una vez al día, al arrancar cuando la última copia tiene más de 24 horas |
| **Conservar últimas** | Cuántas copias automáticas conservar (1–60); por defecto, siete |
| **Crear copia ahora** | Crea una copia inmediatamente |
| **Restaurar** | Restaura los datos desde una copia que elijas |

Las copias automáticas, manuales y previas a una restauración son archivos `.db` llamados `cybergo-auto-…`, `cybergo-manual-…` y `cybergo-pre-restore-…`, guardados en la carpeta `backups` junto a la base de datos.

Si el archivo de la base de datos local se daña, la aplicación sigue arrancando: CyberGo restaura la copia más reciente que sea utilizable y un aviso en la parte superior del espacio de trabajo te cuenta qué pasó.

## Antes de importar o actualizar

CyberGo está en alfa, así que las funciones y los formatos de datos pueden cambiar. Mantén una copia reciente antes de importar un CSV grande o de probar una compilación nueva. Si pierdes la contraseña y el código de recuperación, restaurar una copia es la única opción que queda.

## Importar y exportar

Estas acciones mueven elementos concretos y no toda la biblioteca, y están en la misma sección **Backup y datos**:

| Acción | Formato |
|---|---|
| **Exportar CSV** | Exporta tus elementos a un archivo CSV |
| **Importar CSV** | Importa elementos desde un archivo CSV |
| **Importar ICS** | Importa eventos desde un archivo de calendario |

Las importaciones validan el archivo primero e informan de lo que se importó y de lo que no se pudo leer, así que un archivo mal formado nunca corrompe tu agenda en silencio.

## Relacionado

- [Configuración](Settings-es) — la sección Backup y datos y el resto de la configuración
- [Instalación y configuración](Installation-and-Setup-es) — dónde viven tus datos
- [Preguntas frecuentes](FAQ-es) — código de recuperación y advertencias de la alfa
