# GhostToggle

**Take control of your gaming presence from one simple Windows app.**

GhostToggle is a free Windows desktop utility that helps you manage your online presence across Steam, Discord, the Xbox app and supported game launchers. Instead of opening each app and changing its status separately, you can use one clean interface, a system-tray menu, or an optional phone remote on your home network.

[**Download the latest GhostToggle installer**](https://github.com/0MrCrazy0/GhostToggle/releases/latest) · [Website](https://0mrcrazy0.github.io/GhostToggle/) · [Report a bug](https://github.com/0MrCrazy0/GhostToggle/issues)

- **Latest version:** 2.8.18
- **Platform:** Windows 10 and Windows 11 (64-bit)
- **Price:** Free
- **Installer:** `GhostToggle-Setup-x.y.z.exe` from the latest GitHub Release

> **New to GitHub?** You do not need the source code, Python, or a developer setup. Download the Windows `.exe` installer from the Releases page linked above.

### Latest release: 2.8.18

- **Reliable tray status indicators:** the Windows tray popup uses native coloured menu icons rather than emoji glyphs, so the status dots retain their intended colours. Green = Online, yellow = Away / Idle, red = Busy / Do Not Disturb, purple = Invisible / Offline, orange = unknown or failed, and white = no status known yet.
- **Manual Invisible / Offline screen blanking:** optionally blank your screens after your PC has genuinely been idle for your chosen delay. Keyboard, mouse and controller activity resets the timer; fullscreen games and detected microphone calls defer blanking. This is independent of automatic away blanking and is off by default.
- **More dependable Windows builds:** the developer build process now creates its package environment in a short path under `%LOCALAPPDATA%\GTBuild`, avoiding common Windows path-length failures when the source is extracted inside deeply nested folders.

---

## What does GhostToggle do?

GhostToggle gives you one place to manage supported apps and launchers:

- **Change several statuses together:** apply a shared Online, Away / Idle, Invisible / Offline or Do Not Disturb preset to the enabled apps that support it.
- **Control apps individually:** choose a status for one program without changing the others.
- **Use the system tray:** keep GhostToggle running in the Windows notification area and access quick actions without keeping the main window open.
- **Automate your away status:** optionally react when your PC has been idle, then restore your previous statuses when you return.
- **Create schedules and presets:** save combinations of statuses and schedule supported actions.
- **Manage your screens:** blank displays with a black overlay and show them again when you want. Optional compatible smart-TV controls are available.
- **Use your phone (optional):** pair a phone on your trusted home network to control GhostToggle remotely.

GhostToggle works with the applications installed on your PC. It does not ask for your account passwords or tokens, and it does not inject into or modify your games. Some apps expose status controls differently, so availability and setup steps vary by program.

## Download and install (Windows)

1. Open the official [GhostToggle Latest Release](https://github.com/0MrCrazy0/GhostToggle/releases/latest) page.
2. Find the **Assets** section for the newest release.
3. Download the file named like **`GhostToggle-Setup-2.8.18.exe`** (the version number may be newer). This is the Windows installer. You normally do not need the source-code ZIP.
4. When the download finishes, open your Downloads folder and double-click the installer.
5. If Windows asks for permission to make changes, check that the file came from the official GhostToggle GitHub release before continuing.
6. Follow the installer screens. Choose any optional shortcuts or startup options offered, then select **Install** and **Finish**.
7. Open **GhostToggle** from the Windows Start menu or the desktop shortcut, if you selected one.

**You do not need Python, Git, Visual Studio, or any programming tools to install the published `.exe`.**

### Windows SmartScreen / “Windows protected your PC”

GhostToggle's installer is currently not code-signed, so Windows SmartScreen may show a warning when you first run it. This warning can appear for unsigned or less commonly downloaded apps; it is not, by itself, proof that a file is malicious.

Only proceed if you intentionally downloaded the installer from this project's official [GitHub Releases page](https://github.com/0MrCrazy0/GhostToggle/releases/latest) and are comfortable running it. If you choose to continue, Windows may show **More info** followed by **Run anyway**. If you are unsure about the file or its source, cancel and do not run it. Never bypass a warning for an installer from an unknown website or third party.

## First launch and setup

On first launch, follow the setup guide to select the programs you want GhostToggle to manage and review the optional features. You can revisit settings later.

1. **Choose programs:** enable the apps and launchers you want to control.
2. **Review screens:** check the displays Windows detects. Smart-TV discovery and control are optional.
3. **Choose automation:** configure away/return behaviour if you want it. You can leave automation disabled and change it later.
4. **Phone remote (optional):** enable it only if you want to pair a phone on your trusted home network.

## Main features

### One-click status presets

Use **Set all at once** in the main window to apply a shared status to enabled programs. You can also set a status on an individual program row. The exact choices depend on what each target app supports; GhostToggle uses the closest supported equivalent for a shared preset.

### Supported apps and launchers

GhostToggle includes built-in support for Steam, Discord and the Xbox app for Windows, plus profiles for supported launchers such as Battle.net, EA app, Ubisoft Connect, GOG Galaxy and Riot Client. The available actions depend on each app's own interface and may require one-time setup. You can also add a custom launcher when it has a usable presence/status menu.

**Xbox note:** GhostToggle targets the normal Xbox app for Windows. Xbox Game Bar is a protected Windows overlay and is not a supported target.

### Teaching status actions

Some programs do not provide a direct status-control interface. For those apps, GhostToggle can learn the normal menu interaction through its **Teach** workflow. Open the target app, choose **Teach** in GhostToggle, follow the on-screen instructions, and save the action. If the target app changes its layout, you may need to teach that status again. Teaching records the interaction; it does not ask for your account password.

### System tray

Choose **Hide to tray** to keep GhostToggle available in the Windows notification area. Right-click its tray icon for quick status presets and other available actions. The popup shows a coloured status indicator beside each supported app, using native Windows menu icons (not emoji characters). The icon may be inside the small `^` hidden-icons menu beside the taskbar clock.

### Away automation and schedules

In **Settings**, you can optionally configure GhostToggle to respond when your PC has been idle, change selected statuses, blank screens after a delay, and restore your previous statuses when you return. You can also create schedules for supported status and screen actions. Automation is configurable; review the settings and choose the behaviour you want.

There is also a separate **Blank my screens when I manually set Invisible / Offline** option under **Settings → Screens**. When enabled, a successful manual Invisible / Offline change arms an inactivity timer. The screens blank only after the PC has had no keyboard, mouse or controller activity for the selected delay. Activity resets the timer, and fullscreen games or detected microphone calls defer blanking. Waking the screens lets the inactivity countdown start again. This option is off by default and does not change your automatic away settings.

### Screen blanking and optional TV controls

GhostToggle can cover a display with a black overlay and show it again later. **Blanking is not the same as turning off or disconnecting a monitor**: Windows and the display connection remain active. Use **Show screens**, the tray controls, or the available keyboard/mouse actions to restore the picture.

Compatible smart-TV discovery and controls are optional and intended for your local home network. TV capabilities vary by model; only add and control a TV you recognise and intend to use with this PC.

### Optional phone remote

The phone remote is hosted by GhostToggle on your PC. Pair it using the QR code in **Settings → Phone remote**. Your phone and PC need to be on the same trusted home network, and GhostToggle must be running. Do not share the pairing QR code or expose the remote to the public internet using router port forwarding.

## Updates

Use **Check for updates** in GhostToggle or visit the [GitHub Releases page](https://github.com/0MrCrazy0/GhostToggle/releases) to get a newer installer. Download the installer attached to the newest release and run it to update. The application is designed to retain your settings and taught actions when updating, but keeping a backup of important configuration is always sensible.

## Troubleshooting and support

- **A status does not change:** make sure the target app is installed, open and signed in; check that its GhostToggle switch is enabled; then review the Activity area for details.
- **A taught action no longer works:** the target app may have changed its interface. Run **Teach** again for the affected status.
- **The phone remote cannot connect:** confirm both devices are on the same home Wi-Fi, GhostToggle is running, and Windows Firewall permits access on your trusted Private network.
- **Screens remain blank:** use **Show screens** from the main window or tray, or move the mouse/press a key if the configured blanking mode supports that action.

For help, open [GitHub Issues](https://github.com/0MrCrazy0/GhostToggle/issues). Include your GhostToggle version, Windows version, which app is affected, what you expected to happen, and what happened instead. If you attach diagnostics, review the archive first and remove anything you do not want to share publicly.

## Uninstall

Open **Windows Settings → Apps → Installed apps**, find **GhostToggle**, and select **Uninstall**. If you also want to remove your saved user settings, review the GhostToggle data folder under `%LOCALAPPDATA%\GhostToggle` after uninstalling before deleting it.

## Source code and contributions

The source-code archive is intended for developers who want to inspect or build the project. It is not required for normal installation. If you are interested in contributing or reporting a problem, use the repository's Issues page and include clear reproduction steps.

---

**GhostToggle 2.8.18** · Free Windows utility
