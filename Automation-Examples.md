# Automation Examples

Home Assistant automations for Sonorium: alarms, schedules, sequences, playlists and announcements. They use the entities listed in [MQTT Entities](MQTT-Entities) and Home Assistant's current automation format (`triggers:`, `conditions:`, `actions:`).

The examples use channels named **Living Room**, **Kitchen**, **Office** and **Kids Room**, the themes **A Rainy Day... Or is it?**, **Tavern** and **Sleigh Ride**, the sequence **Storm builds** and the playlist **Evening wind-down**. Replace them with yours. Theme, preset, sequence and playlist names must be written exactly as Sonorium shows them, capitals and punctuation included.

## How to add an example

1. In Home Assistant, open **Settings › Automations & scenes**.
2. Click **Create automation**, then **Create new automation**.
3. Click **⋮** in the top right, then **Edit in YAML**.
4. Delete what is in the box and paste the example.
5. Click **Save**, and give the automation a name if Home Assistant asks for one.

To try an automation without waiting for its trigger, open it, click **⋮** in the top right, then **Run actions**.

---

## Changing theme, then preset

A theme's presets and sequences become options of the channel's Preset select a moment after the theme changes. Home Assistant refuses an option it doesn't know yet, so an automation that changes the theme and then picks a preset waits for the option to appear:

```yaml
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_theme
    data:
      option: "A Rainy Day... Or is it?"
  - wait_template: >
      {{ 'Mild Summer Storm' in state_attr('select.sonorium_living_room_preset', 'options') }}
    timeout: "00:00:10"
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_preset
    data:
      option: "Mild Summer Storm"
```

Without a preset step, a new theme starts on its default preset.

---

## Morning alarm

Wake up to rain at 7:00 on weekdays, at a low volume.

```yaml
alias: Morning rain
description: Rain in the Living Room at 7:00 on weekdays
triggers:
  - trigger: time
    at: "07:00:00"
conditions:
  - condition: time
    weekday:
      - mon
      - tue
      - wed
      - thu
      - fri
actions:
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_theme
    data:
      option: "A Rainy Day... Or is it?"
  - wait_template: >
      {{ 'Were those sprinkles?' in state_attr('select.sonorium_living_room_preset', 'options') }}
    timeout: "00:00:10"
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_preset
    data:
      option: "Were those sprinkles?"
  - action: number.set_value
    target:
      entity_id: number.sonorium_living_room_volume
    data:
      value: 25
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_living_room_play
mode: single
```

The sound fades in when the channel starts.

---

## Wake up slowly

Home Assistant gets no volume ramp from Sonorium; a `repeat` in the automation builds one. This starts the channel at 10 % and adds 5 % every minute until it reaches 60 % (ten steps, ten minutes).

```yaml
alias: Slow wake-up
description: Living Room from 10 % to 60 % over ten minutes
triggers:
  - trigger: time
    at: "06:45:00"
actions:
  - action: number.set_value
    target:
      entity_id: number.sonorium_living_room_volume
    data:
      value: 10
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_living_room_play
  - repeat:
      count: 10
      sequence:
        - delay:
            minutes: 1
        - action: number.set_value
          target:
            entity_id: number.sonorium_living_room_volume
          data:
            value: "{{ 10 + repeat.index * 5 }}"
mode: single
```

The same pattern with `- repeat.index * 5` and a lower start makes a fade to sleep; finish it with `switch.turn_off`.

---

## Stop after a while

Stop the Living Room 45 minutes after it starts in the evening.

```yaml
alias: Living Room sleep timer
triggers:
  - trigger: state
    entity_id: switch.sonorium_living_room_play
    to: "on"
conditions:
  - condition: time
    after: "20:00:00"
    before: "23:59:00"
actions:
  - delay:
      minutes: 45
  - action: switch.turn_off
    target:
      entity_id: switch.sonorium_living_room_play
mode: restart
```

`mode: restart` starts the 45 minutes again when the channel is stopped and started in between.

---

## Stop every channel at night

```yaml
alias: Quiet house
triggers:
  - trigger: time
    at: "01:00:00"
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_stop_all
mode: single
```

**Sonorium Stop All** stops every channel and stays off, ready for the next time.

---

## Change the preset on a schedule

