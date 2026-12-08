# GhostToggle

**Control your online presence across Steam, Discord, Xbox and supported game launchers — from one Windows app.**

GhostToggle lets you change one program at a time or apply a status preset across your enabled programs. You can use the main window, the Windows system-tray menu, or the optional phone remote on your home network.

- **Current source version:** 2.8.12
- **Operating system:** Windows 10 or Windows 11
- **Cost:** Free
- **Website:** https://0mrcrazy0.github.io/GhostToggle/
- **Downloads:** [Latest GitHub release](https://github.com/0MrCrazy0/GhostToggle/releases/latest)

GhostToggle does not ask for your Steam, Discord, Xbox or launcher passwords or account tokens. It changes presence through the official apps on your PC (Steam uses its status link). It does not modify or inject into your games.

---

## Download and install

1. Open [Releases · Latest](https://github.com/0MrCrazy0/GhostToggle/releases/latest).
2. Under **Assets**, download the file named `GhostToggle-Setup-x.y.z.exe` (use the newest version shown). You normally need only this installer.
3. When the download finishes, double-click the installer.
4. Follow the setup screens and choose whether you want a desktop shortcut or GhostToggle to start when you sign in.
5. Select **Install**, then **Finish**.

No Python installation or development tools are needed to install the release build.

### Windows security notice

Windows may display **“Windows protected your PC”** for an unsigned download. Only make your own decision about running it after checking that you downloaded it from this project's official GitHub Releases page. Do not bypass a warning for a file from an unknown source. GhostToggle is not code-signed.

---

## First-time setup

On first launch, GhostToggle opens a short setup guide. You can skip it and return later from **Settings → Setup guide**.

1. **Choose your programs.** Keep the checkboxes enabled for the apps whose status you want GhostToggle to control. Detected launchers can also be selected here.
2. **Review your screens.** The guide lists displays Windows currently reports. If you use a supported smart TV as a PC display, the guide may find it on your local network and offer it for you to confirm.
3. **Choose your automation.** Select **Use recommended** if you want the suggested away-and-return behaviour. You can change every setting later.
4. **Phone remote (optional).** Enable it if you want to control GhostToggle from a phone on the same home network. The guide displays a QR code for pairing.

### What the recommended defaults do

When selected, the recommended setup:

- waits until the PC has been idle for **10 minutes**;
- sets enabled programs to **Away / Idle**;
- blanks the screens **5 minutes after** the status change finishes; and
- restores your previous statuses when you return.

If you add a compatible TV during setup, the recommended option also enables turning that TV on when you sit down. These are settings you can change or turn off at any time.

---

## Using GhostToggle

### Set a status everywhere

At the top of the main window, use the **Set all at once** buttons:

- **Online** — set enabled programs to their online status where that program supports it.
- **Away / Idle** — use each program's matching away or idle status where available.
- **Invisible / Offline** — use the closest supported invisible or offline status.

You can also use **Do Not Disturb** with `Ctrl + 4`. The main preset shortcuts are `Ctrl + 1` (Online), `Ctrl + 2` (Away / Idle), `Ctrl + 3` (Invisible / Offline), and `Ctrl + 4` (Do Not Disturb).

The exact status available depends on the program. GhostToggle maps a shared preset to the closest status that each enabled program actually offers.

### Set one program only

1. Find the program under **Programs** in the main window.
2. Click the status button you want on that program's row.
3. Watch the **Activity** area for the result or an explanation if the action could not be completed.

Use the switch on a program's row to include or exclude it from the **Set all at once** presets and automatic status changes. The switch does not uninstall or close the program.

### Supported built-in programs

| Program | Available presence options | Setup |
|---|---|---|
| Steam | Online, Away, Invisible | Works without teaching. |
| Discord | Online, Idle, Do Not Disturb, Invisible | Smart mode normally works automatically. Teaching is available as a backup. |
| Xbox app for Windows | Appear Online, Appear Offline | Install the Xbox app from Microsoft Store, sign in, then teach the two status actions. |

**Important:** GhostToggle controls the normal Xbox app window. Xbox Game Bar is a protected Windows overlay and is not a supported target.

### Add another game launcher

1. Click **＋ Add a launcher** above the program list.
2. Choose a detected launcher profile, or add another program that has its own presence/status menu.
3. Follow the instructions shown for that launcher.
4. Teach the statuses you want GhostToggle to use.

Built-in launcher profiles include Battle.net, EA app, Ubisoft Connect, GOG Galaxy and Riot Client. Other apps can be added as a custom launcher if they provide a status menu. Epic Games Launcher and Rockstar Games Launcher are not offered as built-in profiles because their launchers do not provide the required standalone presence setting.

---

## Teaching a status

Some programs do not provide a supported status command, so GhostToggle learns the clicks you normally make in that program.

1. Open the target program and make sure you are signed in.
2. In GhostToggle, click **Teach** on that program's row, or click **Teach a status** at the bottom of the main window.
3. Choose the program and the status you want to teach.
4. Follow the on-screen teaching panel. GhostToggle brings the target program forward and records the clicks you make while you navigate to the status option.
5. When you have finished the normal status-selection action, return to the teaching panel and click **Done**.
6. If you clicked the wrong place, use **Undo last click**. Use **Cancel** to abandon the teaching session.

Teach each required status once. If the app changes its layout or moves its status menu, teach that status again. Teaching records UI locations/actions; it does not collect your account password.

**Xbox note for 2.8.11 and later:** GhostToggle remembers the Xbox state it last set instead of trying to read back a status that the Xbox app does not reliably expose. If the Xbox app and GhostToggle's remembered state get out of sync, use **“Xbox shows the opposite? Fix it”** on the Xbox row to resynchronise the remembered state. This correction changes GhostToggle's remembered state; it does not click the Xbox app.

---

## Windows system tray

Use **Hide to tray** to keep GhostToggle running without its main window. Find its icon in the notification area at the right side of the taskbar (the `^` arrow may hide it).

Right-click the tray icon to access the status presets and other quick actions, including screen blanking/showing and automation controls. You do not need to keep the main window open for tray actions to work.

---

## Automatic status changes and schedules

Open **Settings** to configure optional automation.

### When I leave my PC

You can choose to have GhostToggle detect inactivity and set enabled programs to **Away / Idle**, **Invisible / Offline**, or **Do Not Disturb** after your chosen idle period. You can choose which programs are included.

You can also choose to blank the screens a number of minutes after the status change has finished. When you return, GhostToggle can restore your previous statuses automatically or ask you first. Automatic actions wait while a real full-screen game is running; they do not send fake keystrokes to your game.

### Schedule

Schedules are off until you enable them. Add rules for selected days and times to:

- set a status preset for all programs or a selected program;
- turn a paired TV on;
- blank the screens; or
- show the screens again.

A scheduled action that needs UI clicks may wait until you are no longer actively using the mouse, or you can choose **Do it now** when offered. Save your rules in Settings.

### Saved presets

You can save your current combination of per-program statuses as a named preset in Settings, then apply it from the main window or tray menu. This is useful when different programs need different statuses.

---

## Screens and optional TV controls

GhostToggle can cover a display with a black blanking overlay while leaving the display connected to Windows. Use **Blank** to hide the picture and **Show** to restore it. **Blank all screens now** is available in Settings, and the tray menu also has screen controls.

Blanking is not the same as putting a monitor to sleep: the PC and display connection remain active. Move the mouse, press a key, use **Show screens**, or use the tray/phone controls to bring the picture back.

If you use a supported smart TV as a display, open **Settings → Screens** and use **Find my TV**. Confirm only the TV that is actually connected to this PC. TV support is optional and stays inactive unless you add a TV. GhostToggle checks the capabilities of the selected TV and only shows power controls that it can use. Wake-on-LAN requires a known MAC address and the TV's own network-wake setting to allow it.

TV discovery and control are intended for your local home network. Not every TV supports every power command. If a TV cannot be switched off over the network, use screen blanking instead.

---

## Control GhostToggle from your phone (optional)

The phone remote is served directly by GhostToggle on your PC. It is intended for devices on the **same trusted home Wi-Fi/network**; it is not a cloud service and is not available when GhostToggle is not running on the PC.

1. On the PC, open **Settings → Phone remote**.
2. Enable **Phone remote** and click **Save**.
3. Scan the QR code with your phone's camera, or type the local address shown in Settings into your phone's browser.
4. Approve the pairing request on the PC if prompted.
5. Add the page to your phone's home screen if you want an app-like shortcut.

If Windows Firewall asks whether GhostToggle can communicate on the network, allow it on your **Private network** only if this is your trusted home network. Do not expose the remote by port-forwarding it to the internet.

### Phone remote limitations and tips

- Your phone and PC must be on the same home network. Guest Wi-Fi or router client isolation may prevent them from communicating.
- If the PC's local network address changes, scan the new QR code again and update the home-screen shortcut.
- The remote cannot wake a sleeping or powered-off PC because the remote is hosted by GhostToggle on that PC. Wake-on-LAN for the PC itself must be configured separately in Windows/BIOS and is not performed by the phone remote.
- Manage paired devices in **Settings → Phone remote → Paired phones**. Remove a phone there if you no longer want it paired.
- The remote uses the local network address shown by GhostToggle. Do not share its pairing QR code or paired-device URL with people you do not trust.

---

## Updates

GhostToggle can check the configured GitHub releases repository for updates.

- Click **Check for updates** in the main window, or open **Settings → Updates** and click **Check now**.
- The optional daily check only notifies you; it does not install an update by itself.
- You can install an available update from the prompt or download the latest installer from [GitHub Releases](https://github.com/0MrCrazy0/GhostToggle/releases/latest).
- Installing a newer version is designed to keep your settings and taught actions.

---

## Troubleshooting

### A status did not change

1. Make sure the target app is installed, open and signed in.
2. Make sure its switch in GhostToggle is enabled.
3. Read the **Activity** area in the main window for the program-specific result.
4. For Xbox and launchers, use **Teach** to record the current status-menu clicks again if the app's interface has changed.
5. For Discord, smart mode normally detects the status menu automatically; teaching is available if it stops working.

### Xbox appears out of sync

On the Xbox row, click **Xbox shows the opposite? Fix it** only when the Xbox app visibly shows the opposite of the state GhostToggle remembers. This synchronises GhostToggle's remembered state without making another click in Xbox. If the taught action itself no longer opens the right menu, teach the Xbox statuses again.

### Phone remote will not connect

- Confirm GhostToggle is running on the PC.
- Confirm both devices are on the same home Wi-Fi (not mobile data or guest Wi-Fi).
- Check that Windows Firewall allowed GhostToggle on the Private network.
- Check whether the router has client/AP isolation enabled.
- If the PC address changed, use the new QR code in Settings.

### Screens stay blank

Move the mouse or press a key at the PC, or use **Show screens** from GhostToggle or the tray. You can also press `Esc` to dismiss a manual blank overlay.

### Send diagnostics when asking for help

1. Open the main GhostToggle window.
2. Click **Copy diagnostics**.
3. Attach the diagnostics ZIP created on your Desktop when opening an issue.

Diagnostics help identify the app version, Windows/display environment and recent errors. Review the archive before sharing it and do not post personal information publicly.

For bugs and support, use the [GitHub Issues page](https://github.com/0MrCrazy0/GhostToggle/issues). Include your GhostToggle version, Windows version, the program affected, what you expected, what happened, and the diagnostics ZIP if appropriate.

---

## Uninstall

Open **Windows Settings → Apps → Installed apps**, find **GhostToggle**, and select **Uninstall**. Your personal settings are stored separately under your Windows user profile; if you want to remove those too, review and delete the GhostToggle data folder under `%LOCALAPPDATA%\GhostToggle` after uninstalling.

---

## Version 2.8.12

The 2.8.12 update fixes a case where setting a status from the phone while screens were blanked could briefly restore and then re-blank the screens, interrupting the remaining status actions. A manual status change from the phone, main window or tray now ends blank mode and restarts the normal idle timer. The full-screen-game guard also ignores GhostToggle's own blanking windows while continuing to wait for real full-screen games.

For the latest release notes, open the [GitHub Releases page](https://github.com/0MrCrazy0/GhostToggle/releases).
