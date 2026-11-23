**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

## Requirements

- Windows 10 or Windows 11, 64-bit
- [Node.js](https://nodejs.org/) 20 LTS or newer, if you plan to build from source
- npm

---

## Installing the application

1. Go to the [Releases page](https://github.com/CyberGems/CyberGo/releases/latest)
2. Download the installer for your architecture
3. Run the installer and follow the prompts
4. Start CyberGo from the Start menu

The installer is not digitally signed yet, so Windows SmartScreen may show a warning because the file has no code-signing reputation.

- You can inspect the source, compare the SHA-256 value published with the release, or build the installer yourself to confirm what you are running.
- The SHA-256 value ships next to the installer as a `SHA256SUMS.txt` file among the release assets.
- Run `sha256sum -c SHA256SUMS.txt` to check the download against it.

---

## First run

On the first launch, CyberGo asks for two things:

1. **Language**, English or Spanish
2. **Theme**, one of the three available

After that, the main window opens with an empty agenda and a Quick Add field ready to use.

---

## Optional setup

### Start with Windows

**Settings**, then **General**, enables launching CyberGo when you sign in to Windows.

### Lock screen

**Settings**, then **Security**, lets you set a password or a numeric PIN. Write down the recovery code when it is shown, because it is displayed only once.

### Notifications

**Settings**, then **Notifications**, is where you choose the sound, the monitor for the reminder window, its position on the screen, and whether it stays always on top. Use the preview to check the placement before a real reminder arrives.

### Update notices

The **Settings → General** toggle controls automatic update notices, and the same switch appears in **About**. Use **Check for updates** in About to download and install a release manually, even when notices are off. CyberGo checks the installer’s SHA-256 before setup starts. Leave **Run CyberGo** selected on the installer’s Finish screen to open the new version automatically.

---

## Building from source

```powershell
git clone https://github.com/CyberGems/CyberGo.git
cd CyberGo
npm install
npm run dev
```

### Available scripts

| Command | Purpose |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run lint` | Type-check the project without emitting files |
| `npm test` | Run the shared, renderer, and Electron tests |
| `npm run build` | Build the production renderer and Electron bundles |
| `npm run build:electron` | Run electron-builder with the default output directory |
| `npm run release:pre` | Run validation and build a versioned Windows NSIS installer |
| `npm run assets` | Regenerate the tray icon and the notification sound |

`npm run release:pre` places the artifacts in a unique temporary directory and prints the exact path when it finishes.

---

## Where your data lives

Everything is stored locally in a SQLite database managed by SQL.js, in your user data folder. CyberGo does not require an account and does not send your agenda to a server.

Because the data is local, it is worth taking a backup before importing a large CSV or trying a new alpha build. Backups are plain files you can copy anywhere.
