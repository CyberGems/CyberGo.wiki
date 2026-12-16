**English** · [Español](Settings-es)

# Settings

Settings opens as a drawer with an icon navigation on the left and the section content on the right. There are four sections: **General**, **Reminders**, **Security**, and **Backup & data**.

Changes save as soon as you confirm them, and the drawer shows a short saved-state confirmation so you know the change went through.

---

## Searching settings

The settings drawer has a search field at the top of the navigation column. It stays visible while the sections scroll, and it takes focus when Settings opens.

Type a word or part of a word to filter every section in place. Matching is case- and accent-insensitive, and every word you type must match the same setting.

- The search covers option labels, hints, help text, option names and section titles.
- It never searches current values, file paths, secrets or your agenda data.
- Only controls available right now can match, so conditional fields appear when their parent switch is on.
- Results keep their original section order, with a result count and a message when nothing matches.
- Matching controls stay visible and editable; clearing the search restores the full view.

Press `Ctrl+F` to focus and select the search field from anywhere in Settings. `Escape` clears a non-empty query first and keeps Settings open; a second `Escape` closes the drawer.

---

## General

| Option | Description |
|---|---|
| **Language** | English, Spanish, German, French, Italian or Portuguese (Brazil). The whole interface, including the reminder window, the tray menu and the context menus, follows this choice |
| **Theme** | Three themes: **CyberGo** (dark), **Gray** (a lower-contrast dark), and **Light** |
| **Accent tint** | Changes the accent colour without editing the theme. Each tint is measured for contrast; **Gray** keeps its neutral |
| **Start with Windows** | Launches CyberGo when you sign in to Windows |
| **Start minimized** | Opens CyberGo in the tray instead of the window when Windows starts it at sign-in. Shown once Start with Windows is on |
| **Update notices** | Controls automatic update notices. The same switch is in About; manual checks and installs remain available when it is off |

---

## Reminders

### Sound

| Option | Description |
|---|---|
| **Sound** | Turns the alert sound on or off; the toggle reads **On** |
| **Choose file** | Selects a custom audio file (mp3, wav or ogg) to use |
| **Use the built-in sound** | Returns to the built-in chime |
| **Test** | Plays the current sound so you can hear it before saving |

### Display and position

| Option | Description |
|---|---|
| **Reminder monitor** | Chooses which display the reminder window appears on, or the active monitor |
| **Position on monitor** | Selects one of six screen positions within that display |
| **Preview** | Shows the reminder window with sample data so you can check the placement |
| **Always on top** | Keeps the reminder window above other applications |

---

## Security

### Lock

| Option | Description |
|---|---|
| **Lock level** | **Visible** shows the reminders and their content while the app is locked. **Soft** lets the reminder through, with its sound, but not its content: the reminder window shows the lock, so the user can unlock it there. **Hard** locks everything until you unlock it |
| **Ask for the password or PIN on launch** | Asks for the password or PIN when CyberGo starts |

### Password or PIN

Set either a password of at least four characters or a numeric PIN of four to eight digits. You can add a **hint** to help you remember it, change the secret later, or remove it entirely.

A **recovery code** is generated when you set a secret. It lets you back in if you forget the password or PIN, and it is shown only once, so keep it somewhere safe.

### Access log

The access log records successful unlocks and failed attempts. You can turn it off and clear the existing entries. The log keeps the 100 most recent entries.

---

## Backup & data

### Backups

Automatic backups, retention, **Back up now** and restore are documented in [Backup](Backup).

### Import and export

| Action | Format |
|---|---|
| **Export CSV** | Exports your items to a CSV file |
| **Import CSV** | Imports items from a CSV file |
| **Import ICS** | Imports events from a calendar file |

**Back up now** creates a manual copy and **Open data folder** shows where the backups are stored.

Imports validate the file first and report what was imported and what could not be read, so a malformed file never silently corrupts your agenda.

---

## The configuration footer

The bottom of the navigation column shows the CyberGo icon, the name, and the installed version. Clicking it opens the **About** dialog, which lists the version, the system information, and a button that copies a diagnostics summary to the clipboard for bug reports.
