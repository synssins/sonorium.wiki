# Requirements

What Sonorium needs to run, per install, and what the speakers, the network and your sound files need. The installation steps are in each [Getting Started](Getting-Started) guide.

---

## Per install

| | Home Assistant app | Docker |
|---|---|---|
| **System** | Home Assistant OS or Supervised (apps need the Supervisor) | A Linux host with Docker and Docker Compose |
| **Processor** | amd64 (x86-64) or aarch64 (64-bit ARM) | amd64 (x86-64) |
| **MQTT broker** | Required: the Mosquitto broker app, started, with **Start on boot** on | Optional: for Home Assistant's controls |
| **Home Assistant** | Itself | Optional: for its speakers, floors and areas, and text to speech |
| **Network** | Port 8008 mapped (the default) | `network_mode: host`, or ports 8008 and 8808 published |
| **Guide** | [Getting Started: Home Assistant app](Getting-Started-Home-Assistant) | [Getting Started: Docker](Getting-Started-Docker) |

For Windows, see [Getting Started on Windows](Getting-Started-Windows).

---

## Virtual machines

Sonorium's audio processing needs the processor instruction set SSE4.2. A virtual machine with a basic, emulated CPU type hides it, and Sonorium stops at start with `Segmentation fault (core dumped)`, `Illegal instruction`, or, in the Home Assistant app's log:

```
FAILED: numpy import
This CPU doesn't report SSE4.2. If Home Assistant runs in a virtual machine (Proxmox, etc.),
set the VM's CPU type to 'host', then fully shut down and start the VM.
```

**Fix in Proxmox:**

1. Shut the VM down fully (a restart from inside the VM is not enough).
2. Select the VM, then **Hardware › Processors**, and click **Edit**.
3. Set **Type** to **host** and click **OK**.
4. Start the VM.

| CPU type | Works with Sonorium |
|---|---|
| `host` | Yes |
| `kvm64`, `qemu64`, `x86-64-v1` | No |
| `x86-64-v2-AES`, `x86-64-v3`, `x86-64-v4` | Yes |

Other hypervisors have the same setting under other names, such as "host CPU passthrough". `host` is the safe choice.

---

## Speakers

| Install | Speakers Sonorium can play on |
|---|---|
| Home Assistant app | Any Home Assistant `media_player` entity: Google Cast (Chromecast, Nest Hub, Google Home), Sonos, Music Assistant players and most smart speakers with an integration |
| Docker | Found on the network: Google Cast, Sonos, DLNA/UPnP, AirPlay, LinkPlay/Arylic and HEOS (Denon, Marantz); speakers added by address; Home Assistant's speakers when Home Assistant is linked |

A speaker plays Sonorium by fetching an MP3 stream from it, like an internet radio station. Details: [Speakers](Speakers).

---

## Network

- Speakers must reach Sonorium on **port 8008** (HTTP). Speakers on another subnet or VLAN need a route to it, and the stream address Sonorium gives them must be one they can reach: the `sonorium__stream_url` option in the Home Assistant app, [Stream URL](Advanced-Settings#stream-url) on **Settings › Advanced** in Docker.
- **Port 8808** (HTTPS) is used by the Sonorium app for Android.
- Finding speakers on the network (Docker) uses mDNS and SSDP broadcasts, which stay inside one network. Speakers on another network can be added by address.
- Browsers and phones that use the web UI need port 8008 (or 8808), or Home Assistant's sidebar for the Home Assistant app.

---

## Sound files

| | |
|---|---|
| **Formats** | MP3, WAV, FLAC, OGG |
| **Sample rate** | Any; 44.1 kHz or 48 kHz is typical |
| **Channels** | Stereo or mono |
| **Length** | Any. Long recordings (a minute or more) suit Background and Ebb & Flow; short sounds (a bird call, a door) suit Intermittent. See [Track Settings](Track-Settings). |

---

## Browsers

The web UI works in current versions of Chrome, Edge, Firefox and Safari, on computers, tablets and phones. **Listen in your browser** and **Preview** play sound in the browser, which needs a device with audio output.
