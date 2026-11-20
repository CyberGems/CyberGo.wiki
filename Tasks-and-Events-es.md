[English](Tasks-and-Events) · **Español**

# Tareas y eventos

CyberGo tiene dos tipos de elemento. Ambos comparten la mayoría de sus campos.

---

## Tareas

Una tarea es algo que completar. Tiene una fecha de vencimiento, un recordatorio opcional y se puede marcar como hecha.

- **Importancia** marca una tarea como **Alta** para que aparezca en el filtro Alta
- Los elementos **Completados** pasan al filtro Completados y alimentan el contador de racha
- Descartar una tarea repetitiva la mueve a su próxima ocurrencia en lugar de completarla

## Eventos

Un evento es algo que ocurre en un momento. Tiene un **inicio** y un **fin**, y puede ser **de todo el día**, en cuyo caso se usa el día completo y no se muestra una hora del reloj.

---

## Campos compartidos

| Campo | Qué hace |
|---|---|
| **Título** | El nombre del elemento, mostrado en la lista y en los recordatorios |
| **Notas** | Texto libre, almacenado en local con el elemento |
| **Inicio y fin** | La fecha y hora local del evento |
| **Todo el día** | Marca un evento como que cubre un día completo |
| **Importancia** | Señala el elemento como de alta prioridad |
| **Grupo** | Asigna el elemento a un grupo, usado para filtrar y colorear |
| **Color** | Anula el color del grupo solo para este elemento |
| **Recordatorio** | Cuándo avisarte antes de que el elemento comience |

---

## Opciones de recordatorio

Al editar un elemento puedes elegir cuándo se dispara el recordatorio:

| Opción | Comportamiento |
|---|---|
| **A la hora** | Se dispara exactamente cuando vence el elemento |
| **15 minutos antes** | Se dispara 15 minutos antes |
| **1 hora antes** | Se dispara 1 hora antes |
| **1 día antes** | Se dispara el día anterior |
| **Personalizado** | Cualquier número de minutos que escribas |

Un recordatorio de cero significa que no hay aviso alguno, pero el elemento sigue apareciendo en la lista y en la ventana de recordatorios cuando vence.

---

## Recurrencia

Un elemento repetitivo se crea a partir de las opciones de recurrencia del editor. Hay cuatro frecuencias disponibles:

| Frecuencia | Comportamiento |
|---|---|
| **Diaria** | Se repite cada N días |
| **Semanal** | Se repite cada N semanas |
| **Mensual** | Se repite cada N meses |
| **Anual** | Se repite cada N años |

El campo **intervalo** define cuántos periodos pasan entre repeticiones, así que *cada 30 días* usa una frecuencia diaria con un intervalo de 30.

Los **anclajes de día** permiten que una repetición mensual o anual mantenga un día fijo, como el 15.

- Cuando el día ancla no existe en un mes corto, CyberGo lo ajusta al último día de ese mes y luego vuelve al ancla original.
- Por ejemplo, una tarea anclada el 31 se ejecuta el 28, 29 o 30 en los meses más cortos, y luego vuelve al 31.
- Una repetición anual mantiene su día y su mes, así que un cumpleaños del 29 de febrero sigue ahí cuatro años después.

Una fecha **hasta**, si se define, detiene la repetición tras ese día. La última ocurrencia en o antes de la fecha hasta se sigue produciendo.

---

## La lista

La ventana principal muestra los elementos en una tabla, uno por fila, con la fecha, la hora, el estado y el nombre. El nombre ocupa el espacio que queda, así que nunca se corta, y el estado se escribe en una forma breve que indica cuánto se ha retrasado el elemento.

La tabla puede contener varios elementos a la vez. Un clic elige uno, Ctrl+clic añade o quita, Mayús+clic toma un rango, y arrastrar un rectángulo sobre las filas elige todo lo que toca. El teclado hace lo mismo: las flechas mueven, la barra espaciadora marca, Ctrl+A toma todo y Supr elimina lo marcado. Los botones de la barra de herramientas actúan sobre toda la selección.

La barra lateral filtra la agenda por cuándo vence un elemento, por su tipo y por su estado, y los grupos mantienen juntos los elementos de un proyecto.

Las notas de un elemento se leen cuando el puntero reposa sobre su nombre.

## Completar y restaurar

Marcar una tarea como hecha registra la hora de finalización, que es de lo que se construye el contador de racha de la barra de estado. Completar un elemento también detiene cualquier recordatorio pendiente para él.

La columna de estado indica cuánto falta para un elemento. Una tarea atrasada se marca como vencida, porque sigue esperando a hacerse. Un evento que ya ocurrió no tiene estado alguno, porque no está atrasado, simplemente pasó.

Los elementos que ya no necesitas se pueden mover a la papelera con el botón de eliminar de la barra de herramientas, y la papelera se puede vaciar o restaurar por elemento desde la barra lateral.