The Kids Room's sleigh ride gets carols in the late afternoon and goes back to just the ride at bedtime.

```yaml
alias: Kids Room presets
triggers:
  - trigger: time
    at: "17:30:00"
    id: carols
  - trigger: time
    at: "19:30:00"
    id: quiet
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: carols
        sequence:
          - action: select.select_option
            target:
              entity_id: select.sonorium_kids_room_preset
            data:
              option: "Caroling in the sleigh"
      - conditions:
          - condition: trigger
            id: quiet
        sequence:
          - action: select.select_option
            target:
              entity_id: select.sonorium_kids_room_preset
            data:
              option: "Just the ride"
mode: single
```

A playing channel glides to the new preset over 3 seconds. The channel has to be on the theme that has these presets (**Sleigh Ride** here); Home Assistant refuses an option the select doesn't have.

---

## Start a sequence

A sequence plays some of a theme's presets in turn, gliding from one to the next (see [Sequences and Playlists](Sequences-and-Playlists)). A theme's sequences are options of the channel's Preset select, as "*name* (sequence)".

```yaml
alias: Bedtime storm
description: A storm that builds in the Living Room at 22:00
triggers:
  - trigger: time
    at: "22:00:00"
actions:
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_theme
    data:
      option: "A Rainy Day... Or is it?"
  - wait_template: >
      {{ 'Storm builds (sequence)' in state_attr('select.sonorium_living_room_preset', 'options') }}
    timeout: "00:00:10"
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_preset
    data:
      option: "Storm builds (sequence)"
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_living_room_play
mode: single
```

The sequence starts from its first preset. `sensor.sonorium_living_room_step` shows the step it is on, for example `Storm builds: Mild Summer Storm (2/3)`. Picking a preset, or `(None)`, ends the sequence.

---

## Start a playlist

A playlist plays themes one after another (see [Sequences and Playlists](Sequences-and-Playlists)).

```yaml
alias: Evening playlist
triggers:
  - trigger: time
    at: "19:00:00"
actions:
  - action: select.select_option
    target:
      entity_id: select.sonorium_office_playlist
    data:
      option: "Evening wind-down"
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_office_play
mode: single
```

The playlist starts from its first entry. To take it off the channel and keep the theme playing, pick `(None)`:

```yaml
  - action: select.select_option
    target:
      entity_id: select.sonorium_office_playlist
    data:
      option: "(None)"
```

### Skip to the next entry

A button, a remote or a voice command can move the playlist on. With no playlist, Next moves a sequence to its next preset.

```yaml
alias: Next soundscape
triggers:
  - trigger: state
    entity_id: input_button.next_soundscape
actions:
  - action: button.press
    target:
      entity_id: button.sonorium_office_next
mode: single
```

Create `input_button.next_soundscape` first: **Settings › Devices & services › Helpers › Create helper › Button**, named "Next soundscape". Next does nothing while the channel is stopped.

---

## Several channels at once

Most actions take a list of entities.

```yaml
alias: Whole house rain
triggers:
  - trigger: state
    entity_id: input_boolean.whole_house_rain
    to: "on"
actions:
  - action: select.select_option
    target:
      entity_id:
        - select.sonorium_living_room_theme
        - select.sonorium_office_theme
        - select.sonorium_kitchen_theme
    data:
      option: "A Rainy Day... Or is it?"
  - action: number.set_value
    target:
      entity_id:
        - number.sonorium_living_room_volume
        - number.sonorium_office_volume
        - number.sonorium_kitchen_volume
    data:
      value: 35
  - action: switch.turn_on
    target:
      entity_id:
        - switch.sonorium_living_room_play
        - switch.sonorium_office_play
        - switch.sonorium_kitchen_play
mode: single
```

Create `input_boolean.whole_house_rain` first: **Settings › Devices & services › Helpers › Create helper › Toggle**.

---

## Sound when someone comes in

Start the Living Room when motion is seen and it isn't already playing.

```yaml
alias: Living Room motion
triggers:
  - trigger: state
    entity_id: binary_sensor.living_room_motion
    to: "on"
conditions:
  - condition: state
    entity_id: switch.sonorium_living_room_play
    state: "off"
actions:
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_living_room_play
mode: single
```

The channel plays the theme and preset it had.

---

