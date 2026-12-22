[English](Installation-and-Setup) · **Español**

# Instalación y configuración

## Requisitos del sistema

| Requisito | Mínimo |
|---|---|
| **Sistema operativo** | Windows 10 u 11 de 64 bits |
| **Arquitectura** | x64 |
| **Procesador** | Doble núcleo a 2 GHz o equivalente |
| **Memoria** | 4 GB |
| **Espacio en disco** | ~150 MB |
| **Entorno de ejecución** | Ninguno (Electron incluye todas las dependencias) |
| **Privilegios** | Usuario estándar |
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

En el primer inicio, CyberGo abre un asistente de tres pasos:

1. **Bienvenida**: elige el idioma de la interfaz, el tema visual y el tinte de acento
2. **Avisos y captura rápida**: elige dónde aparecen los avisos de recordatorio y si suenan al mostrarse
3. **Listo**: consejos rápidos sobre la captura global (`Alt+G`), la pantalla de bloqueo y la bandeja del sistema

Usa **Omitir** o `Esc` para terminar antes. Después, la ventana principal se abre con una agenda vacía y un campo de Agregado rápido listo para usar, seguida de un consejo animado que explica cómo anclar el icono de la bandeja. Para volver a abrir la guía, usa **Configuración → General → Guía de bienvenida → Mostrar guía de bienvenida**.

---

## Configuración opcional

### Iniciar con Windows

**Ajustes**, luego **General**, activa el lanzamiento de CyberGo al iniciar sesión en Windows.

### Iniciar minimizado

Con **Iniciar con Windows** activado, **Ajustes → General → Iniciar minimizado** abre CyberGo en la bandeja en vez de la ventana cuando Windows lo inicia al iniciar sesión. Viene activado por defecto. Las aperturas manuales siempre muestran la ventana, y el ajuste se oculta mientras Iniciar con Windows está desactivado.

### Pantalla de bloqueo

**Ajustes**, luego **Seguridad**, te permite definir una contraseña o un PIN numérico. Anota el código de recuperación cuando se muestre, porque solo aparece una vez.

### Avisos

**Ajustes**, luego **Avisos**, es donde eliges el sonido, el monitor para la ventana de recordatorios, su posición en la pantalla y si permanece siempre visible. Usa la vista previa para comprobar la colocación antes de que llegue un recordatorio real.

### Avisos de actualización

**Ajustes → General → Avisos de actualización** controla los avisos automáticos. **Acerca de** busca actualizaciones a petición y muestra el resultado, incluso con los avisos apagados. Puedes volver a abrir un aviso pendiente desde la barra de título.

1. El aviso flotante muestra un adelanto de las notas de la versión. Elige **Ver en GitHub**, **Omitir versión**, **Más tarde** o **Actualizar ahora**.
2. Al elegir **Actualizar ahora**, el aviso muestra el progreso. Puedes continuar en segundo plano o cancelar la descarga.
3. CyberGo verifica la suma SHA-256 del instalador. Cuando la actualización esté lista, elige **Más tarde** o **Reiniciar para actualizar**. Deja marcada **Ejecutar CyberGo** en la pantalla Finalizar para abrir la nueva versión.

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
| `npm run release:pre` | Ejecutar la validación y compilar el instalador NSIS y el ejecutable portable de Windows en un directorio temporal |
| `npm run release:check` | Comparar los checksums de una release publicada con los archivos subidos |
| `npm run assets` | Regenerar el icono de la bandeja y el sonido de notificación |

`npm run release:pre` coloca ambos artefactos en un directorio temporal único e imprime la ruta exacta al terminar.

### Verificar una release publicada

`npm run release:check -- {version-tag}` comprueba una etiqueta; sin etiqueta comprueba la release publicada más reciente.

El comando lee `SHA256SUMS.txt` de la release y compara cada hash con el SHA-256 que GitHub calculó para el archivo subido. Una descarga que no coincida con su checksum publicado hace fallar el comando.

El flujo de la release ejecuta la misma comprobación después de subir los archivos, así que una discrepancia detiene la release antes de publicar el borrador.

Una compilación local no es idéntica byte a byte a la publicada, porque las builds de Electron no son reproducibles. Verifica siempre contra los archivos publicados, nunca contra tu propia compilación.

---

## Dónde viven tus datos

Todo se almacena en local en una base de datos SQLite gestionada por SQL.js, en la carpeta de datos de tu usuario. CyberGo no requiere una cuenta y no envía tu agenda a un servidor.

Como los datos son locales, merece la pena hacer una copia de seguridad antes de importar un CSV grande o probar una nueva compilación alfa. Las copias son archivos normales que puedes copiar donde quieras.
