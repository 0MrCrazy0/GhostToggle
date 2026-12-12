<div align="center">
  <img src="assets/branding/ghosttoggle-social-preview.png" alt="GhostToggle — control your gaming presence from one simple Windows app" width="100%">
</div>

<div align="center">
  **A free Windows app for managing your gaming presence.**

  [Download the latest version](https://github.com/0MrCrazy0/GhostToggle/releases/latest) ·
  [Project website](https://0mrcrazy0.github.io/GhostToggle/) ·
  [Report a bug](https://github.com/0MrCrazy0/GhostToggle/issues)
</div>

---

## About GhostToggle

GhostToggle brings your gaming presence into one place. Manage supported apps individually or apply a shared status preset from the main window, Windows system tray, or optional phone remote on your home network.

- **Current version:** Under Construction
- **Platform:** Windows 10 and Windows 11 (64-bit)
- **Price:** Free
- **Download:** Windows installer from [GitHub Releases](https://github.com/0MrCrazy0/GhostToggle/releases/latest)

GhostToggle works with the applications installed on your PC. It does not ask for your account passwords or tokens, and it does not inject into or modify your games. Supported actions vary by application.

### Why GhostToggle is different

Most tools handle one platform or require Stream Deck hardware, tokens, or browser extensions. GhostToggle is a self-contained Windows tray app that:

- Controls **Steam** (official protocol), **Discord** (taught + smart clicks with safety bridge), **Xbox app**, and configurable launchers from one place
- Offers one-click shared presets *and* per-app control
- Adds away automation, screen blanking overlays, optional smart-TV wake, and a local phone remote
- Never asks for passwords or Discord/Steam tokens and never injects into games

It is designed to be the quiet daily driver you leave running so you stop thinking about presence management.

## Features

- **One-click status presets:** Set enabled apps to Online, Away / Idle, Invisible / Offline or Do Not Disturb where supported.
- **Individual app controls:** Change one app's status without changing the others.
- **Supported apps and launchers:** Built-in support for Steam, Discord and the Xbox app for Windows, plus configurable profiles for supported launchers such as Battle.net, EA app, Ubisoft Connect, GOG Galaxy and Riot Client.
- **System-tray controls:** Keep GhostToggle available from the Windows notification area for quick status and screen actions.
- **Away automation:** Optionally detect PC inactivity, apply your chosen status, blank your screens after a delay and restore your previous statuses when you return.
- **Manual Invisible / Offline blanking:** An independent option can blank your screens after your PC has been idle for your selected delay after you manually set Invisible / Offline.
- **Screen blanking:** Cover displays with a black overlay while keeping them connected to Windows.
- **Optional smart-TV controls:** Pair a compatible TV on your local network, use available power controls and optionally wake it when you return to your PC.
- **Optional phone remote:** Control GhostToggle from a phone on the same trusted home network.
- **Schedules and presets:** Save status combinations and schedule supported actions.

### Supported apps

GhostToggle includes support for Steam, Discord and the Xbox app for Windows, with configurable launcher profiles for Battle.net, EA app, Ubisoft Connect, GOG Galaxy and Riot Client. Some apps expose status controls differently and may require a one-time **Teach** setup. Xbox Game Bar is not a supported target; GhostToggle targets the Xbox app for Windows.

## Download and install

1. Open the [latest GhostToggle release](https://github.com/0MrCrazy0/GhostToggle/releases/latest).
2. In the **Assets** section, download the Windows installer named similar to `GhostToggle-Setup-6.0.0.0.exe` (the version number may change).
3. Open the downloaded installer and follow the setup steps.
4. Launch GhostToggle from the Windows Start menu or desktop shortcut.

You do **not** need Python, Git, Visual Studio or developer tools to install the published Windows installer. Most users should download the installer, not the source-code ZIP.

### Windows SmartScreen

The installer may be unsigned, so Windows SmartScreen can display a warning. Only continue if you intentionally downloaded the installer from the official GhostToggle GitHub Releases page and are comfortable running it. If you are unsure about the file or its source, cancel and do not run it. Never bypass a warning for an installer from an unknown source.

## Getting started

On first launch, follow the setup guide to choose the programs you want GhostToggle to manage and review the optional features. You can change these choices later in Settings.

1. **Choose apps:** Enable the apps and launchers you want GhostToggle to control.
2. **Review displays:** Check the screens Windows detects. Smart-TV discovery and control are optional.
3. **Configure automation:** Choose whether GhostToggle should react to PC inactivity, change your status, blank screens and restore your previous status when you return.
4. **Pair the phone remote (optional):** Enable it in **Settings → Phone remote** and scan its QR code from a phone on your trusted home network.

## Changing your status

Use **Set all at once** to apply a shared status to enabled apps, or use the controls on an individual app row to change only that app. The exact status choices depend on what each target application supports; GhostToggle uses the closest supported equivalent for a shared preset.

Some apps require one-time setup through **Teach**. Open the target app, choose **Teach** in GhostToggle, follow the on-screen instructions and save the action. If the target app changes its interface, you may need to teach that action again.

The system-tray menu provides quick access to supported status presets and other available actions. Its status indicators use these meanings: green = Online, yellow = Away / Idle, red = Busy / Do Not Disturb, purple = Invisible / Offline, orange = unknown or failed, and white = no status known yet.

## Automation and returning to your PC

In **Settings**, you can configure GhostToggle to detect when your PC has been idle, apply a selected status such as Away / Idle, blank your screens after a further delay, and restore your previous statuses when you return. You choose the delays and whether restoration happens automatically or asks you first.

This is separate from **Settings → Screens → Blank my screens when I manually set Invisible / Offline**. When enabled, successfully setting Invisible / Offline yourself starts an inactivity timer. Keyboard, mouse or controller activity resets that timer. Full-screen games and detected microphone calls defer blanking. This option is off by default and does not replace the automatic away settings.

## Screen blanking and smart-TV controls

Screen blanking places a black overlay over a display while leaving the monitor connected to Windows. It is not the same as turning off or disconnecting a monitor. Use the available **Show screens** controls, tray actions or configured return-from-blank behaviour to bring the picture back.

Compatible smart-TV controls are optional. Add and pair a TV you recognise and intend to control. Where supported, GhostToggle can send power commands; you can also enable **Wake my TV when I return to the PC** for a paired TV. Automatic wake depends on the TV model, its network settings, a correct MAC address where Wake-on-LAN is used, and the TV allowing network wake while off. A wake request being sent does not guarantee every TV will accept it.

## Phone remote

Enable the remote in **Settings → Phone remote**, save your settings and scan the QR code shown by GhostToggle. Your phone and PC should be on the same trusted home network, and GhostToggle must be running. Do not share the pairing QR code or expose the remote to the public internet through router port forwarding.

## Updates

Use **Check for updates** in GhostToggle or visit [GitHub Releases](https://github.com/0MrCrazy0/GhostToggle/releases). Download and run the installer attached to the latest release. GhostToggle is designed to retain your settings and taught actions when updating, but keeping a backup of important configuration is sensible.

## Troubleshooting and support

- **A status does not change:** Make sure the target app is installed, open and signed in. Check that its GhostToggle switch is enabled, then review the Activity area for details.
- **A taught action stops working:** The target app may have changed its interface. Run **Teach** again for the affected status.
- **The phone remote cannot connect:** Confirm both devices are on the same trusted Wi-Fi network, GhostToggle is running, and Windows Firewall permits access on your trusted Private network.
- **The TV does not wake:** Check that the TV is paired, **Wake my TV when I return to the PC** is enabled, the saved MAC address is correct where required, and the TV supports network wake while powered off.
- **Screens remain blank:** Use **Show screens** from the main window or system tray, or use the configured return-from-blank input action.

For help, [open a GitHub issue](https://github.com/0MrCrazy0/GhostToggle/issues). Include your GhostToggle version, Windows version, affected app or device, what you expected and what happened instead. If you attach diagnostics, review the archive first and remove anything you do not want to share publicly.

## Uninstall

Open **Windows Settings → Apps → Installed apps**, find **GhostToggle** and select **Uninstall**. Your personal settings and taught actions are stored separately under `%LOCALAPPDATA%\GhostToggle`. Remove that folder only if you also want to delete your saved configuration and taught actions.

---

<div align="center">
  **GhostToggle 6.0.0.0** · Free Windows utility
</div>
