**English** · [Español](Tasks-and-Events-es)

# Tasks and Events

CyberGo has two kinds of item. Both share most of their fields.

---

## Tasks

A task is something to complete. It has a due date, an optional reminder, and can be marked as done.

- **Importance** marks a task as **High** so it surfaces in the High filter
- **Completed** items move to the Completed filter and feed the streak counter
- Dismissing a repeating task moves it to its next occurrence instead of completing it

## Events

An event is something that happens at a time. It has a **start** and an **end**, and it can be **all-day**, in which case the whole day is used and no clock time is shown.

---

## Shared fields

| Field | What it does |
|---|---|
| **Title** | The name of the item, shown in the list and in reminders |
| **Notes** | Free-form text, stored locally with the item |
| **Start and end** | The local date and time of the event |
| **All day** | Marks an event as covering a whole day |
| **Importance** | Flags the item as high priority |
| **Group** | Assigns the item to a group, used for filtering and color |
| **Color** | Overrides the group color for this item only |
| **Reminder** | When to alert you before the item starts |

---

## Reminder options

When editing an item you can choose when the reminder fires:

| Option | Behavior |
|---|---|
| **At time** | Fires exactly when the item is due |
| **15 minutes before** | Fires 15 minutes ahead |
| **1 hour before** | Fires 1 hour ahead |
| **1 day before** | Fires the previous day |
| **Custom** | Any number of minutes you type |

A reminder of zero means no alert at all, but the item still appears in the list and in the reminder window when it is due.

---

## Recurrence

A repeating item is created from the recurrence options in the editor. Four frequencies are available:

| Frequency | Behavior |
|---|---|
| **Daily** | Repeats every N days |
| **Weekly** | Repeats every N weeks |
| **Monthly** | Repeats every N months |
| **Yearly** | Repeats every N years |

The **interval** field sets how many periods pass between repetitions, so *every 30 days* uses a daily frequency with an interval of 30.

**Day anchors** let a monthly or yearly repetition keep a fixed day, such as the 15th.

- When the anchor day does not exist in a short month, CyberGo clamps it to the last day of that month and then returns to the original anchor afterward.
- For example, a task anchored on the 31st runs on the 28th, 29th, or 30th in shorter months, then goes back to the 31st.
- A yearly repetition keeps its day and its month, so a birthday on the 29th of February is still there four years later.

An **until** date, if set, stops the repetition after that day. The last occurrence on or before the until date is still produced.

---

## The list

The main window shows the items in a table, one row each, with the date, the time, the state and the name. The name takes the room that is left, so it is never cut, and the state is written in a short form that tells how late the item is.

The table can hold several items at once. A click picks one, Ctrl+click adds or removes, Shift+click takes a range, and dragging a rectangle over the rows picks everything it touches. The keyboard does the same: the arrows move, the space bar marks, Ctrl+A takes everything, and Delete removes what is marked. The buttons of the toolbar work on the whole selection.

The sidebar filters the agenda by when an item is due, by its kind, and by its state, and the groups keep the items of a project together.

The notes of an item are read when the pointer rests on its name.

## Completing and restoring

Marking a task as done records the completion time, which is what the streak counter in the status bar is built from. Completing an item also stops any pending reminder for it.

The state column says how far away an item is. A task that is late is marked as overdue, because it still waits to be done. An event that already happened has no state at all, because it is not late, it simply passed.

Items you no longer need can be moved to the trash with the delete button in the toolbar, and the trash can be emptied or restored per item from the sidebar.
