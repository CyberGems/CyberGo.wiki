**English** · [Español](Reminders-es)

# Reminders

CyberGo shows due items in a dedicated reminder window, separate from the main agenda.

---

## The reminder window

While the app is locked, the window shows the lock instead of the list, so the content of the reminders is not on the screen. The sound still comes through, and the user can unlock the app right there. The **Visible** lock level shows the reminders and their content even when the app is locked.

The window is compact by design and lists every reminder that is currently due, ordered with the most urgent first. Overdue items lead the list, and items without a resolvable date sink to the bottom.

The reminders are **grouped by day**: overdue, today, tomorrow, this week and later. Each group carries the number of reminders it holds.

Each row carries everything in **one line**: an icon that distinguishes events from tasks, the title, and how far away the moment is. The title is shortened with an ellipsis when the window is narrow, never wrapped.

The moment is written in a short form, such as *in 5 min*, *in 3 d* or *2 h ago*. The color of the row says whether the moment has passed, and how late it is: the longer a reminder waits, the stronger the red. It refreshes on its own while the window stays open, so it never goes stale.

Under the header there is a **quick filter**: all of them, the overdue ones, the tasks, or the events.

The text of the window is not selected when the pointer drags over it, the way a panel of the application behaves.

---

## Acting on a reminder

**From the row**, using the quick action buttons:

| Action | Result |
|---|---|
| **Snooze ten minutes** | Silences the reminder and returns in 10 minutes |
| **Mark as done** | Completes the item, for tasks only |
| **Dismiss** | Clears the reminder, advancing a repeating item to its next occurrence |

**From the bar below the list**, the selection is described in one line, with the name of the item and the moment. The actions below it work on **the whole selection**, so five reminders can be dismissed at once:

- **Open** opens the item in the main window, when a single one is selected
- **Snooze** offers 10 minutes, 1 hour, tomorrow at 9, or a custom amount you set with a unit of minutes, hours, or days
- **Mark as done** appears when every selected item is a task
- **Dismiss** clears the reminders

The header of the window carries a few more controls:

- **Select all** selects every reminder, and turns into a clear button when everything is already selected
- **Stop sound** silences the alert without dismissing anything
- **More actions** holds the actions that work on every reminder
- **Always on top** pins the window above other applications, and is shown as active when enabled

Next to the total, the header says how many reminders are overdue.

**The room the list leaves free** is not empty: it says how many reminders there are, which one is the oldest, and it holds the two actions that work on the whole list, **Snooze all** and **Dismiss all**. Dismissing every reminder asks before it does it, because it cannot be undone.

---

## Selecting items

**A single click** selects one item. **Ctrl+click** adds or removes an item from the selection, and the bar below the list then reports how many items are selected.

**Dragging** a rectangle over the list selects every row it touches, the way a file explorer does. Hold Ctrl while dragging to add those rows to the selection you already have.

The **select all** button in the header selects every reminder, and turns into a clear button when everything is already selected.

**Double-clicking** a row opens that item directly in the main window.

---

## Keyboard navigation

The reminder window is fully operable without the mouse.

| Key | Action |
|---|---|
| `↑` / `↓` | Move the selection |
| `Shift` + `↑` / `↓` | Extend the selection |
| `Space` | Mark or unmark the focused reminder |
| `Enter` | Open the selected reminder |
| `Delete` / `Backspace` | Dismiss the selected reminder |
| `Ctrl+A` | Select every reminder, or clear the selection |

Shortcuts are ignored while you are typing in a text field.

---

## Placement and behavior

The reminder window can be placed on any monitor and in any of six screen positions, configured in **Settings**. It can follow the active monitor, meaning it appears on whichever display you are currently working on. The main window remembers its own size and position, and restores them on the last available monitor when it reopens.

**Always on top** is independent of the placement settings and can be toggled directly from the reminder window header.

The window remembers the size you give it, and opens it the same way every time. The position does not belong to it: it follows the monitor and the corner that are chosen in the settings.

---

## The preview

**Settings**, then **Notifications**, offers a preview that shows the window with sample data before you have any real reminders. The preview is marked with a banner, and its actions are disabled so you can see the layout without affecting your agenda. It closes automatically after a few seconds.
