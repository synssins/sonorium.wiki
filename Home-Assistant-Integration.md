# Home Assistant Integration

Sonorium and Home Assistant share work. Home Assistant knows your speakers, your floors and areas, your users, and can speak text aloud. Sonorium mixes the sound and plays it on those speakers. In return, Sonorium hands Home Assistant a set of controls for every channel, so dashboards and automations can play, stop and change it.

The controls travel over **MQTT**, a message service that sits between programs like a post office: Sonorium posts each channel's state and picks up the commands Home Assistant leaves for it. Home Assistant creates the controls from these messages (MQTT discovery); there is nothing to add by hand.

What you get depends on how Sonorium is installed.

---

## The Home Assistant app

The Home Assistant app (an add-on) runs inside Home Assistant, so everything is linked from the start. To install it, see [Getting Started with Home Assistant](Getting-Started-Home-Assistant).

| Part | How it works |
|---|---|
| **Supervisor** | Home Assistant's Supervisor starts and updates Sonorium, gives it access to Home Assistant, and tells it where the MQTT broker is. |
| **Sidebar** | **Sonorium** appears in Home Assistant's sidebar for every Home Assistant user. It opens Sonorium inside Home Assistant (Home Assistant calls this ingress) with no second sign-in. |
| **Users** | Home Assistant's users are Sonorium's users. The owner and members of the **Administrators** group are **Admin** in Sonorium; everyone else is **User**. A user switched off in Home Assistant can do nothing in Sonorium. On Sonorium's port (8008) they sign in with their Home Assistant username and password. See [Sign-in and Users](Sign-in-and-Users). |
| **Speakers** | Home Assistant's media players (`media_player` entities) are Sonorium's speakers, Google Cast devices included. Speakers outside Home Assistant can be added too, once **Network speakers** is switched on in **Settings › Advanced**. See [Speakers](Speakers). |
| **Floors and areas** | Home Assistant's floors and areas group the speakers in Sonorium. They are edited in Home Assistant; Sonorium follows. See [Floors and areas](Speakers#floors-and-areas). |
| **MQTT** | The app needs an MQTT broker. With the **Mosquitto broker** add-on installed and started, Sonorium finds it through the Supervisor. |
| **Text to speech** | Announcements are spoken with Home Assistant's text to speech. See [Announcements](Announcements). |
| **Dashboard cards** | Added to Home Assistant at startup. See [Dashboard Cards](Dashboard-Cards). |

### MQTT in the app

The add-on's **Configuration** tab holds four MQTT options. Left at their defaults, Sonorium uses the broker the Supervisor knows (the Mosquitto broker add-on) with the user name and password the Supervisor gives it.

| Option | Default | What it does |
|---|---|---|
| `sonorium__mqtt_host` | `auto` | `auto` asks the Supervisor for the broker. A host name or IP address uses that broker instead. |
| `sonorium__mqtt_port` | `0` | `0` uses the Supervisor's port, or 1883. Any other number is the broker's port. |
| `sonorium__mqtt_username` | empty | A user name for the broker. Empty: the Supervisor's. |
| `sonorium__mqtt_password` | empty | The password for that user. Empty: the Supervisor's. |

Without a broker the app doesn't start. Its log then says **MQTT host not configured. No MQTT broker is registered with the Supervisor**, followed by the two ways out: install and start the Mosquitto broker add-on (with **Start on boot** on) and restart Sonorium, or set `sonorium__mqtt_host`.

---

## Docker

The Docker version works without Home Assistant. Linking Home Assistant and MQTT is optional, and each adds something:

| Linked | What Sonorium gets |
|---|---|
| **Home Assistant** (its address and a long-lived access token) | Home Assistant's speakers next to the speakers Sonorium finds on the network, Home Assistant's floors and areas next to Sonorium's own, and text to speech for announcements. |
| **MQTT** (your broker) | The controls in Home Assistant described below. |
| **Both** | Sonorium's dashboard cards, added to Home Assistant at startup. |

Home Assistant's users don't sign in to the Docker version; it has separate accounts (see [Sign-in and Users](Sign-in-and-Users)).

Both are linked on **Settings › Connection**. The steps are in [Getting Started with Docker](Getting-Started-Docker).

