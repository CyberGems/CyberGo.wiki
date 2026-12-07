[English](Quick-Add) · **Español**

# Agregado rápido

Agregado rápido es el campo de la parte superior de la ventana principal. Escribe una frase en lenguaje natural, pulsa `Entrar`, y CyberGo crea el elemento por ti.

---

## Patrones reconocidos

| Patrón | Ejemplo | Resultado |
|---|---|---|
| **Hora relativa** | `Farmacia en 10 minutos` | Una tarea 10 minutos a partir de ahora |
| **Mañana con una hora** | `Call the dentist tomorrow at 9` | Mañana a las 09:00 |
| **Una hora del reloj** | `3pm tomorrow` | Mañana a las 15:00 |
| **Un día de la semana** | `Team retro next Tuesday at 10` | El próximo martes a las 10:00 |
| **Una hora del día** | `Standup tonight` | Hoy a las 21:00 |
| **Todo el día** | `Vacaciones todo el día` | Un elemento de todo el día, sin hora del reloj |
| **Un título sin más** | `Buy milk` | Una tarea sin fecha de vencimiento |

---

## Recurrencia en Agregado rápido

Las frases repetitivas se reconocen en los seis idiomas de la interfaz.

| Frase | Recurrencia |
|---|---|
| `cada 30 días` / `every 30 days` | Diaria, intervalo de 30 |
| `cada 2 semanas` / `every 2 weeks` | Semanal, intervalo de 2 |
| `cada mes` / `every month` | Mensual, intervalo de 1 |
| `cada año` / `every year` | Anual, intervalo de 1 |

Las fechas escritas con barras, como `12/03`, aún no se reconocen y se quedan en el título.

Los **anclajes de día mensuales** también se reconocen: `el 15 de cada mes` y `on the 15th of every month` mantienen el 15 como día ancla, así que la repetición cae en ese día cada mes.

Un simple `cada mes` mantiene el día en que lo escribiste, así que una serie creada el 31 vuelve al 31 tras un mes más corto. Una serie anual hace lo mismo con su día y su mes, así que un cumpleaños del 29 de febrero sigue ahí cuatro años después.

También se puede añadir una fecha **hasta**, como `every Monday until 2026-12-31`, que detiene la repetición tras esa fecha.

---

## Idioma

Agregado rápido lee inglés, español, alemán, francés, italiano y portugués, los mismos seis idiomas en los que está la interfaz, y la aplicación sigue el idioma que elijas en **Ajustes**. Las palabras de intervalo como *diaria*, *semanal*, *mensual*, *anual*, *täglich*, *hebdomadaire*, *mensile* y *mensal* se reconocen directamente, y un día del mes en cualquiera de los seis idiomas mantiene su ancla mensual.

Los nombres de los días de la semana también se entienden en los seis idiomas, con o sin acentos. Una frase que nombra un día de la semana que ya pasó esta semana avanza a la próxima ocurrencia, así que `saturday evening` escrito un sábado por la tarde aterriza el próximo lunes a la hora indicada.

---

## Cuando una frase no tiene fecha

Si el texto no contiene ninguna fecha u hora, Agregado rápido sigue creando el elemento. Simplemente se convierte en una tarea sin fecha de vencimiento ni recordatorio, a la espera de que añadas uno más tarde. Nada se pierde.

---

## Editar un elemento analizado

Agregado rápido te da un punto de partida, no una respuesta final. Abre el elemento para ajustar la hora exacta, cambiar el tipo entre tarea y evento, añadir un grupo o color, definir un recordatorio o refinar la recurrencia.

Este es el flujo recomendado cuando el análisis es cercano pero no exactamente lo que querías.
