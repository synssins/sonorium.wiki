# Dashboard Examples

Ready-made dashboard cards for Sonorium: some with [Sonorium's cards](Dashboard-Cards), the rest with the cards that come with Home Assistant. They use the entities listed in [MQTT Entities](MQTT-Entities).

The examples use channels named **Living Room**, **Kitchen**, **Office** and **Kids Room**. Replace `living_room`, `kitchen`, … with your channels' part of the entity ids (see [Entity names](Home-Assistant-Integration#entity-names)). To see your entity ids, open **Developer tools › States** in Home Assistant and type `sonorium_` in the filter.

## How to add an example

1. Open the dashboard in Home Assistant and click the pencil in the top right to edit it.
2. Click **Add card** (in a section, the **+**).
3. Scroll to the bottom of the list and click **Manual**.
4. Delete what is in the box and paste the example.
5. Click **Save**.

---

## With Sonorium's cards

These need Sonorium's cards in Home Assistant (see [How the cards get into Home Assistant](Dashboard-Cards#how-the-cards-get-into-home-assistant)). A channel is named by its id (`c43c0033` here); picking the channel in the card editor fills it in.

### One tile per channel

```yaml
type: custom:sonorium-card
layout: tile
channel: all
```

### One channel with every control, and the others as a list

```yaml
type: vertical-stack
cards:
  - type: custom:sonorium-card
    layout: channel
    channel: c43c0033
  - type: custom:sonorium-card
    layout: all
    channel: all
    show_volume: false
```

### A bedside player

A Player without the step line, and a button that stops every channel:

```yaml
type: vertical-stack
cards:
  - type: custom:sonorium-card
    layout: player
    channel: 558b799e
    show_step: false
  - type: button
    name: Stop everything
    icon: mdi:stop-circle
    tap_action:
      action: perform-action
      perform_action: switch.turn_on
      target:
        entity_id: switch.sonorium_stop_all
```

---

## With Home Assistant's cards

### One channel

An **Entities** card with every control of one channel. The Theme, Preset and Playlist selects open a list; the volume is a slider.

```yaml
type: entities
title: Living Room
show_header_toggle: false
entities:
  - entity: switch.sonorium_living_room_play
    name: Play
  - entity: select.sonorium_living_room_theme
    name: Theme
  - entity: select.sonorium_living_room_preset
    name: Preset or sequence
  - entity: select.sonorium_living_room_playlist
    name: Playlist
  - entity: sensor.sonorium_living_room_step
    name: Step
  - entity: button.sonorium_living_room_next
    name: Next
  - entity: number.sonorium_living_room_volume
    name: Volume
  - entity: switch.sonorium_living_room_speakers_muted
    name: Speakers muted
  - entity: switch.sonorium_living_room_announcements
    name: Announcements
  - entity: sensor.sonorium_living_room_status
    name: Status
  - entity: sensor.sonorium_living_room_speakers
    name: Speakers
```

### Tiles with controls

**Tile** cards with features: the preset list and the volume under the channel's Play switch.

```yaml
type: grid
columns: 2
square: false
cards:
  - type: tile
    entity: switch.sonorium_living_room_play
    name: Living Room
    icon: mdi:weather-pouring
  - type: tile
    entity: select.sonorium_living_room_preset
    name: Preset
    features:
      - type: select-options
  - type: tile
    entity: switch.sonorium_kitchen_play
    name: Kitchen
    icon: mdi:glass-mug-variant
  - type: tile
    entity: number.sonorium_kitchen_volume
    name: Volume
    features:
      - type: numeric-input
        style: slider
```

### Play and stop buttons for every channel

```yaml
type: horizontal-stack
cards:
  - type: button
    entity: switch.sonorium_living_room_play
    name: Living Room
    icon: mdi:weather-pouring
    tap_action:
      action: toggle
  - type: button
    entity: switch.sonorium_kitchen_play
    name: Kitchen
    icon: mdi:glass-mug-variant
    tap_action:
      action: toggle
  - type: button
    entity: switch.sonorium_office_play
    name: Office
    icon: mdi:desk
    tap_action:
      action: toggle
  - type: button
    entity: switch.sonorium_kids_room_play
    name: Kids Room
    icon: mdi:teddy-bear
    tap_action:
      action: toggle
```

The button lights up while its channel plays.

### Sonorium at a glance

A **Glance** card with the number of playing channels and each channel's status:

```yaml
type: glance
title: Sonorium
entities:
  - entity: sensor.sonorium_global_active_sessions
    name: Playing
  - entity: switch.sonorium_living_room_play
    name: Living Room
  - entity: switch.sonorium_kitchen_play
    name: Kitchen
  - entity: switch.sonorium_office_play
    name: Office
  - entity: switch.sonorium_kids_room_play
    name: Kids Room
```

A click on a channel opens its details window, where the switch plays or stops it.

### One set of controls for any channel

The Sonorium-wide entities act on the channel picked in **Sonorium Session**, like a remote with an input button. Pick a channel at the top, then use the controls under it.

```yaml
type: entities
title: Sonorium remote
show_header_toggle: false
entities:
  - entity: select.sonorium_session
    name: Channel
  - entity: switch.sonorium_global_play
    name: Play
  - entity: select.sonorium_global_theme
    name: Theme
  - entity: select.sonorium_preset
    name: Preset or sequence
  - entity: number.sonorium_volume
    name: Volume
  - entity: sensor.sonorium_status
    name: Status
  - entity: sensor.sonorium_speakers
    name: Speakers
  - type: divider
  - entity: sensor.sonorium_global_active_sessions
    name: Channels playing
  - entity: switch.sonorium_stop_all
    name: Stop all
```

### Controls only while a channel plays

A **Conditional** card shows its card only while the condition holds: here, while the Living Room plays.

```yaml
type: conditional
conditions:
  - condition: state
    entity: switch.sonorium_living_room_play
    state: "on"
card:
  type: entities
  title: Now playing in the Living Room
  entities:
    - entity: select.sonorium_living_room_preset
      name: Preset or sequence
    - entity: number.sonorium_living_room_volume
      name: Volume
    - entity: button.sonorium_living_room_next
      name: Next
```

### What a channel is doing

A **Markdown** card that reads the Status and Step sensors and the channel's recent changes:

```yaml
type: markdown
title: Living Room
content: >
  **{{ states('sensor.sonorium_living_room_status') }}**
  on {{ states('sensor.sonorium_living_room_speakers') }}

  {% set seq = state_attr('sensor.sonorium_living_room_step', 'sequence') %}
  {% set pl = state_attr('sensor.sonorium_living_room_step', 'playlist') %}
  {% if pl %}Playlist **{{ pl.name }}**, entry {{ pl.position + 1 }} of {{ pl.entries }}: {{ pl.theme_name }}{% endif %}
  {% if seq %}Sequence **{{ seq.name }}**, step {{ seq.step }} of {{ seq.steps }}: {{ seq.current_preset_name }}
  {% if seq.seconds_until_change %}(next in {{ (seq.seconds_until_change / 60) | round(0) | int }} min){% endif %}{% endif %}

  **Recent changes**
  {% for item in (state_attr('sensor.sonorium_living_room_status', 'recent') or [])[:5] %}
  - {{ as_timestamp(item.at) | timestamp_custom('%H:%M') }} {{ item.text }}
  {% endfor %}
```

For example:

> **Playing: A Rainy Day... Or is it?** on Living Room Sonos
>
> Sequence **Storm builds**, step 2 of 3: Mild Summer Storm (next in 9 min)
>
> **Recent changes**
> - 07:00 Sequence Storm builds started
> - 07:00 Started

The minutes are counted when the Step sensor last changed; the card doesn't count down between changes.

### A card for every channel

A **Grid** with one **Entities** card per channel:

```yaml
type: grid
columns: 2
square: false
cards:
  - type: entities
    title: Living Room
    entities:
      - entity: switch.sonorium_living_room_play
        name: Play
      - entity: select.sonorium_living_room_preset
        name: Preset
      - entity: number.sonorium_living_room_volume
        name: Volume
  - type: entities
    title: Kitchen
    entities:
      - entity: switch.sonorium_kitchen_play
        name: Play
      - entity: select.sonorium_kitchen_preset
        name: Preset
      - entity: number.sonorium_kitchen_volume
        name: Volume
  - type: entities
    title: Office
    entities:
      - entity: switch.sonorium_office_play
        name: Play
      - entity: select.sonorium_office_preset
        name: Preset
      - entity: number.sonorium_office_volume
        name: Volume
  - type: entities
    title: Kids Room
    entities:
      - entity: switch.sonorium_kids_room_play
        name: Play
      - entity: select.sonorium_kids_room_preset
        name: Preset
      - entity: number.sonorium_kids_room_volume
        name: Volume
```

---

## When a channel is renamed or deleted

- **Renamed:** the entity ids stay as they were, so these cards keep working. The entities' names change; a card with a `name:` keeps that name.
- **Deleted:** its entities leave Home Assistant, and the cards show them as unavailable or missing. Remove them from the card, or make a new channel and change the ids in the card.

Sonorium's cards name a channel by its id, which never changes. A Sonorium card showing a deleted channel says **Channel not found**.
