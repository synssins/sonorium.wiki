# Troubleshooting

Fixes for common problems, grouped by what you notice. Most answers start in the log: **Settings › Logs** shows what Sonorium is doing, line by line (see [Logs](#logs)).

---

## No sound

### The channel shows Playing, but the speakers are silent

The speakers fetch the sound from Sonorium over your network, at the stream URL, like a radio tuning in to a station. When a speaker can't reach that address, Sonorium plays and the speaker stays quiet.

1. **Test the speaker:** click **Test** on its row on **Settings › Speakers**. If you hear the chime, Sonorium can reach it. See [How to play a test sound](Speakers#how-to-play-a-test-sound).
2. **Check the stream URL.** It must be an address the speaker can reach, with an IP address rather than a name such as `homeassistant.local`:
   - **Docker:** **Settings › Advanced › Stream URL**. See [Stream URL](Advanced-Settings#stream-url).
   - **Home Assistant app:** `sonorium__stream_url` on the add-on's **Configuration** tab. The default, `auto`, uses Home Assistant's IP address with port 8008.
3. **Check the network:** a speaker on a guest Wi-Fi or another VLAN often can't reach port 8008 on the computer running Sonorium. From a phone on the speaker's network, open `http://<Sonorium's address>:8008` in a browser: if the page doesn't open, the speaker can't reach it either.
4. **Read the log** for the channel's start: `'Kitchen': 1/1 speakers started` means every speaker accepted the stream; `0/1` means the speaker refused it.

A channel whose speakers never fetch the stream stops after about 90 seconds, with the log line `Channel 1: no listener has pulled audio for 91s, stopping its session`. That is the sign the speakers can't reach the stream URL.

### The speakers are muted

The speaker button left of a channel's **Volume** slider mutes the speakers. It shows a crossed-out speaker while muted; click it again to unmute. Speakers may take a few seconds to go quiet or come back.

### The volume is too low or zero

Check these in order:

1. **The channel's volume:** the slider on the channel's card.
2. **The speaker's offset:** **Settings › Speakers**, the **Offset** box. See [Volume offset and channel volume](Speakers#volume-offset-and-channel-volume).
3. **The tracks:** in the Theme Editor, tracks or groups at 0%, muted, or in **Unassigned** (which doesn't play).
4. **Master output gain:** **Settings › Audio Settings**. See [Audio Settings](Audio-Settings).
5. **The speaker's volume,** in its app or in Home Assistant, when something else changed it after Sonorium did.

### A speaker plays the wrong channel, or nothing

- Open the channel's **Edit Channel** window and check its speakers.
- Check the speaker has **Use** on (**Settings › Speakers**). A speaker with **Use** off is left out of every channel.
- In the Home Assistant app, check Home Assistant doesn't show the speaker as `unavailable`.

---

## Speakers not appearing

- **Home Assistant app:** Sonorium lists every `media_player` in Home Assistant. Check the speaker is one (**Developer Tools › States**, filter for `media_player`), then click **Refresh from HA** on **Settings › Speakers**.
- **Docker:** click **Rescan network** on **Settings › Speakers**. The search needs `network_mode: host` and finds speakers on the same network only. A speaker it doesn't find can be added by its address: [How to add a speaker by its address](Speakers#how-to-add-a-speaker-by-its-address).
- **A new speaker starts switched off.** It is on the Speakers page, but not offered for channels until you switch **Use** on: [How to turn a speaker on](Speakers#how-to-turn-a-speaker-on).
- **Offline speakers** aren't offered for channels. A dimmed dot on the Speakers page means Sonorium can't reach the speaker.

More: [Speaker troubleshooting](Speakers#speaker-troubleshooting).

---

## Themes

### A theme isn't listed

- **Made in Sonorium:** click **⋯** in the top right of the Themes page, then **Refresh**.
- **A folder copied in by hand:** the folder must sit directly in the themes folder (`/media/sonorium` in the Home Assistant app, the `media` folder in the Docker version), not inside another theme's folder. It needs at least one `.mp3`, `.wav`, `.flac` or `.ogg` file. Then click **⋯ › Refresh** on the Themes page. The log says `Theme refresh complete: 4 themes loaded`.

### A theme has no sound

- New uploads and files added from another theme start in **Unassigned**, which doesn't play. Pick each file's mode, or drag it into a section or a group. See [Track Settings](Track-Settings).
- A linked file whose source is gone shows **Missing** and doesn't play.
- Files that are damaged don't play: play them in another app to check. The log names a file it can't read.

### Changes in the Theme Editor are lost

Click **Save Theme** before leaving the editor; **Cancel** goes back to the last saved version. If saving fails, the log says why: often the themes folder isn't writable (in the Docker version, check `PUID` and `PGID`; see [Getting Started: Docker](Getting-Started-Docker)) or the disk is full.

### "Failed to load theme stream" or "Failed to play theme"

These show when the browser can't play a theme's **Preview** on the Themes page.

1. Click **⋯** in the top right of the Themes page, then **Refresh**, and try again.
2. Look in **Settings › Logs** for an error at that time.
3. If it keeps happening, restart Sonorium.

---

## Playback modes

The modes are **Unassigned**, **Background**, **Intermittent** and **Ebb & Flow**. Each is explained on [Track Settings](Track-Settings).

### A track doesn't play

- Tracks in **Unassigned** don't play.
- A track in a group plays its group's way: check the group's mode.
- A muted track, or a track at 0%, is silent.

### An Intermittent track plays too often

The wait between plays depends on the track's **Interval** and on **Wait between plays** on **Settings › Advanced** (180 to 1800 seconds out of the box):

| Interval | Typical wait |
|---|---|
| 100% | about 3 minutes |
| 50% | about 16 minutes |
| 10% | about 27 minutes |

Each wait varies by up to 30% either way (**Wait randomness**).

- Lower the track's **Interval**.
- Tracks that shouldn't play close together belong in one Intermittent group: a group plays one of its tracks at a time and waits its **Gap** after each.
- To space out every theme at once, raise the longest **Wait between plays** (see [Advanced Settings](Advanced-Settings)).

### Grouped tracks overlap

Tracks in one group never overlap. Tracks in different groups don't wait for each other: move tracks that should take turns into the same group.

### An Ebb & Flow track hardly changes

An Ebb & Flow track is always heard; its volume moves at random between the lowest and highest points set on its **Volume** slider.

- Move the two points further apart.
- Shorten its **Duration**, so the volume changes more often.
- Check it is in the **Ebb & Flow** section, not **Background**.
- For a sound that comes and goes, switch on **Pause between plays** in the track's **⋯** menu.

### A file starts or ends abruptly

Set **Fade in** and **Fade out** (seconds) in the track's **⋯** menu. They apply each time the file starts or ends, including each loop. Empty is off.

### A short sound loops all the time

The track is in **Background**, which loops. Move it to **Intermittent**.

### Clicks where a loop starts over

The file doesn't loop cleanly and the track plays gapless. Switch off **Gapless** for the track, so Sonorium crossfades the end into the start, or set **Fade in** and **Fade out**. If **Loop crossfade** on **Settings › Advanced** was set below 0.5 seconds, raise it again.

---

## Sequences and playlists

- A sequence or playlist set on a stopped channel starts when the channel plays.
- The line under the channel's boxes shows the step or entry playing and, while it plays, when the next one starts. **Next** skips ahead.
- Picking a preset by hand stops a running sequence.
- A sequence whose **At the end** is **Stop** stays on its last preset.
- A playlist without **Repeat** stops the channel after the last entry.
- The log lines starting `Playback:` show each step as it happens, for example `Playback: Channel 'Office': sequence 'Evening' step 2/4`. Pick **Playback** in **Settings › Logs** to see only these.

See [Sequences and Playlists](Sequences-and-Playlists).

---

## The web UI

### The page doesn't open

- Check Sonorium is running: in Home Assistant, **Settings › Add-ons › Sonorium** shows **Running**; in Docker, `docker ps` lists `sonorium`.
- Open it on port 8008 with `http://`: `http://<address>:8008`.
- Reload the page without the browser's saved copy: press Ctrl+Shift+R (Cmd+Shift+R on a Mac).
- Try another browser, or a private window.

If Sonorium didn't finish starting, the address shows a log page instead, with **Sonorium didn't finish starting. The logs below show why.** The last lines name the problem.

### Buttons don't respond

- Reload the page (Ctrl+Shift+R, or Cmd+Shift+R on a Mac).
- Try a private window, which has no extensions and no saved copy.
- Open the browser's developer console (press F12) and look for errors; include them in a bug report.

### Sonorium isn't in Home Assistant's sidebar

In Home Assistant, open **Settings › Add-ons › Sonorium** and switch on **Show in sidebar**, then reload Home Assistant's page.

---

## Sign-in

### Forgotten password

With a phone linked to your account, click **Forgot password?** on the sign-in screen and sign in with a code from the phone. Without one, use the recovery switch: `BYPASS_LOGIN=true` (Docker) or `bypass_login: true` (Home Assistant app), restart, reset the password on **Settings › Users & devices**, then switch it back to `false` and restart. While it is on, the log warns: `BYPASS_LOGIN is on: anyone on your network can use and change Sonorium without signing in.`

Step by step: [Forgotten password](Sign-in-and-Users#forgotten-password).

### The browser warns about the certificate on port 8808

Port 8808 serves Sonorium over HTTPS with a certificate Sonorium makes (self-signed). Browsers don't know who made it, so they warn, like a door with a lock but no name on the key. The connection is still encrypted. The port is meant for the Sonorium phone app; in a browser, use port 8008. See [Addresses and ports](Sign-in-and-Users#addresses-and-ports).

### Settings is missing from the menu

Settings is shown to Admins only. Ask an Admin to change your role. See [Roles](Sign-in-and-Users#roles).

---

## Home Assistant app

- **The add-on doesn't start.** Open its **Log** tab. A line `FAILED: numpy import` points at the processor (below).
- **No MQTT.** The log says `MQTT not available` in the start line. Install and start the Mosquitto broker add-on, then restart Sonorium. See [Getting Started: Home Assistant app](Getting-Started-Home-Assistant).
- **Sonorium's entities are missing in Home Assistant.** They come over MQTT: check **Settings › Devices & services › MQTT** lists a **Sonorium** device. See [Home Assistant Integration](Home-Assistant-Integration).
- **A Cast speaker plays only through Home Assistant.** When Sonorium can't find a Cast device's address in Home Assistant's device registry, it asks Home Assistant to play the stream. With the log level at `debug`, the log says `Using HA API fallback`.

### Proxmox and other virtual machines: CPU type

Sonorium's audio processing needs the processor feature SSE4.2. A virtual machine with a basic, emulated CPU type (Proxmox's `kvm64`, `qemu64` or `x86-64-v1`) hides it, and Sonorium stops at start with `Segmentation fault`, `Illegal instruction`, or these lines in the add-on's log:

```
FAILED: numpy import
This CPU doesn't report SSE4.2. If Home Assistant runs in a virtual machine (Proxmox, etc.),
set the VM's CPU type to 'host', then fully shut down and start the VM.
In Proxmox: VM -> Hardware -> Processors -> Type: host.
```

Fix in Proxmox: shut the VM down fully (a restart from inside it is not enough), select it, open **Hardware › Processors**, click **Edit**, set **Type** to **host**, click **OK**, and start it. Details: [Requirements](Requirements#virtual-machines).

---

## Docker

| Problem | What to check |
|---|---|
| The page doesn't open | `docker ps` lists `sonorium`; you used `http://` and port 8008; no firewall blocks 8008. `docker logs sonorium` shows why a start failed. |
| No speakers are found | `network_mode: host` in the compose file; the speakers are on the host's network. Otherwise add them by address. |
| A speaker is listed but stays silent | The stream URL: **Settings › Advanced › Stream URL**. A container without host networking needs it typed in. The log warns at start: `Stream URL not set. Set it under Settings -> Connection (e.g. http://<docker host IP>:<published port>) so speakers can reach Sonorium.` (the field is on **Settings › Advanced**). |
| Permission errors in the log | `PUID` and `PGID` match the owner of the `config` and `media` folders. |
| `Segmentation fault` or `Illegal instruction` at start | The CPU type of the virtual machine; see [Proxmox and other virtual machines](#proxmox-and-other-virtual-machines-cpu-type). |
| `mDNS port 5353 is used by another service on this host; using unicast mDNS discovery` | Information only: another program (often Avahi) uses the port; the speaker search still works. |

More: [Getting Started: Docker](Getting-Started-Docker).

---

## Logs

Sonorium writes a line for each thing it does: starting, finding speakers, playing a channel, each track playing, sign-ins, errors. It keeps the last 2000 lines while it runs; a restart starts the list again.

### How to open Settings › Logs

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/troubleshooting-logs-open.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Logs**.

### The Logs page

![The Logs page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/troubleshooting-logs.png)

- **A: Search logs:** shows only the lines that contain the text, for example a speaker's name or `Kitchen`.
- **B: All, Info, Warnings, Errors:** the lowest level shown. **Info** (selected when the page opens) shows information, warnings and errors; **Warnings** shows warnings and errors; **Errors** errors only. **All** adds debug lines, which exist only when the log level is `debug`.
- **C: Playback:** only the lines about what the channels play: sequence steps, transitions, tracks playing or fading in and out, Ebb & Flow changes and the mix level. These lines start with `Playback:`.
- **D: Version line:** the Sonorium version, install type and log level, for example **1.7.1 · Docker · log level: info**. **Can't reach Sonorium** and the reason show here when the page loses contact.
- **E: Pause:** stops the list moving so you can read it. New lines wait. The button becomes **Resume**; click it to show them.
- **F: Copy:** copies the lines shown (after search and filter) to the clipboard, one per line with time, level, source and message. The button says **Copied** for a moment.
- **G: Download:** saves the recent lines as a text file, `sonorium-logs-1.7.1.txt`, whatever the search and filter. Its first line gives the version, install type and log level.
- **H: Time:** when it happened, on the clock of the computer running Sonorium (in Docker, set by `TZ`).
- **I: Level:** **DEBUG**, **INFO**, **WARNING**, **ERROR** or **CRITICAL**.
- **J: Message:** what happened.

New lines show up every 3 seconds. The list follows them while it is scrolled to the bottom; scroll up to stop following, and scroll back to the bottom to follow again. **No matching log entries** means the search and filter hide every line.

### The log outside the web UI

- **Home Assistant app:** **Settings › Add-ons › Sonorium › Log** tab. It also shows the start-up checks that run before Sonorium itself, such as `FAILED: numpy import`.
- **Docker:** `docker logs sonorium` prints the log; `docker logs -f sonorium` keeps following it (press Ctrl+C to stop following). It works when the web UI doesn't.

### The log level

The log level sets how much Sonorium writes. `info` is the default; `debug` adds detail per theme and per speaker, useful for a bug report.

- **Home Assistant app:** `log_level` on the add-on's **Configuration** tab (`trace`, `debug`, `info`, `notice`, `warning`, `error` or `fatal`), then restart the add-on.
- **Docker:** `SONORIUM_LOG_LEVEL` in the compose file (`debug`, `info`, `warning` or `error`), then `docker compose up -d`.

### Messages worth knowing

These are real lines from 1.7.1 (names and numbers vary):

| Line | Meaning |
|---|---|
| `Starting Sonorium 1.7.1` | Sonorium is starting. |
| `Sonorium 1.7.1 (Docker) ready: 3 themes, 7 speakers detected, 4 channels, MQTT not available` | Start finished. The numbers show what it found. `MQTT connected` when a broker is linked. |
| `Home Assistant not connected (optional: Settings -> Connection)` | Docker without Home Assistant linked. Fine if you don't use it. |
| `MQTT not configured (Settings -> Connection); Home Assistant entities disabled` | Docker without an MQTT broker: no Sonorium entities in Home Assistant. |
| `HTTPS for the Sonorium app on port 8808` | The HTTPS port for the phone app is open. |
| `Users: sign-in is on` | Sign-in is required. |
| `Users: alex signed in from 192.168.1.20` | A sign-in, with the account and the address it came from. |
| `Network speakers: 5 found on the network (6 known)` | The network search finished: 5 answered, 6 are known in total. |
| `Playing session 'Kitchen'...` then `'Kitchen': 1/1 speakers started` | A channel started; 1 of 1 speakers accepted the stream. |
| `Channel 1: Client connected (1 total)` | A speaker or browser started fetching channel 1's stream. `Client disconnected` when it stops. |
| `Channel 1: no listener has pulled audio for 91s, stopping its session` | Nothing fetched the channel's stream for 90 seconds, so the channel stopped. The speakers can't reach the stream URL. |
| `Playback: Channel 1: Tavern: Wooden_Door_Slamming_723 plays (Intermittent, 0.6s)` | An Intermittent track played, and for how long. |
| `Playback: Channel 2: A Rainy Day: Light_rain_2_37 Ebb & Flow to 57% volume over 8s` | An Ebb & Flow track is moving to a new volume. |
| `Playback: Channel 2: A Rainy Day: mix level -1.0 dB (2.0 tracks sounding)` | The mix level was adjusted for the number of tracks playing. |
| `Theme refresh complete: 4 themes loaded` | The themes were read again (after an upload, an import or **Refresh**). |
| `Advanced settings changed: {'plugin_packages': True}` | A feature on **Settings › Advanced** was changed; it applies after a restart. |
| `Settings: playback values changed: {'track_fade': 30}` | A value on **Settings › Advanced** was changed. |
| `Disabled plugin: Theme Merge` | A plugin was switched off. |
| `Speaker test on media_player.kitchen failed: …` | **Test** couldn't play on the speaker, with the reason. |
| `Failed to fetch plugin catalog: …` | The Catalog on **Settings › Plugins** couldn't be read: no internet access. |

---

## Reporting a problem

If none of this helps, open an issue on [GitHub](https://github.com/synssins/sonorium/issues). Include:

1. **Sonorium's version and install type**, shown at the bottom of the menu on the left (on a phone, open the menu with the button in the top bar):

   ![The version and install type](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/troubleshooting-version.png)

   - **A:** the version, for example **v1.7.1**.
   - **B:** the install type: **HA App** or **Docker**.
2. **Home Assistant's version**, if you use it.
3. **The speakers involved:** brand and model, and how Sonorium reaches them (the type badge on **Settings › Speakers**).
4. **The log:** click **Download** on **Settings › Logs** soon after the problem, and attach the file. With the log level at `debug` it says more.
5. **What you did, what you expected, and what happened instead,** step by step.
