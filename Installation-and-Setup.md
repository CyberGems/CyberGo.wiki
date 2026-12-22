**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 4 GB |
| **Disk space** | ~150 MB |
| **Runtime** | None (Electron bundles all dependencies) |
| **Privileges** | Standard user |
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

On the first launch, CyberGo opens a three-step wizard:

1. **Welcome**: choose the interface language, visual theme and accent tint
2. **Reminders & quick capture**: choose where reminder popups appear and whether they play a sound
3. **Ready**: quick tips for global capture (`Alt+G`), the lock screen and the system tray

Use **Skip** or `Esc` to finish early. The main window then opens with an empty agenda and a Quick Add field ready to use, followed by a short animated tip that explains how to pin the tray icon. To reopen the guide, use **Settings → General → Welcome guide → Show welcome guide**.

---

## Optional setup

### Start with Windows

**Settings**, then **General**, enables launching CyberGo when you sign in to Windows.

### Start minimized

With **Start with Windows** enabled, **Settings → General → Start minimized** opens CyberGo in the tray instead of the window when Windows starts it at sign-in. It is on by default. Manual launches always show the window, and the setting is hidden while Start with Windows is off.

### Lock screen

**Settings**, then **Security**, lets you set a password or a numeric PIN. Write down the recovery code when it is shown, because it is displayed only once.

### Reminders

**Settings**, then **Reminders**, is where you choose the sound, the monitor for the reminder window, its position on the screen, and whether it stays always on top. Use the preview to check the placement before a real reminder arrives.

### Update notices

**Settings → General → Update notifications** controls automatic notices. **About** checks for updates on demand and shows the result, even when notices are off. Reopen a pending notice from the title bar.

1. The floating notice previews the release notes. Choose **View on GitHub**, **Skip version**, **Later**, or **Update now**.
2. After you choose **Update now**, the notice shows download progress. You can continue in the background or cancel the download.
3. CyberGo verifies the installer’s SHA-256 checksum. When the update is ready, choose **Later** or **Restart to update**. Leave **Run CyberGo** selected on the installer’s Finish screen to open the new version.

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
| `npm run release:pre` | Run validation and build the Windows NSIS installer and portable executable in a temporary directory |
| `npm run release:check` | Compare a published release's checksums with the uploaded files |
| `npm run assets` | Regenerate the tray icon and the notification sound |

`npm run release:pre` places both artifacts in a unique temporary directory and prints the exact path when it finishes.

### Verifying a published release

`npm run release:check -- {version-tag}` checks one tag; with no tag it checks the newest published release.

The command reads `SHA256SUMS.txt` from the release and compares each hash with the SHA-256 that GitHub computed for the uploaded file. A download that would not match its published checksum fails the command.

The release workflow runs the same check after uploading the assets, so a mismatch stops the release before the draft is published.

A local build is not byte-identical to the published one, because Electron builds are not reproducible. Always verify against the published assets, never against your own build.

---

## Where your data lives

Everything is stored locally in a SQLite database managed by SQL.js, in your user data folder. CyberGo does not require an account and does not send your agenda to a server.

Because the data is local, it is worth taking a backup before importing a large CSV or trying a new alpha build. Backups are plain files you can copy anywhere.
