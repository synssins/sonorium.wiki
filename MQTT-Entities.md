# MQTT Entities

Every entity Sonorium gives Home Assistant, what its states mean, and what writing to it does. How the entities get to Home Assistant, and what each install needs, is in [Home Assistant Integration](Home-Assistant-Integration).

Sonorium publishes the entities over MQTT with Home Assistant's MQTT discovery. Each entity has a state topic that Sonorium writes and, for the controls, a command topic that Sonorium reads. Home Assistant's actions (`switch.turn_on`, `select.select_option`, …) write to the command topics for you; the topics matter only to programs that talk to the broker directly, such as Node-RED or `mosquitto_pub`.

All state topics are retained: the broker keeps the last value and hands it to anyone who subscribes later.

---

## Entity ids

```
<domain>.sonorium_<channel>_<entity>
```

`<channel>` is made from the channel's name when the channel is made: lower case, spaces and hyphens become underscores, other symbols are dropped (`Living Room` → `living_room`, `Kids Room` → `kids_room`). A channel keeps these ids when it is renamed. The full rules are in [Entity names](Home-Assistant-Integration#entity-names).

The examples on this page use a channel named **Living Room** on the theme **A Rainy Day... Or is it?**, which has the presets **Mild Summer Storm**, **OH S\*\*\*** and **Were those sprinkles?** and the sequence **Storm builds**.

### Topics

| | Topic |
|---|---|
| Discovery | `homeassistant/<domain>/sonorium_<channel>_<entity>/config` |
| State | `sonorium/<channel>/<entity>/state` |
| Command | `sonorium/<channel>/<entity>/set` |
| Attributes | `sonorium/<channel>/<entity>/attributes` |

For example, the Living Room's volume is read on `sonorium/living_room/volume/state` and set on `sonorium/living_room/volume/set`.

---

## Channel entities

Each channel has the twelve entities below. They all belong to the **Sonorium** device.

### Play

| | |
|---|---|
| **Entity** | `switch.sonorium_<channel>_play` |
| **Name** | *Channel* Play |
| **States** | `on`: the channel plays. `off`: it is stopped. |
| **Topics** | state `sonorium/<channel>/play/state`, command `sonorium/<channel>/play/set` (`ON` or `OFF`) |

Turning it on plays the channel on its speakers: the sound fades in, and a playlist carries on where it was. Turning it off fades the sound out, then stops the speakers. This is the same as **Play** and **Stop** on the channel in Sonorium.

```yaml
action: switch.turn_on
target:
  entity_id: switch.sonorium_living_room_play
```

### Theme

