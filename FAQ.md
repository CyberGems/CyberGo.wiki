**English** · [Español](FAQ-es)

# FAQ

## Is CyberGo really free?

Yes. CyberGo is free and open source software under the GPLv3 license, including for commercial use. There are no ads, no telemetry, and no paid tier.

## Does CyberGo need an account?

No. There is no account, no cloud sync, and no web dashboard. Everything runs on your machine.

## Is my data sent anywhere?

No. Your agenda is stored in a local SQLite database managed by SQL.js, in your user data folder. CyberGo does not send your data to a server. The only time the app reaches the network is when you click a link that opens in your browser.

## Which languages does the interface support?

The entire interface ships in English, Spanish, German, French, Italian and Portuguese (Brazil), including the reminder window, the settings drawer, the tray menu and the context menus of editable fields. You choose the language in **Settings**.

German, French, Italian and Portuguese have no native reviewer on record, so their wording is unverified until a speaker revises it. Quick Add understands phrases in English and Spanish; the natural-language parser does not read German, French, Italian or Portuguese yet.

## Which recurrence options are supported?

Daily, weekly, monthly, and yearly. The interval field sets how many periods pass between repetitions. Monthly repetitions can keep a fixed day of the month, and an optional until date stops the repetition.

## What happens if the local database file is damaged?

The app still starts. CyberGo restores the newest usable backup, and a notice at the top of the workspace tells you what the recovery had to do. The damaged file is always kept aside, next to the database, so the bytes it held are never thrown away. If no backup can be used, a fresh agenda is started instead.

The local database also records its own version, so a future update can add fields to it without breaking an existing installation.

## What happens if I dismiss a repeating item?

It advances to its next occurrence rather than being completed. Only a repeating item that has no further occurrence is removed from the pending list.

## Can I use CyberGo with a keyboard only?

Yes. The item table, the command palette, and the reminder window are all fully keyboard operable. The command palette, opened with `Ctrl+K`, is the fastest way to reach any action.

## The reminder window appears on the wrong monitor, how do I fix it?

Go to **Settings**, then **Notifications**, and either pick a specific monitor or select the active monitor so it follows the display you are working on. The main window also remembers its size and position and restores them on the last available monitor.

## Can I import my existing calendar?

Yes. **Settings**, then **Data**, exports your agenda to CSV and imports both CSV and ICS. Imports validate the file and report what was read, so a malformed file does not silently corrupt your agenda.

## How do I back up my data?

**Settings**, then **Data**, offers an automatic backup on a schedule, a manual **Back up now** button, and a restore action for any backup you have. Backups are plain files on your own disk. See [Backup](Backup) for the full behavior of each option.

## What happens if I forget my password or PIN?

A recovery code is generated when you set a secret, and it lets you back in. It is shown only once, so keep it somewhere safe. If you lose both, the only remaining option is to restore from a backup.

## Does the access log record what I do inside the app?

No. It records unlock attempts only, both successful and failed. You can turn it off and clear it at any time.

## Is the installer signed?

Not yet. Windows SmartScreen may show a warning because the file has no code-signing reputation. You can inspect the source, compare the published SHA-256 value, or build the installer yourself.

## Is this a stable release?

No, CyberGo is currently in alpha. Features and data formats may change, so keep a recent backup before importing or upgrading.
