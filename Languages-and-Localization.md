**English** · [Español](Languages-and-Localization-es)

# Languages and localization in CyberGo

CyberGo ships in six languages. This page explains the language target, how to switch, and what the translations cover.

The suite target is English, Spanish, German, French, Italian and Portuguese (Brazil). English is the reference locale and the fallback. Every app with a language catalog ships all six.

---

## Change the interface language

1. Open **Settings** in CyberGo.
2. Select **Language** and choose the language you want.
3. The change applies immediately, including the tray menu.

The chosen language is stored in the app settings and stays active after the app closes.

---

## What translations cover

- Menus, buttons, dialogs, tooltips and status messages.
- Tray menu entries and installer text when the installer offers a language selector.
- Shortcut labels and help text that are part of the interface.

User content is not translated. Titles, notes and group names you write stay in the language you used.

---

## Fallback and limitations

- English is used when a translation is missing.
- Dates and numbers follow the formatting rules of the selected language where the app supports them.
- Screenshots are not shipped in the README or wiki yet. The shipped languages are listed above.

## Help translate

Corrections go to the language catalog in the app repository, not to this wiki. This page explains the feature; the catalog feeds the app and is checked in CI.

- Edit one catalog: `src/i18n/locales/<language>.json`. Brazilian Portuguese uses `pt.json` here.
- Change only the translated value. Keep every key and placeholder untouched.
- Leave product names, shortcut chips and code identifiers as they are.
- Run `npm run i18n:check` before opening the pull request.
- For a side-by-side review, run `curl -O https://raw.githubusercontent.com/CyberGems/.github/main/scripts/phrasebook.py` then `python phrasebook.py --locale de`, and open the generated HTML.
- Send one pull request per language and explain which string changed and why.

If the text you want to fix is not in a catalog, for example installer text, open an issue in the app repository.

A new language needs more than a catalog: the language registry, all catalogs, the installer and the localization guards. Open an issue first so the change can be planned.

---

Learn more: [How Do You Use CyberGo?](How-Do-You-Use)