## Doorbell announcement

Each channel has a notify entity that speaks a message on it with Home Assistant's text to speech: the channel gets quieter, the message plays, the channel comes back. A stopped channel is started for the message and stopped after it. See [Announcements](Announcements).

```yaml
alias: Doorbell
triggers:
  - trigger: state
    entity_id: binary_sensor.doorbell
    to: "on"
actions:
  - action: notify.send_message
    target:
      entity_id:
        - notify.sonorium_kitchen_announce
        - notify.sonorium_living_room_announce
    data:
      message: Someone is at the door
mode: single
```

A chime before the words: send the message as JSON with a `url`.

```yaml
    data:
      message: '{"url": "http://192.168.1.10/ding.mp3", "text": "Someone is at the door", "volume": 90}'
```

The sound file has to be reachable from Sonorium at that address (`http://` or `https://`).

---

## Nap time: no announcements

While a child naps, announcements skip the Kids Room; they are back on when the nap ends. The **Announcements** switch is the same as **Announcements** in the channel's editor.

```yaml
alias: Nap time
triggers:
  - trigger: state
    entity_id: input_boolean.nap_time
    to: "on"
    id: start
  - trigger: state
    entity_id: input_boolean.nap_time
    to: "off"
    id: end
actions:
  - choose:
      - conditions:
          - condition: trigger
            id: start
        sequence:
          - action: switch.turn_off
            target:
              entity_id: switch.sonorium_kids_room_announcements
          - action: select.select_option
            target:
              entity_id: select.sonorium_kids_room_theme
            data:
              option: "Sleigh Ride"
          - action: switch.turn_on
            target:
              entity_id: switch.sonorium_kids_room_play
      - conditions:
          - condition: trigger
            id: end
        sequence:
          - action: switch.turn_on
            target:
              entity_id: switch.sonorium_kids_room_announcements
          - action: switch.turn_off
            target:
              entity_id: switch.sonorium_kids_room_play
mode: queued
```

Create `input_boolean.nap_time` first (**Settings › Devices & services › Helpers › Create helper › Toggle**, named "Nap time"). The doorbell example above then announces in the other channels only.

---

## Announce on several channels through MQTT

One message for several channels, by name, through Sonorium's MQTT topic `sonorium/announce/set` (see [sonorium/announce/set](MQTT-Entities#sonoriumannounceset)).

```yaml
alias: Washer done
triggers:
  - trigger: state
    entity_id: sensor.washer_status
    to: "finished"
actions:
  - action: mqtt.publish
    data:
      topic: sonorium/announce/set
      payload: >
        {"channels": ["Kitchen", "Office"],
         "url": "http://192.168.1.10/ding.mp3",
         "text": "The washer is done",
         "volume": 80,
         "duck": 18}
mode: single
```

| Field | What it does |
|---|---|
| `channels` | Channel names or ids, a list, or `"all"`. Needed: a message without it is ignored. |
| `text` | Words to speak. |
| `url` | A sound to play first. |
| `volume` | 0 to 200; 100 plays the sound as recorded. |
| `duck` | How many dB quieter the channels get while it plays; `false` keeps them as they are. |

Channels with their Announcements switch off are skipped.

---

## A voice command

A script can be started by a voice assistant ("Play rain in the living room").

```yaml
alias: Rain in the Living Room
sequence:
  - action: select.select_option
    target:
      entity_id: select.sonorium_living_room_theme
    data:
      option: "A Rainy Day... Or is it?"
  - action: switch.turn_on
    target:
      entity_id: switch.sonorium_living_room_play
mode: single
```

Add it at **Settings › Automations & scenes › Scripts › Add script › Create new script**, then **⋮ › Edit in YAML**. Expose the script to your voice assistant in **Settings › Voice assistants › Expose**.

---

## When something doesn't happen

- Open the automation, click **⋮ › Traces**: each step shows what Home Assistant sent and any error, such as an option the select doesn't have.
- Sonorium's log (**Settings › Logs**) has a line for every command it receives, for example `MQTT command: sonorium/living_room/preset/set = Storm builds (sequence)`, and says why it ignored one (see [Logs](Troubleshooting#logs)).
- Check names in **Developer tools › States**: type `sonorium_` in the filter, click an entity and look at its `options`.
