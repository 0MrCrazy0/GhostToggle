Current release candidate: GhostToggle 8.0.0.64.

# GhostToggle

![GhostToggle social preview](assets/branding/ghosttoggle-social-preview.png)

**One-click presence control for Steam, Discord, Xbox and supported game launchers.**

GhostToggle lets you manage your gaming status from one Windows app, its system-tray menu, or an optional phone remote on your home network. Set each app individually or apply a shared status preset across enabled apps.

- **Current version:** 8.0.0.64
- **Windows:** Windows 10 and Windows 11 (64-bit)
- **Price:** Free
- **Website:** https://0mrcrazy0.github.io/GhostToggle/
- **Download:** [Latest Windows installer](https://github.com/0MrCrazy0/GhostToggle/releases/latest)

GhostToggle does not ask for your account passwords or tokens. It works with the installed applications on your PC and does not inject into or modify games.

## Download and install

1. Open [GitHub Releases](https://github.com/0MrCrazy0/GhostToggle/releases/latest).
2. Download `GhostToggle-Setup-8.0.0.64.exe` from the latest release.
3. Run the installer and follow the setup steps.
4. Launch GhostToggle from the Start menu or desktop shortcut.

No Python or development tools are required to install the release build. GhostToggle is currently unsigned; always download it from the official release page and make your own decision if Windows displays a security warning.

If Windows shows **"Windows protected your PC"**, click **More info**, then **Run anyway**. Only install builds downloaded from the official GhostToggle Releases page.

## First-time setup

The setup guide helps you choose which programs GhostToggle can control, review connected screens, configure optional away automation, and pair a phone remote if wanted. You can revisit these choices in Settings at any time.

Steam and Discord are ready to use on supported installations. Xbox Smart Control works without teaching by locating the Xbox profile menu; turn Xbox Smart Control off only if you want to use saved Xbox Teachings. Some other launcher status menus require one-time teaching: open the target app, choose **Teach** in GhostToggle, follow the on-screen instructions, then save the recorded action. Teaching records the status-menu interaction, not your password.

## Change your status

- Use **Set all at once** to apply Online, Away / Idle, Invisible / Offline or Do Not Disturb to enabled apps where supported.
- Use the status controls on an individual app row to change only that app.
- Add launchers from the main window. Disable a launcher to reveal its small red **Remove** button beside the switch; removal asks for confirmation and also removes that launcher’s saved teaching.
- Use the system-tray icon to open per-app status menus, saved presets, automation and screen controls. The tray also provides direct access to Settings, diagnostics, the log folder, updates and Quit.
- **Keyboard shortcuts:** customise Set all, Teach, Settings, Log and Setup guide in Settings → Keyboard shortcuts. Windows shortcuts can work while GhostToggle is in the tray; they can also be disabled there.
- Use the optional phone remote to change statuses from another device on the same trusted home network.

The available status names depend on each app. GhostToggle selects the closest supported equivalent when you use a shared preset. The tray menu displays a status dot beside each app: green for Online, yellow for Away / Idle, red for Busy / Do Not Disturb, purple for Invisible / Offline, orange for unknown or failed, and white when no status is known yet. The indicators refresh when you open the popup.

## Automation and screens

Settings let you choose what happens when you leave your PC, with separate first-stage, additional second-stage and screen-blank timing options. After the first inactivity delay, Steam changes to Away and Discord to Idle. After the additional delay, supported services change to Invisible / Offline; Xbox changes only in this second stage. Screen blanking uses a separate timer measured from the last mouse, keyboard or controller activity, so it can happen before or after either status stage. When you return, screens unblank, opted-in TVs receive their wake signal, and GhostToggle restores only statuses it changed. A status you manually changed while away is left alone.

Under **Settings → Screens**, you can also enable **Blank my screens when I manually set Invisible / Offline**. After a successful manual Invisible / Offline change, GhostToggle waits until the PC has been idle (no keyboard, mouse or controller activity) for the selected number of minutes. Activity resets the timer. This manual-Invisible option keeps its separate fullscreen/call safeguards, is independent of the automatic away blank timer, and is off by default. Waking the screens starts the inactivity countdown again.

Screen blanking places a black overlay over the display while keeping it connected to Windows; it is not the same as powering off a monitor. Optional smart-TV controls are available for supported TVs that you explicitly add and confirm.

## Share settings safely

Use **Share GhostToggle** in the main window to copy the official latest-release link for a friend. It does not send settings or diagnostics. Settings → Backup offers two different files. **Private backup** keeps this PC's TV/network details, app and custom launcher paths, display identifiers and custom preset names; it is plain, unencrypted JSON and must never be shared. **Share settings** creates a portable profile without those local details, pairing data or custom preset names. Importing a shared profile preserves the recipient's own TVs, launchers and phone-remote configuration. Teaching click anchors remain, but labels can contain target-app text; review before sharing and only import teachings from people you trust. Diagnostics redaction is best-effort; review before public posting.

## Phone remote

Enable it in **Settings → Phone remote**, save, then scan the displayed QR code. Pairing is intended for devices on the same trusted home network. Allow Windows Firewall access on your Private network only when appropriate. Do not port-forward the remote to the public internet or share its pairing QR code.

## Updates and support

Use **Check for updates** in GhostToggle or download the newest installer from [GitHub Releases](https://github.com/0MrCrazy0/GhostToggle/releases/latest). Your settings and taught actions are designed to remain in place when updating.

For help, click **Copy diagnostics** in the main window and attach the generated diagnostics archive when [opening an issue](https://github.com/0MrCrazy0/GhostToggle/issues). Review diagnostics before sharing them publicly.

## Uninstall

Open **Windows Settings → Apps → Installed apps**, select **GhostToggle**, then choose **Uninstall**. Your personal settings are stored separately under `%LOCALAPPDATA%\GhostToggle`; remove that folder only if you also want to delete your settings and taught actions.
