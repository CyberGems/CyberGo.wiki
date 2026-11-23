[English](Installation-and-Setup) · **Español**

# Instalación y configuración

## Requisitos

- Windows 10 u 11, 64 bits
- [Node.js](https://nodejs.org/) 20 LTS o más reciente, si planeas compilar desde el código fuente
- npm

---

## Instalar la aplicación

1. Ve a la [página de versiones](https://github.com/CyberGems/CyberGo/releases/latest)
2. Descarga el instalador para tu arquitectura
3. Ejecuta el instalador y sigue los pasos
4. Inicia CyberGo desde el menú Inicio

El instalador aún no está firmado digitalmente, así que Windows SmartScreen puede mostrar un aviso porque el archivo no tiene reputación de firma de código.

- Puedes inspeccionar el código fuente, comparar el valor SHA-256 publicado con la versión, o compilar tú mismo el instalador para confirmar lo que ejecutas.
- El valor SHA-256 viaja junto al instalador como un archivo `SHA256SUMS.txt` entre los assets del release.
- Ejecuta `sha256sum -c SHA256SUMS.txt` para comprobar la descarga contra él.

---

## Primer arranque

En el primer lanzamiento, CyberGo pide dos cosas:

1. **Idioma**, inglés o español
2. **Tema**, uno de los tres disponibles

Después, la ventana principal se abre con una agenda vacía y un campo de Agregado rápido listo para usar.

---

## Configuración opcional

### Iniciar con Windows

**Configuración**, luego **General**, activa el lanzamiento de CyberGo al iniciar sesión en Windows.

### Pantalla de bloqueo

**Configuración**, luego **Seguridad**, te permite definir una contraseña o un PIN numérico. Anota el código de recuperación cuando se muestre, porque solo aparece una vez.

### Notificaciones

**Configuración**, luego **Notificaciones**, es donde eliges el sonido, el monitor para la ventana de recordatorios, su posición en la pantalla y si permanece siempre visible. Usa la vista previa para comprobar la colocación antes de que llegue un recordatorio real.

### Avisos de actualización

El interruptor de **Configuración → General** controla los avisos automáticos, y la misma opción aparece en **Acerca de**. Usa **Buscar actualizaciones** en Acerca de para descargar e instalar una versión manualmente, aunque los avisos estén apagados. CyberGo verifica el SHA-256 del instalador antes de iniciar la instalación. Deja marcada **Ejecutar CyberGo** en la pantalla Finalizar para abrir automáticamente la nueva versión.

---

## Compilar desde el código fuente

```powershell
git clone https://github.com/CyberGems/CyberGo.git
cd CyberGo
npm install
npm run dev
```

### Scripts disponibles

| Comando | Propósito |
|---|---|
| `npm run dev` | Iniciar el servidor de desarrollo de Vite |
| `npm run lint` | Verificar tipos del proyecto sin emitir archivos |
| `npm test` | Ejecutar las pruebas compartidas, del renderizador y de Electron |
| `npm run build` | Compilar los paquetes de producción del renderizador y de Electron |
| `npm run build:electron` | Ejecutar electron-builder con el directorio de salida predeterminado |
| `npm run release:pre` | Ejecutar la validación y compilar un instalador NSIS de Windows con versión |
| `npm run assets` | Regenerar el icono de la bandeja y el sonido de notificación |

`npm run release:pre` coloca los artefactos en un directorio temporal único e imprime la ruta exacta al terminar.

---

## Dónde viven tus datos

Todo se almacena en local en una base de datos SQLite gestionada por SQL.js, en la carpeta de datos de tu usuario. CyberGo no requiere una cuenta y no envía tu agenda a un servidor.

Como los datos son locales, merece la pena hacer una copia de seguridad antes de importar un CSV grande o probar una nueva compilación alfa. Las copias son archivos normales que puedes copiar donde quieras.