| | |
|---|---|
| **Entity** | `select.sonorium_<channel>_theme` |
| **Name** | *Channel* Theme |
| **Options** | An empty option first, then every theme by name. |
| **State** | The channel's theme, for example `A Rainy Day... Or is it?`. Empty when the channel has no theme. |
| **Topics** | state `sonorium/<channel>/theme/state`, command `sonorium/<channel>/theme/set` (a theme's name) |

Picking a theme changes the channel to it. A playing channel crossfades to the new theme. A playlist or sequence running on the channel stops, and the channel takes the theme's default preset. The Preset select's options change to the new theme's presets and sequences a moment later.

Picking the empty option changes nothing. An unknown name is ignored, and the log says **Unknown theme name for session**.

```yaml
action: select.select_option
target:
  entity_id: select.sonorium_living_room_theme
data:
  option: "A Rainy Day... Or is it?"
```

### Preset

| | |
|---|---|
| **Entity** | `select.sonorium_<channel>_preset` |
| **Name** | *Channel* Preset |
| **Options** | `(None)`, the theme's presets by name, then the theme's sequences as "*name* (sequence)". |
| **State** | The running sequence's option; with no sequence, the preset's name; with neither, `(None)`. |
| **Topics** | state `sonorium/<channel>/preset/state`, command `sonorium/<channel>/preset/set` (an option) |

For the example theme the options are:

```
(None)
Mild Summer Storm
OH S***
Were those sprinkles?
Storm builds (sequence)
```

What picking does:

- **A preset:** the channel glides to the preset's mix over 3 seconds. A running sequence stops.
- **A sequence:** the sequence starts from its first preset. While it runs, the state is its option, for example `Storm builds (sequence)`, also when a playlist entry started it.
- **`(None)`:** the channel plays the theme's settings, without a preset. A running sequence stops.

Two channels on one theme can use different presets.

The "nothing" option is `(None)`, in brackets. Home Assistant reads a plain `None` state as "no option" and would show the entity as unknown. On the command topic, `None`, `(None)` and an empty message all mean `(None)`, in any letter case.

An unknown option, or a sequence that can't start (no presets), is ignored and the select goes back to its state; the log says **Unknown preset option for session** or **Could not pick**.

```yaml
action: select.select_option
target:
  entity_id: select.sonorium_living_room_preset
data:
  option: "Storm builds (sequence)"
```

Sequences are explained in [Sequences and Playlists](Sequences-and-Playlists).

### Playlist

| | |
|---|---|
| **Entity** | `select.sonorium_<channel>_playlist` |
| **Name** | *Channel* Playlist |
| **Options** | `(None)`, then every playlist by name. |
| **State** | The playlist on the channel, or `(None)`. |
| **Topics** | state `sonorium/<channel>/playlist/state`, command `sonorium/<channel>/playlist/set` (a playlist's name) |

Picking a playlist puts it on the channel from its first entry (in shuffled order, a random one): the channel changes to the entry's theme and preset or sequence. A stopped channel stays stopped until its Play switch is turned on; a playing channel plays the entry at once.

Picking `(None)` takes the playlist off the channel. The channel keeps playing the theme it is on.

A playlist with no entries, or with no entry that can play, is refused and the select goes back to its state; the log says **Could not play playlist**.

```yaml
action: select.select_option
target:
  entity_id: select.sonorium_living_room_playlist
data:
  option: "Evening wind-down"
```

### Next

| | |
|---|---|
| **Entity** | `button.sonorium_<channel>_next` |
| **Name** | *Channel* Next |
| **Topics** | command `sonorium/<channel>/next/set` (`PRESS`; any message works) |

Pressing it moves the playlist to its next entry. With no playlist, it moves the sequence to its next preset. At the end of a playlist that doesn't repeat, the channel stops.

Pressing it does nothing when the channel is stopped (the log says **Next on '…' ignored: the channel is not playing**) or when no playlist or sequence runs (**ignored: no playlist or sequence is running**).

```yaml
action: button.press
target:
  entity_id: button.sonorium_living_room_next
```

### Step

| | |
|---|---|
| **Entity** | `sensor.sonorium_<channel>_step` |
| **Name** | *Channel* Step |
| **State** | Where the playlist and sequence are, or `Off`. |
| **Topics** | state `sonorium/<channel>/step/state`, attributes `sonorium/<channel>/step/attributes` |

The state reads *playlist*: *theme* (*entry*/*entries*) for a playlist and *sequence*: *preset* (*step*/*steps*) for a sequence. With both, they are joined by ` | `:

```
Evening wind-down: Tavern (1/3)
Storm builds: Mild Summer Storm (2/3)
Evening wind-down: A Rainy Day... Or is it? (2/3) | Storm builds: Were those sprinkles? (1/3)
```

Its attributes are `sequence` and `playlist`. Each is empty (`null`) when nothing of that kind runs.

`sequence`:

| Attribute | Meaning |
|---|---|
| `id`, `name` | The sequence. |
| `running` | `true` while it counts down to the next step (the channel plays). |
| `single_pass` | `true` when a playlist entry plays the sequence once through. |
| `step`, `steps` | The step it is on (from 1) and how many there are. |
| `at_end` | What it does after the last step: `reverse`, `restart` or `stop`. |
| `current_preset_id`, `current_preset_name` | The preset playing. |
| `next_change_at` | When the next step starts (date and time, UTC), or `null`. |
| `seconds_until_change` | Seconds until then, or `null`. |

`playlist`:

| Attribute | Meaning |
|---|---|
| `id`, `name` | The playlist. |
| `running` | `true` while it counts down to the next entry. |
| `position` | How far through the round it is (from 0). |
| `entry_index` | Which entry of the playlist plays (from 0; differs from `position` when shuffled). |
| `entries` | How many entries the playlist has. |
| `theme_id`, `theme_name` | The entry's theme. |
| `next_change_at`, `seconds_until_change` | When the next entry starts, as above. |

In a template: `{{ state_attr('sensor.sonorium_living_room_step', 'sequence').current_preset_name }}`.

### Volume

| | |
|---|---|
| **Entity** | `number.sonorium_<channel>_volume` |
| **Name** | *Channel* Volume |
| **Range** | 0 to 100 %, in steps of 5 on Home Assistant's slider. |
| **Topics** | state `sonorium/<channel>/volume/state`, command `sonorium/<channel>/volume/set` (a number) |

Sets the channel's volume, as the volume slider on the channel does. A playing channel's speakers change at once. On the command topic, a decimal number is cut to a whole one, and a number outside 0 to 100 is set to 0 or 100.

```yaml
action: number.set_value
target:
  entity_id: number.sonorium_living_room_volume
data:
  value: 40
```

### Speakers muted

| | |
|---|---|
| **Entity** | `switch.sonorium_<channel>_speakers_muted` |
| **Name** | *Channel* Speakers muted |
| **States** | `on`: the speakers are silent. `off`: they play. |
| **Topics** | state `sonorium/<channel>/speakers_muted/state`, command `sonorium/<channel>/speakers_muted/set` (`ON` or `OFF`) |

Silences the stream the channel's speakers play, without stopping the channel. A browser listening to the channel (see [Listen in your browser](Channels#listen-in-your-browser)) still hears it. This is the speaker button next to the volume slider in Sonorium.

### Announcements

| | |
|---|---|
| **Entity** | `switch.sonorium_<channel>_announcements` |
| **Name** | *Channel* Announcements |
| **States** | `on` (the default): announcements play on the channel. `off`: they don't. |
| **Topics** | state `sonorium/<channel>/announcements/state`, command `sonorium/<channel>/announcements/set` (`ON` or `OFF`) |

The same setting as **Announcements** in the channel's editor. While it is off, every announcement sent to the channel is skipped, from Home Assistant, MQTT, a key or a plugin. The channel's **Recent changes** note **Announcements on** or **Announcements off**. See [Announcements](Announcements).

### Status

| | |
|---|---|
| **Entity** | `sensor.sonorium_<channel>_status` |
| **Name** | *Channel* Status |
| **State** | `Playing: ` and the theme's name, for example `Playing: Tavern`, or `Stopped`. |
| **Topics** | state `sonorium/<channel>/status/state`, attributes `sonorium/<channel>/status/attributes` |

Its attribute `recent` is the channel's **Recent changes** (the last 20), newest first, as the channel shows them in Sonorium. Each item has `at` (date and time, UTC) and `text`, for example `{"at": "2026-10-12T07:00:02.415233+00:00", "text": "Started"}`.

### Speakers

| | |
|---|---|
| **Entity** | `sensor.sonorium_<channel>_speakers` |
| **Name** | *Channel* Speakers |
| **State** | `No speakers`, the speaker's name when there is one (`Living Room Sonos`), `3 speakers` when there are more, or `3 speakers (1 excluded)` when the selection leaves out areas or speakers (the number is how many are left out). |
| **Topics** | state `sonorium/<channel>/speakers/state` |

### Announce (notify)

| | |
|---|---|
| **Entity** | `notify.sonorium_<channel>_announce` |
| **Name** | *Channel* Announce |
| **Topics** | discovery `homeassistant/notify/sonorium_<channel id>_announce/config`, command `sonorium/announce/<channel id>/set` |

A message sent to it is spoken on the channel, with Home Assistant's text to speech: the channel gets quieter, the message plays, the channel comes back. A stopped channel is started for the message and stopped after it.

```yaml
action: notify.send_message
target:
  entity_id: notify.sonorium_living_room_announce
data:
  message: Dinner is ready
```

A message that is a JSON object takes the fields of [sonorium/announce/set](#sonoriumannounceset) except `channels`, for example a chime before the words:

```yaml
action: notify.send_message
target:
  entity_id: notify.sonorium_living_room_announce
data:
  message: '{"url": "http://192.168.1.10/ding.mp3", "text": "Someone is at the door", "volume": 80}'
```

Unlike the other entities, its topics use the channel's **id** (for example `c43c0033`), not its name. The entity comes from the **Announcements** plugin; its setting **Notify entity for each channel** (on by default) adds or removes the notify entities of every channel.

---

## Sonorium-wide entities

### Session

| | |
|---|---|
| **Entity** | `select.sonorium_session` |
| **Name** | Sonorium Session |
| **Options** | An empty option, then every channel by name. |
| **State** | The channel picked. |
| **Topics** | state `sonorium/session/state`, command `sonorium/session/set` (a channel's name) |

Picks the channel that the five entities below act on, like a remote control's input button. After Sonorium starts, the first channel is picked. With the empty option picked, the five entities do nothing; the log says, for example, **No session selected for global play control**.

| Entity | Name | What it does on the picked channel | Topics (`state` / `set`) |
|---|---|---|---|
| `switch.sonorium_global_play` | Sonorium Play | Plays or stops it. | `sonorium/play/…` |
| `select.sonorium_global_theme` | Sonorium Theme | Changes its theme. Options: an empty one, then every theme. | `sonorium/theme/…` |
| `select.sonorium_preset` | Sonorium Preset | Picks its preset or sequence. Options as its channel's Preset select. | `sonorium/preset/…` |
| `number.sonorium_volume` | Sonorium Volume | Sets its volume, 0 to 100 % in steps of 1. | `sonorium/volume/…` |

Each behaves like the channel entity of the same kind (above).

### Status and Speakers

| Entity | Name | State |
|---|---|---|
| `sensor.sonorium_status` | Sonorium Status | The picked channel: `Playing - ` or `Stopped - ` and its theme, for example `Playing - Tavern`; `No session selected` with none picked. |
| `sensor.sonorium_speakers` | Sonorium Speakers | The picked channel's speakers, as its Speakers sensor; `None` with none picked. |

Topics: `sonorium/status/state`, `sonorium/speakers/state`.

### Stop All

| | |
|---|---|
| **Entity** | `switch.sonorium_stop_all` |
| **Name** | Sonorium Stop All |
| **State** | Always `off`. |
| **Topics** | state `sonorium/stop_all/state`, command `sonorium/stop_all/set` (`ON`) |

Turning it on stops every channel. The switch stays off, ready for the next time.

```yaml
action: switch.turn_on
target:
  entity_id: switch.sonorium_stop_all
```

### Active Sessions

| | |
|---|---|
| **Entity** | `sensor.sonorium_global_active_sessions` |
| **Name** | Sonorium Active Sessions |
| **State** | How many channels are playing, for example `2`. |
| **Topics** | state `sonorium/active_sessions/state`, attributes `sonorium/active_sessions/attributes` |

Attributes:

| Attribute | Meaning |
|---|---|
| `sonorium_version` | Sonorium's version, for example `1.7.1`. |
| `channels` | Every channel: `id`, `name`, `theme_id`, `icon` (the theme's icon) and `entities` (the entity ids of its Play, Theme, Preset, Playlist, Next, Speakers muted, Volume, Status, Step and Speakers entities, as Home Assistant has them). |

[Sonorium's dashboard cards](Dashboard-Cards) find the channels through this list, so they keep working when entities are renamed in Home Assistant.

---

## sonorium/announce/set

An MQTT topic with no entity: a message published to it plays an announcement on the channels named. Home Assistant can publish it with the `mqtt.publish` action; Node-RED and `mosquitto_pub` can publish it directly.

The message is a JSON object:

| Field | Needed | What it is | Example |
|---|---|---|---|
| `channels` | Yes | A channel's name or id, a list of them, or `"all"`. Names are matched without regard to letter case; the `<channel>` part of the entity ids works too. | `"Kitchen"`, `["Kitchen", "Office"]` |
| `text` | `text` or `url` | Words to speak, with Home Assistant's text to speech. | `"Dinner is ready"` |
| `url` | `text` or `url` | A sound to play first: an `http://` or `https://` link to an MP3, WAV, OGG or similar file. | `"http://192.168.1.10/ding.mp3"` |
| `volume` | No | 0 to 200. 100 plays the sound as recorded. Default: the **Volume** setting of the Announcements plugin (100). | `80` |
| `duck` | No | How much quieter the channels get while it plays, in dB. `false` doesn't make them quieter. Left out: **Duck amount** in **Settings › Advanced**. | `18` |

```yaml
action: mqtt.publish
data:
  topic: sonorium/announce/set
  payload: '{"channels": ["Kitchen", "Office"], "text": "Dinner is ready", "volume": 90}'
```

What happens:

- A message without `channels` is ignored, so a mistake doesn't sound throughout the house. The log says **sonorium/announce/set needs 'channels'**.
- A message that isn't a JSON object is ignored (**needs a JSON object**).
- A channel with its Announcements switch off is skipped.
- A stopped channel is started for the announcement and stopped after it (the plugin's setting **Announce on stopped channels**, on by default).
- Announcements play on a channel whatever its owner or quiet hours say (see [Zones](Zones)).
- Without text to speech (Docker with no Home Assistant linked), only the chime plays.

`sonorium/announce/<channel id>/set` does the same for one channel: plain text, or the JSON object without `channels`. It is the command topic of the channel's notify entity.

More on announcements, the plugin's settings and other ways to send them: [Announcements](Announcements).

---

## Entities from older versions

Sonorium clears entities that older versions made and that no longer exist, each time it starts:

- `select.sonorium_<channel>_sequence`, from test builds before sequences became options of the Preset select;
- the single `media_player.sonorium` and old global entities from versions before 1.2.

An old entity that stays in Home Assistant after a restart of Sonorium can be deleted in Home Assistant: **Settings › Devices & services › Entities**, pick the entity, then **Delete**.

If entities don't appear, see [Troubleshooting](Troubleshooting).
