# Getting Started with Windows

This page explains how to install Sonorium on a Windows PC or Windows Server, from the download to Sonorium's web page open in your browser, and how to use the tray icon and the settings window. When you're done, [What's next](#whats-next) sends you to the Sonorium documentation to turn on speakers and play your first channel.

Other ways to run Sonorium: [Home Assistant app](Getting-Started-Home-Assistant) · [Docker](Getting-Started-Docker) · [Compare them](Getting-Started)

The Windows app runs Sonorium on a Windows PC or Windows Server, with no Home Assistant needed. It has three parts:

- **Sonorium**: the program that mixes the themes and streams them to your speakers. It runs in the background and has no window; you use it through its web page.
- **The tray icon**: the Sonorium icon by the clock. Its menu starts, stops and opens Sonorium, and its settings window holds the settings that decide how Sonorium runs on this PC: the port, the folders, the connections and updates.
- **The updater**: finds a new version on GitHub, installs it and starts everything again.

Think of Sonorium as an engine and the tray icon as its dashboard: the dashboard starts and stops the engine and shows how it's running, but what plays is chosen in Sonorium's web page.

## Contents

1. [Requirements](#requirements)
2. [For me only, or for all users?](#for-me-only-or-for-all-users)
3. [Installing](#installing)
4. [The first start](#the-first-start)
5. [The tray icon and its menu](#the-tray-icon-and-its-menu)
6. [The settings window](#the-settings-window)
7. [Starting, stopping and restarting](#starting-stopping-and-restarting)
8. [Switching between a service and "When I sign in"](#switching-between-a-service-and-when-i-sign-in)
9. [Changing the port](#changing-the-port)
10. [Moving the themes or data folder](#moving-the-themes-or-data-folder)
11. [Checking for and installing updates](#checking-for-and-installing-updates)
12. [Reading the logs](#reading-the-logs)
13. [Linking the Sonorium app on your phone](#linking-the-sonorium-app-on-your-phone)
14. [Uninstalling](#uninstalling)
15. [Troubleshooting](#troubleshooting)
16. [What's next](#whats-next)

---

## Requirements

- Windows 10 version 2004 or later, Windows 11, or Windows Server 2025; 64-bit.
- About 335 MB of free disk space (the installer shows the exact amount).
- Speakers on the same network as the PC: Google Cast, Sonos, DLNA, AirPlay, LinkPlay or HEOS. Sonorium finds them on the network.
- Home Assistant and an MQTT broker are optional. With Home Assistant connected, Sonorium can also play to Home Assistant's speakers and use its floors and areas.

Nothing else needs installing: the installer brings everything Sonorium needs, including its copy of Python, and doesn't change any Python already on the PC.

---

## For me only, or for all users?

The installer asks this first. The choice decides where Sonorium is installed and how it can run.

| | Install for me only | Install for all users |
|---|---|---|
| Administrator permission | Not needed | Needed once, to install |
| Installed in | `%LOCALAPPDATA%\Programs\Sonorium` | `C:\Program Files\Sonorium` |
| Sonorium runs | While you're signed in to Windows | While you're signed in, or as a Windows service |
| Updates | Install without a prompt | Install without a prompt |
| Firewall | Windows asks to allow it the first time | Allowed by the installer |

**As a Windows service**, Sonorium starts with Windows, before anyone signs in, and keeps playing when you sign out. Pick this for a PC that plays sound around the clock, such as a PC in a closet or a home server. A service is like the heating in a building: it runs whether or not anyone is in the room.

**When I sign in** starts Sonorium when you sign in to Windows and stops it when you sign out. Pick this for a PC you use every day, where Sonorium only needs to play while you're there.

You can switch between the two later on the **General** page, as long as Sonorium is installed for all users.

---

## Installing

1. Open the [Releases page](https://github.com/synssins/sonorium/releases) and download `Sonorium-Setup-<version>.exe` from the newest release.
2. Run the downloaded file.

The installer isn't signed yet. Windows SmartScreen may show **Windows protected your PC**: click **More info**, then **Run anyway**.

### Install for me only

![Click Install for me only](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-me-1.png)

**1:** Click **Install for me only (recommended)**.

![Accept the agreement, then Next](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-me-2.png)

**2:** Click **I accept the agreement**.

**3:** Click **Next**.

![The install folder, then Next](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-me-3.png)

The installer shows where Sonorium will be installed: `%LOCALAPPDATA%\Programs\Sonorium`.

**4:** Click **Next**.

![The tasks, then Next](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-me-4.png)

**Start Sonorium when I sign in to Windows** is ticked: Sonorium and the tray icon start each time you sign in. Leave it ticked unless you prefer to start Sonorium from the Start menu.

**5:** Click **Next**.

![Click Install](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-me-5.png)

**6:** Click **Install**.

![Click Finish](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-me-6.png)

**7:** Leave **Start Sonorium** ticked and click **Finish**.

### Install for all users, as a service

![Click Install for all users](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-all-1.png)

**1:** Click **Install for all users**.

**2:** Windows asks for administrator permission: click **Yes**.

![Accept the agreement, then Next](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-all-2.png)

**3:** Click **I accept the agreement**.

**4:** Click **Next**.

![The install folder, then Next](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-all-3.png)

Sonorium is installed in `C:\Program Files\Sonorium`.

**5:** Click **Next**.

![Tick the service, then Next](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-all-4.png)

**6:** Click **Run Sonorium as a Windows service (starts with Windows, before anyone signs in)**.

**7:** Click **Next**.

![Click Install](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-all-5.png)

**8:** Click **Install**.

![Click Finish](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-install-all-6.png)

**9:** Leave **Start Sonorium** ticked and click **Finish**.

The installer also sets up:

- the **Sonorium** service, which you, the user who installed it, can start and stop without administrator permission;
- Windows Firewall rules that let speakers and phones on your network reach Sonorium;
- a scheduled task, **Sonorium Update**, that installs updates without asking for administrator permission each time.

To install for all users without the service, leave step 6 out.

---

## The first start

When the installer finishes, the Sonorium icon appears in the notification area by the clock. Windows puts a new icon with the hidden icons, behind the **^** arrow, until you drag it onto the taskbar.

A new Sonorium needs its first account:

![Show the hidden icons, then right-click the Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-1.png)

**1:** Click the **^** arrow by the clock. The hidden icons open.

**2:** Right-click the Sonorium icon.

![Click Open Sonorium](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-open.png)

**3:** Click **Open Sonorium**. Your browser opens Sonorium's web page.

**4:** Create the admin account Sonorium asks for. This account signs you in to Sonorium's web page from any device on your network.

Sonorium copies its bundled themes into the themes folder on the first start, so there is something to play straight away. What to do next in the web page is in [What's next](#whats-next).

---

## The tray icon and its menu

**Click** the Sonorium icon to open the settings window. **Right-click** it for the menu.

![The tray menu](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-menu.png)

**A. Status:** the dot and the first line show whether Sonorium is running, starting or stopped. The second line shows how many channels are playing and the address of the web page on this PC.

**B. Open Sonorium:** opens Sonorium's web page in your browser.

**C. Settings…:** opens the settings window on the **Status** page.

**D. Restart Sonorium:** stops Sonorium and starts it again.

**E. Stop Sonorium:** stops Sonorium; speakers stop playing. While Sonorium is stopped, this item reads **Start Sonorium**.

**F. Check for updates…:** opens the **Updates** page and checks GitHub for a newer version. A dot next to it means an update is waiting.

**G. Logs…:** opens the **Logs** page.

**H. Help:** opens Sonorium's documentation.

**I. Quit:** stops Sonorium, the service too when it runs as one, and removes the tray icon. To start again, open **Sonorium** from the Start menu.

---

## The settings window

What Sonorium plays, and on which speakers, is set in Sonorium's web page; this window covers how Sonorium runs on this PC.

### Status

![The Status page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-status.png)

**A.** Whether Sonorium is running, its version, the address of its web page on this PC, and how long it has been running.

**B. Open Sonorium**, **Restart** and **Stop**: as in the tray menu. While Sonorium is stopped, **Stop** reads **Start**.

**C. Channels playing:** each playing channel and its theme. **Open Status page** opens Sonorium's web page.

**D. Home Assistant** and **MQTT:** whether Sonorium is connected, and to which address. **Not set up** means no address is saved on the **Connections** page.

**E. Updates:** the result of the last check. **Check now** checks again.

### General

![The General page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-general.png)

**A. Run Sonorium as:** **A service** or **When I sign in** (see [For me only, or for all users?](#for-me-only-or-for-all-users)). The shield means Windows asks for administrator permission when you change it. How to switch: [Switching between a service and "When I sign in"](#switching-between-a-service-and-when-i-sign-in).

**B. Start Sonorium when I sign in to Windows:** on by default. When Sonorium runs as a service, this reads **Show this tray icon when I sign in to Windows**: the service starts with Windows, and this switch decides whether the tray icon appears.

**C. Open Sonorium in my browser when it starts:** off by default. When on, Sonorium's web page opens each time the tray icon starts and Sonorium is ready.

**D. Port:** the network port of Sonorium's web page and of the streams speakers play: `8008` by default. The line under it shows the address other devices use. Change it only when another program already uses 8008: [Changing the port](#changing-the-port).

**E. Stream address for speakers:** **Automatic** by default: Sonorium works out the address speakers use to fetch its streams. Type an address, such as `http://192.0.2.10:8008`, only when speakers can't reach the PC by the address Sonorium picks, for example on a PC with several network adapters. Sonorium restarts to use it.

**F. Channels:** how many channels can play at the same time, from 1 to 10: 6 by default. Each playing channel uses some of the PC's processor. Sonorium restarts to use it.

### Folders

![The Folders page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-folders.png)

**A. Themes:** the folder of theme folders, one folder per theme. Per user: `Music\Sonorium`. As a service: `C:\ProgramData\Sonorium\Themes`.

**B. Settings and data:** channels, playlists, speakers, plugins and accounts. Per user: `Documents\Sonorium`. As a service: `C:\ProgramData\Sonorium\Data`.

**C. Logs:** Sonorium's log files, one per day, kept for 7 days. Per user: `%LOCALAPPDATA%\Sonorium\Logs`. As a service: `C:\ProgramData\Sonorium\Logs`.

**D. Program:** where Sonorium is installed.

**Browse…** moves a folder (see [Moving the themes or data folder](#moving-the-themes-or-data-folder)). **Open** shows the folder in File Explorer.

### Connections

![The Connections page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-connections.png)

A field is saved when you click away from it or press Tab; Sonorium then restarts to use it.

**A. Use Home Assistant:** on, Sonorium plays to Home Assistant's speakers and uses its floors and areas. Off removes the saved address and token.

**B. Address:** Home Assistant's address, for example `http://homeassistant.local:8123`.

**C. Access token:** a long-lived access token from your Home Assistant profile (in Home Assistant: your profile, **Security**, **Long-lived access tokens**, **Create token**). Windows encrypts it for the account Sonorium runs as. After saving, the box shows dots instead of the token; leaving it empty keeps the saved token. **Test** tries the address and token as typed, without saving them.

**D. Use MQTT:** on, Sonorium's channels appear in Home Assistant, for dashboards and automations.

**E. Broker:** the MQTT broker's address and port (`1883` by default).

**F. Username and password:** the broker login. The password is encrypted like the access token. **Test** tries the values as typed.

**G. Find speakers on this network:** on by default. Sonorium looks for Google Cast, Sonos, DLNA, AirPlay, LinkPlay and HEOS speakers on the network. Changing it restarts Sonorium.

### Updates

![The Updates page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-updates.png)

**A.** Shown when a new version is waiting. **Update now** installs it; **Later** hides the notice until a newer version is out.

**B. Last checked** and **Check now:** when GitHub was last asked for a new version.

**C.** What the new version changes.

**D. Check for updates automatically:** on by default. Sonorium checks 30 seconds after the tray icon starts, then every 6 hours, and shows a Windows notification when a new version is out.

**E. Install updates automatically:** off by default. When on, a new version installs as soon as it's found.

**F. Update channel:** **Stable** gets the releases. **Preview** also gets test versions, which have new features first and may have problems.

How an update installs: [Checking for and installing updates](#checking-for-and-installing-updates).

### Logs

![The Logs page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-logs.png)

**A. Search:** shows only the lines containing what you type.

**B. All**, **Warnings**, **Errors:** shows all lines, warnings and errors, or errors only.

**C. Copy:** copies the selected lines, or every line shown when none is selected. **Save…** saves the lines shown to a file. **Open folder** opens the logs folder.

**D.** Today's log, following new lines as Sonorium writes them.

### About

![The About page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-console-about.png)

The version, how Sonorium runs, **Copy version** (for a bug report), and links to the documentation, to GitHub issues, to the License and to the Third-party notices.

---

## Starting, stopping and restarting

### From the tray icon

![The Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-icon.png)

**1:** Right-click the Sonorium icon.

![Click Restart Sonorium](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-restart.png)

**2:** Click **Restart Sonorium**, **Stop Sonorium** or, when stopped, **Start Sonorium**.

The first line of the menu shows the result: **Sonorium is running**, **Sonorium is starting** or **Sonorium is stopped**.

### When the tray icon isn't there

**1:** Open the **Start** menu.

**2:** Type **Sonorium**.

**3:** Click **Sonorium**. The tray icon appears and starts Sonorium if it isn't running.

Keyboard: press the Windows key, type `Sonorium`, then press Enter.

### As a service, from Windows

Windows' **Services** app (press the Windows key, type `services`, press Enter) lists the service as **Sonorium**, with **Start**, **Stop** and **Restart**. It does the same as the tray menu.

---

## Switching between a service and "When I sign in"

Sonorium must be installed for all users. Your channels, themes and settings come across; the Home Assistant access token and the MQTT password don't, because Windows encrypts them for one account. Type them again on the **Connections** page after switching.

![The Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-icon.png)

**1:** Click the Sonorium icon. The settings window opens.

![General, then the run mode](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-general-switch.png)

**2:** Click **General**.

**3:** Under **Run Sonorium as**, click **A service** or **When I sign in**.

**4:** Windows asks for administrator permission: click **Yes**.

Sonorium stops, switches and starts again. **About** shows the new mode.

---

## Changing the port

![The Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-icon.png)

**1:** Click the Sonorium icon. The settings window opens.

![General, then the Port box](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-general-port.png)

**2:** Click **General**.

**3:** Click the **Port** box and type the new port, from 1 to 65535.

**4:** Press Enter. Sonorium restarts on the new port.

Sonorium's web page is then at `http://localhost:<port>` on this PC and at the address under **Port** from other devices. Firewall rules from an all-users install follow the change.

---

## Moving the themes or data folder

![The Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-icon.png)

**1:** Click the Sonorium icon. The settings window opens.

![Folders, then Browse](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-folders-browse.png)

**2:** Click **Folders**.

**3:** Click **Browse…** next to **Themes** or **Settings and data**.

**4:** Choose the new folder and click **Select Folder**.

Sonorium stops, moves the folder's contents to the new place, and starts again. As a service, the service is given access to the new folder. A network share needs its address (`\\server\share`), not a drive letter: a service can't see drive letters mapped by a user.

---

## Checking for and installing updates

### Checking and installing

![The Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-icon.png)

**1:** Right-click the Sonorium icon.

![Click Check for updates](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-updates.png)

**2:** Click **Check for updates…**. The **Updates** page opens and checks GitHub.

![Click Update now](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-updates-now.png)

**3:** When a new version is listed, click **Update now**.

What happens next:

- The tray icon and the settings window close, and Sonorium stops.
- The update downloads and installs in the background, without asking for administrator permission. The download is checked against the checksum GitHub publishes for it before anything runs.
- Sonorium and the tray icon start again on the new version. **About** shows it.

A Windows notification, **Sonorium &lt;version&gt; is available**, also offers **Update now** when the automatic check finds one.

### Stable or Preview

**Stable** gets releases. **Preview** also gets test versions: they have new features first and may have problems. A test version follows **Preview** until you choose **Stable** on the **Updates** page.

### If an update doesn't install

The updater writes what it did to `Updater-<date>.log` in the logs folder; for an all-users install, the update task writes to `C:\ProgramData\Sonorium\Updates\updater.log`.

---

## Reading the logs

![The Sonorium icon](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-icon.png)

**1:** Right-click the Sonorium icon.

![Click Logs](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-tray-logs.png)

**2:** Click **Logs…**.

![Click Errors](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/windows-logs-errors.png)

**3:** Click **Errors** to see only errors, or type in **Search**.

Each line starts with the time. Lines from SonoriumHost, the program that runs Sonorium in the background, start with **Host:**, for example `Host: Running as the Windows service (version …, server …)` at each start. When reporting a problem, **Save…** the log and attach it.

---

## Linking the Sonorium app on your phone

The Sonorium app links to Sonorium with the **Link App** button on Sonorium's **Channels** page; the steps are in [Link App](https://sonorium.app/docs.html?page=Link-App).

On Windows, the phone and the PC must be on the same network, and the app connects over HTTPS on port `8808`. An all-users install allows it in Windows Firewall; with **Install for me only**, allow Sonorium when Windows Firewall asks (see [Troubleshooting](#troubleshooting)).

---

## Uninstalling

**1:** Open **Settings** in Windows.

**2:** Click **Apps**, then **Installed apps** (on Windows 10: **Apps & features**).

**3:** Find **Sonorium**, click **⋯** (on Windows 10: click **Sonorium**), then **Uninstall**.

**4:** Confirm with **Uninstall**. For an all-users install, Windows asks for administrator permission.

Removed: the program, the service, the firewall rules, the update task and the start at sign-in.
Kept: the themes, settings and data folders and the logs (see [Folders](#folders)). Delete those folders by hand to remove everything.

---

## Troubleshooting

**"Windows protected your PC" when running the installer.** The installer isn't signed yet. Click **More info**, then **Run anyway**.

**Windows Firewall asks to allow Python.** With **Install for me only**, the installer can't add firewall rules, so Windows Firewall may ask the first time Sonorium starts. Allow it on **Private networks**; without it, speakers and phones can't reach Sonorium.

**The menu stays on "Sonorium is starting".** Another program may use the port. The **Logs** page then shows `[Errno 10048] error while attempting to bind on address ('0.0.0.0', 8008): [winerror 10048] only one usage of each socket address (protocol/network address/port) is normally permitted`. Change the port: [Changing the port](#changing-the-port).

**Speakers aren't found.** Check that **Find speakers on this network** is on (**Connections**), that the PC and speakers are on the same network, and that the network is set to **Private** in Windows (Settings, **Network & internet**).

---

## What's next

Sonorium is running. The rest happens in the web UI and is the same on every install:

1. [Turn on your speakers](https://sonorium.app/docs.html?page=Speakers#how-to-turn-a-speaker-on): Sonorium lists every speaker it finds, but uses only the ones you turn on.
2. [Make your first channel](https://sonorium.app/docs.html?page=Channels#how-to-make-a-channel) and [play it](https://sonorium.app/docs.html?page=Channels#how-to-play-and-stop-a-channel).
3. [Themes](https://sonorium.app/docs.html?page=Themes): the bundled themes, making your own and adding sound files.
4. [Presets](https://sonorium.app/docs.html?page=Presets), [Sequences and Playlists](https://sonorium.app/docs.html?page=Sequences-and-Playlists): different versions of a theme, and channels that change over time.
5. [Sign-in and Users](https://sonorium.app/docs.html?page=Sign-in-and-Users): add the people in your home.

All of Sonorium's documentation starts at [Home](https://sonorium.app/docs.html).
