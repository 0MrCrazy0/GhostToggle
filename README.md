# Stats-UI

**Set your Steam, Discord, Xbox and game-launcher status with one click.**
Online, Away, Invisible or Do Not Disturb, for every program at once, from one window or the tray icon.

- **Steam**: works straight away, nothing to set up.
- **Discord**: works straight away. Stats-UI finds your avatar and the words *Online, Idle, Do Not Disturb,
  Invisible* on screen. If you teach a status, your clicks are replayed exactly in the order you did them.
  It never clicks when two places show the same word. It works from any starting status, even when Discord adds
  a notice to the popup, and does nothing when the status is already set.
- **Xbox app** and **launchers** (Battle.net, EA app, Ubisoft Connect, GOG Galaxy, Riot Client): you show
  Stats-UI your clicks once, and it repeats them for you.
- **Progress window**: shows each program, the time left and a Cancel button, and says why anything failed,
  with a fix button.
- **Optional, off until you switch it on:**
  - *When I'm away*: sets Away after a few idle minutes and restores your status when you're back.
  - *Schedule*: for example, weekdays at 23:00 → Invisible.
  - *Phone remote*: scan a QR code to set your status from your phone on your home Wi-Fi.
- **Tray menu**: change your status from the icon next to the clock, without opening a window. The current status is marked.
- **Fast and gentle**: no fixed pauses; buttons are pressed without moving your mouse where the program allows
  it, otherwise the pointer is put straight back.
- **Terms-of-Service friendly**: only clicks in the official apps on your PC - no account tokens, no unofficial
  APIs, no self-bots.
- **Multi-monitor friendly**: works with programs on any screen, at any size or scaling.

Windows 10 / 11 only. Free, MIT license.

---

## Download & install

You don't need Python, compiling or any other tools. The installer is stored in this repository in a few
pieces, because GitHub only allows files up to 25 MB. One click puts it back together.

1. **[Download Stats-UI (ZIP)](https://github.com/0MrCrazy0/status/archive/refs/heads/main.zip)**
   *(or on the repository page: green **Code** button > **Download ZIP**).*
2. Right-click the ZIP, choose **Extract All...**, then click **Extract**.
3. In the extracted folder `status-main`, double-click **`JOIN_AND_INSTALL.bat`**.
   It joins the pieces, checks they are complete and undamaged, and starts the installer.
4. Click **Next** > **Install** > **Finish**. No administrator password is needed.

> **"Windows protected your PC"?** Click **More info**, then **Run anyway**. This appears for any new program
> that isn't code-signed. Signing costs money every year.

## First start (about 2 minutes)

1. A short setup guide opens. Tick the programs you use.
2. **Steam**: nothing to do.
3. **Discord**: nothing to do (smart mode). If it doesn't work for you, teach the status once (see 5).
4. **Xbox**: install the free **Xbox** app from the Microsoft Store and sign in once. Xbox Game Bar can't be
   used, because Windows protects it from other programs.
5. **Xbox and launchers**: teach each status **once**.
   1. Press **Teach** next to the status. The program comes to the front and a small panel appears.
   2. Click the way you normally change your status. In Discord: your avatar, the row showing your current
      status, the new status, then your avatar again to close it. In Xbox: your profile picture, *Appear
      offline* (or *online*), then the minimise button.
   3. Press **Done**.
6. Press **Test** to check it works.
7. To add Battle.net, EA app, Ubisoft Connect, GOG Galaxy or Riot Client, use **+ Add a launcher** in the main
   window. *(Epic Games and Rockstar aren't offered: their launchers have no status option.)*

**Every day:** use the big **All Online / All Away / All Invisible / Do Not Disturb** buttons, or right-click the
tray icon. To stop a change halfway, press **Cancel** in the progress window or move the mouse into a corner of
the screen.

**Phone remote:** Settings › Phone remote › tick it › Save, then scan the QR code. Windows asks once about the
firewall: tick **Private networks** only and click **Allow**. The page works only on your home network, and only
with the secret code in its address.

## Updating

Download the ZIP again and run `JOIN_AND_INSTALL.bat`. The new version installs over the old one, and your
settings and taught clicks are kept.

## Building it yourself (optional)

Players never need this: the installer above is ready to use. Developers can build it from the source code with
64-bit Python 3.11–3.13 and `build.bat`.

## Problems?

- **Something doesn't work:** click **Copy diagnostics** in the main window. A zip appears on your Desktop
  (no passwords in it). [Open an issue](https://github.com/0MrCrazy0/status/issues) and attach it.
- **"Xbox Game Bar is open on top":** close Game Bar (Esc or Win+G). Stats-UI uses the Xbox app instead.
- **Discord status not found:** teach it once (**Teach** next to the status). From then on Stats-UI replays
  exactly your clicks.
- **"... runs as administrator":** start that launcher normally, or use the **Run as administrator** button
  Stats-UI offers.
- **`JOIN_AND_INSTALL.bat` says a part is missing or damaged:** download the ZIP again and extract *all* files
  into one folder.
- **Uninstall:** Windows Settings > Apps > Installed apps > Stats-UI > Uninstall.

---

Website: **https://0mrcrazy0.github.io/status/**