![The Connection page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/ha-connection.png)

- **A: Status:** **Connected**, **Not connected** or **Not configured**.
- **B: Points at:** the address Sonorium uses; for MQTT also the user name.
- **C: Test:** tries the saved values and shows the answer in a message.
- **D: Edit:** opens the values. Saving Home Assistant or MQTT restarts Sonorium; you confirm first. The restart stops channels that were playing; press **Play** to start them again.
- **E: ⋯:** holds **Remove…** (see [Removing the connection](#removing-the-connection)).
- **F:** the dashboard cards' status. It shows only while Home Assistant is linked. See [Dashboard Cards](Dashboard-Cards#when-the-cards-cant-be-added-automatically).

---

## What Home Assistant gets

All of Sonorium's entities belong to one device in Home Assistant, named **Sonorium** (manufacturer Sonorium, model Ambient Soundscape Mixer). Open **Settings › Devices & services › MQTT**, then the **Sonorium** device, to see them together.

### For each channel

Each channel gets twelve entities. For a channel named **Living Room**:

| Entity | Name in Home Assistant | What it is |
|---|---|---|
| `switch.sonorium_living_room_play` | Living Room Play | On: the channel plays. Off: it stops. |
| `select.sonorium_living_room_theme` | Living Room Theme | The channel's theme, by name. |
| `select.sonorium_living_room_preset` | Living Room Preset | The theme's presets, then its sequences as "*name* (sequence)", for example `Storm builds (sequence)`. Picking a sequence starts it. |
| `select.sonorium_living_room_playlist` | Living Room Playlist | Every playlist. Picking one plays it on the channel. |
| `button.sonorium_living_room_next` | Living Room Next | Moves the playlist to its next entry, or the sequence to its next preset. |
| `sensor.sonorium_living_room_step` | Living Room Step | Where the playlist and sequence are, for example `Storm builds: Mild Summer Storm (2/3)`, or `Off`. |
| `number.sonorium_living_room_volume` | Living Room Volume | 0 to 100 %. |
| `switch.sonorium_living_room_speakers_muted` | Living Room Speakers muted | On: the speakers go silent; browsers listening to the channel still hear it. |
| `switch.sonorium_living_room_announcements` | Living Room Announcements | Off: no announcement plays on this channel. The same switch as **Announcements** in the channel's editor. |
| `sensor.sonorium_living_room_status` | Living Room Status | `Playing: A Rainy Day... Or is it?` or `Stopped`, with the channel's recent changes as an attribute. |
| `sensor.sonorium_living_room_speakers` | Living Room Speakers | The speakers the channel plays on, for example `Living Room Sonos` or `3 speakers`. |
| `notify.sonorium_living_room_announce` | Living Room Announce | A message sent to it is spoken on the channel (see [Announcements](Announcements)). |

The notify entity comes from the **Announcements** plugin. Its setting **Notify entity for each channel** (on by default, **Settings › Plugins**) adds or removes these entities.

### For Sonorium as a whole

| Entity | Name in Home Assistant | What it is |
|---|---|---|
| `select.sonorium_session` | Sonorium Session | Picks the channel the five controls below act on. |
| `switch.sonorium_global_play` | Sonorium Play | Plays or stops the picked channel. |
| `select.sonorium_global_theme` | Sonorium Theme | The picked channel's theme. |
| `select.sonorium_preset` | Sonorium Preset | The picked channel's preset or sequence. |
| `number.sonorium_volume` | Sonorium Volume | The picked channel's volume. |
| `sensor.sonorium_status` | Sonorium Status | The picked channel's state, for example `Playing - Tavern`. |
| `sensor.sonorium_speakers` | Sonorium Speakers | The picked channel's speakers. |
| `switch.sonorium_stop_all` | Sonorium Stop All | Turning it on stops every channel. |
| `sensor.sonorium_global_active_sessions` | Sonorium Active Sessions | How many channels are playing. Its attributes list every channel; Sonorium's dashboard cards read them. |

Every entity, its states, attributes and MQTT topics are in [MQTT Entities](MQTT-Entities).

---

## Entity names

Entity ids are made from the channel's name when the channel is made:

1. Letters become lower case.
2. Spaces and hyphens become underscores.
3. Every other character that isn't a letter, a digit or an underscore is dropped.
4. Repeated underscores become one, and underscores at the start and end are dropped.

| Channel name | Entity ids |
|---|---|
| Living Room | `switch.sonorium_living_room_play`, `select.sonorium_living_room_theme`, … |
| Kids Room | `switch.sonorium_kids_room_play`, … |
| Kitchen | `switch.sonorium_kitchen_play`, … |
| Mom's Office - 2 | `switch.sonorium_moms_office_2_play`, … |

A name with nothing left after these rules (for example only symbols) uses the channel's id instead.

Every entity id starts with `sonorium_`. In 1.7.1 this prefix is fixed.

If Home Assistant already has an entity with the same id (left over from an older install, for example), it adds `_2` to the new one. Rename entities in Home Assistant as you like: Sonorium's dashboard cards look them up in Home Assistant's records, so they keep working.

To find a channel's entities, open **Developer tools › States** in Home Assistant and type `sonorium_` and the channel's name in the filter.

---

## When channels change

| You… | Home Assistant… |
|---|---|
| make a channel | gets its twelve entities within a few seconds. It also becomes an option of **Sonorium Session**. |
| rename a channel | shows the new name on the entities ("Den Play" instead of "Living Room Play"). The entity ids stay as they were, so dashboards and automations keep working. |
| delete a channel | loses its entities. Dashboards and automations that use them show them as unavailable or missing. |
| add, rename or delete a theme, preset, sequence or playlist | gets the new options in the Theme, Preset and Playlist selects. |

A channel keeps the ids it was made with. A channel renamed from "Living Room" to "Den" keeps `switch.sonorium_living_room_play`. To get ids that match the new name, rename the entities in Home Assistant, or delete the channel and make a new one.

---

## Floors and areas

Sonorium groups speakers by Home Assistant's floors and areas, and a speaker selection can be a whole floor or area: "play on the Upstairs floor" plays on every speaker in it.

- **Home Assistant app:** the floors and areas are Home Assistant's. Add, rename and delete them in Home Assistant (**Settings › Areas, labels & zones**); Sonorium shows Home Assistant's.
- **Docker with Home Assistant linked:** Home Assistant's floors and areas are listed next to Sonorium's own. A floor or area with the same name in both becomes one.

See [Floors and areas](Speakers#floors-and-areas).

---

## Removing the connection

This applies to the Docker version. In the Home Assistant app, Home Assistant and MQTT are part of the install and can't be removed.

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/ha-remove-1.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Connection**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/ha-remove-2.png)

**3:** Click **⋯** on the row of the connection to remove (**MQTT** in this example).

**4:** Click **Remove…**.

![Step 5](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/ha-remove-3.png)

**5:** Click **Remove**. **Cancel** keeps the connection.

The connection's saved values are deleted at once, without a restart. The row then reads **Not configured**.

**Removing MQTT:** Sonorium first removes its entities from Home Assistant, then disconnects. The notify entities (`notify.sonorium_*_announce`) are not part of this; if they stay in Home Assistant, delete them there (**Settings › Devices & services › Entities**). Dashboards and automations that use them show them as unavailable or missing. The dashboard cards stay installed in Home Assistant and show **No Sonorium channels found**. If the broker can't be disconnected cleanly, the message reads **MQTT removed. Restart Sonorium to finish.**

**Removing Home Assistant:** Home Assistant's speakers, floors and areas leave every list in Sonorium. Sonorium's own floors and areas and the speakers it found on the network stay. Playing channels keep playing on their remaining speakers. Speaker settings and speaker groups are kept. Announcements can no longer be spoken; a chime still plays.

To link again, click **Edit** on the row and enter the values, as in [Getting Started with Docker](Getting-Started-Docker).

---

## Next steps

- [MQTT Entities](MQTT-Entities): every entity, state, attribute and topic
- [Dashboard Cards](Dashboard-Cards): Sonorium's cards for Home Assistant
- [Dashboard Examples](Dashboard-Examples): dashboards with Home Assistant's cards and Sonorium's
- [Automation Examples](Automation-Examples): alarms, schedules, sequences, playlists and announcements
