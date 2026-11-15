[English](Reminders) · **Español**

# Recordatorios

CyberGo muestra los elementos vencidos en una ventana de recordatorios dedicada, separada de la agenda principal.

---

## La ventana de recordatorios

Mientras la aplicación está bloqueada, la ventana muestra el bloqueo en lugar de la lista, así que el contenido de los recordatorios no está en pantalla. El sonido sigue sonando, y el usuario puede desbloquear la aplicación ahí mismo. El nivel de bloqueo **Visible** muestra los recordatorios y su contenido incluso cuando la aplicación está bloqueada.

La ventana es compacta por diseño y enumera todos los recordatorios que vencen en este momento, ordenados con el más urgente primero. Los elementos atrasados encabezan la lista, y los elementos sin una fecha resoluble se hunden al final.

Los recordatorios se **agrupan por día**: atrasados, hoy, mañana, esta semana y más adelante. Cada grupo lleva el número de recordatorios que contiene.

Cada fila lleva todo en **una línea**: un icono que distingue eventos de tareas, el título y cuánto falta para el momento. El título se acorta con puntos suspensivos cuando la ventana es estrecha, nunca se ajusta.

El momento se escribe en forma breve, como *en 5 min*, *en 3 d* o *hace 2 h*. El color de la fila indica si el momento ya pasó y cuánto se retrasó: cuanto más espera un recordatorio, más intenso es el rojo. Se actualiza por sí solo mientras la ventana permanece abierta, así que nunca se queda obsoleto.

Bajo la cabecera hay un **filtro rápido**: todos, los atrasados, las tareas o los eventos.

El texto de la ventana no se selecciona cuando el puntero se arrastra sobre él, como sí hace un panel de la aplicación.

---

## Actuar sobre un recordatorio

**Desde la fila**, usando los botones de acción rápida:

| Acción | Resultado |
|---|---|
| **Posponer diez minutos** | Silencia el recordatorio y vuelve en 10 minutos |
| **Marcar como hecha** | Completa el elemento, solo para tareas |
| **Descartar** | Borra el recordatorio, avanzando un elemento repetitivo a su próxima ocurrencia |

**Desde la barra bajo la lista**, la selección se describe en una línea, con el nombre del elemento y el momento. Las acciones de debajo actúan sobre **toda la selección**, así que cinco recordatorios se pueden descartar de una vez:

- **Abrir** abre el elemento en la ventana principal, cuando se selecciona uno solo
- **Posponer** ofrece 10 minutos, 1 hora, mañana a las 9, o la cantidad personalizada que definas con una unidad de minutos, horas o días
- **Marcar como hecha** aparece cuando todos los elementos seleccionados son tareas
- **Descartar** borra los recordatorios

La cabecera de la ventana lleva algunos controles más:

- **Seleccionar todo** selecciona todos los recordatorios, y se convierte en un botón de borrar cuando ya lo está todo seleccionado
- **Detener sonido** silencia la alerta sin descartar nada
- **Más acciones** contiene las acciones que actúan sobre cada recordatorio
- **Siempre visible** fija la ventana por encima de otras aplicaciones, y se muestra como activo cuando está habilitado

Junto al total, la cabecera dice cuántos recordatorios están atrasados.

**El espacio libre que deja la lista** no está vacío: indica cuántos recordatorios hay, cuál es el más antiguo, y contiene las dos acciones que actúan sobre toda la lista, **Posponer todos** y **Descartar todos**. Descartar todos los recordatorios pregunta antes de hacerlo, porque no se puede deshacer.

---

## Seleccionar elementos

**Un clic simple** selecciona un elemento. **Ctrl+clic** añade o quita un elemento de la selección, y la barra bajo la lista informa entonces de cuántos elementos hay seleccionados.

**Arrastrar** un rectángulo sobre la lista selecciona cada fila que toca, como hace un explorador de archivos. Mantén Ctrl mientras arrastras para añadir esas filas a la selección que ya tienes.

El botón **seleccionar todo** de la cabecera selecciona todos los recordatorios, y se convierte en un botón de borrar cuando ya lo está todo seleccionado.

**El doble clic** en una fila abre ese elemento directamente en la ventana principal.

---

## Navegación por teclado

La ventana de recordatorios se puede usar sin el ratón.

| Tecla | Acción |
|---|---|
| `↑` / `↓` | Mover la selección |
| `Mayús` + `↑` / `↓` | Extender la selección |
| `Espacio` | Marcar o desmarcar el recordatorio enfocado |
| `Entrar` | Abrir el recordatorio seleccionado |
| `Supr` / `Retroceso` | Descartar el recordatorio seleccionado |
| `Ctrl+A` | Seleccionar todos los recordatorios, o borrar la selección |

Los atajos se ignoran mientras escribes en un campo de texto.

---

## Colocación y comportamiento

La ventana de recordatorios se puede colocar en cualquier monitor y en cualquiera de seis posiciones de pantalla, configuradas en **Configuración**. Puede seguir el monitor activo, es decir, aparece en la pantalla en la que estés trabajando. La ventana principal recuerda su propio tamaño y posición, y los restaura en el último monitor disponible cuando se reabre.

**Siempre visible** es independiente de la configuración de colocación y se puede conmutar directamente desde la cabecera de la ventana de recordatorios.

La ventana recuerda el tamaño que le des, y lo abre igual cada vez. La posición no le pertenece: sigue al monitor y a la esquina elegidos en la configuración.

---

## La vista previa

**Configuración**, luego **Notificaciones**, ofrece una vista previa que muestra la ventana con datos de ejemplo antes de que tengas recordatorios reales. La vista previa está marcada con un banner, y sus acciones están desactivadas para que puedas ver la disposición sin afectar a tu agenda. Se cierra automáticamente tras unos segundos.
