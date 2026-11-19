[English](Backup) · **Español**

# Copias de seguridad

CyberGo guarda tu agenda en una base de datos local, así que las copias son archivos normales en tu propio disco que puedes llevar a cualquier parte. Todo está en **Configuración → Datos**.

## Copias automáticas

| Opción | Comportamiento |
|---|---|
| **Copia automática** | Hace copias según una programación |
| **Conservar últimas** | Cuántas copias automáticas conservar; por defecto, siete |
| **Crear copia ahora** | Crea una copia inmediatamente |
| **Restaurar** | Restaura los datos desde una copia que elijas |

Si el archivo de la base de datos local se daña, la aplicación sigue arrancando: CyberGo restaura la copia más reciente que sea utilizable y un aviso en la parte superior del espacio de trabajo te cuenta qué pasó.

## Antes de importar o actualizar

CyberGo está en alfa, así que las funciones y los formatos de datos pueden cambiar. Mantén una copia reciente antes de importar un CSV grande o de probar una compilación nueva. Si pierdes la contraseña y el código de recuperación, restaurar una copia es la única opción que queda.

## Importar y exportar

Estas acciones mueven elementos concretos y no toda la biblioteca, y están en la misma sección **Datos**:

| Acción | Formato |
|---|---|
| **Exportar CSV** | Exporta tus elementos a un archivo CSV |
| **Importar CSV** | Importa elementos desde un archivo CSV |
| **Importar ICS** | Importa eventos desde un archivo de calendario |

Las importaciones validan el archivo primero e informan de lo que se importó y de lo que no se pudo leer, así que un archivo mal formado nunca corrompe tu agenda en silencio.

## Relacionado

- [Configuración](Settings-es) — la sección Datos y el resto de la configuración
- [Instalación y configuración](Installation-and-Setup-es) — dónde viven tus datos
- [Preguntas frecuentes](FAQ-es) — código de recuperación y advertencias de la alfa
