**English** · [Español](Quick-Add-es)

# Quick Add

Quick Add is the field at the top of the main window. Type a phrase in plain language, press `Enter`, and CyberGo creates the item for you.

---

## Recognized patterns

| Pattern | Example | Result |
|---|---|---|
| **Relative time** | `Farmacia en 10 minutos` | A task 10 minutes from now |
| **Tomorrow with a time** | `Call the dentist tomorrow at 9` | Tomorrow at 09:00 |
| **A clock time** | `3pm tomorrow` | Tomorrow at 15:00 |
| **A weekday** | `Team retro next Tuesday at 10` | The coming Tuesday at 10:00 |
| **A time of day** | `Standup tonight` | Today at 21:00 |
| **All day** | `Vacaciones todo el día` | An all-day item, with no clock time |
| **A bare title** | `Buy milk` | A task with no due date |

---

## Recurrence in Quick Add

Recurring phrases are recognized in all six interface languages.

| Phrase | Recurrence |
|---|---|
| `cada 30 días` / `every 30 days` | Daily, interval of 30 |
| `cada 2 semanas` / `every 2 weeks` | Weekly, interval of 2 |
| `cada mes` / `every month` | Monthly, interval of 1 |
| `cada año` / `every year` | Yearly, interval of 1 |

Dates written with slashes, such as `12/03`, are not recognized yet and stay in the title.

**Monthly day anchors** are also recognized: `el 15 de cada mes` and `on the 15th of every month` keep the 15th as the anchor day, so the repetition lands on that day each month.

A plain `cada mes` keeps the day you typed it on, so a series created on the 31st comes back to the 31st after a shorter month. A yearly series does the same with its day and its month, so a birthday on the 29th of February is still there four years later.

An **until** date can be appended, such as `every Monday until 2026-12-31`, which stops the repetition after that date.

---

## Language

Quick Add reads English, Spanish, German, French, Italian and Portuguese, the same six languages the interface ships in, and the app follows whichever language you pick in **Settings**. Interval words such as *diaria*, *semanal*, *mensual*, *anual*, *täglich*, *hebdomadaire*, *mensile* and *mensal* are recognized directly, and a day of the month in any of the six keeps its monthly anchor.

Weekday names are also understood in all six languages, with or without accents. A phrase naming a weekday that has already passed this week rolls forward to the next occurrence, so `saturday evening` entered on a Saturday evening lands on the coming Monday at the stated hour.

---

## When a phrase has no date

If the text contains no date or time at all, Quick Add still creates the item. It simply becomes a task with no due date and no reminder, waiting for you to add one later. Nothing is lost.

---

## Editing a parsed item

Quick Add gives you a starting point, not a final answer. Open the item to adjust the exact time, change the kind between task and event, add a group or color, set a reminder, or refine the recurrence.

This is the recommended flow when the parse is close but not quite what you intended.
