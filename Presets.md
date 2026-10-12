# Presets

A preset is a saved version of a theme's mix. The sound files stay the same; what changes is how each one plays. One "Rainstorm" theme can hold a gentle drizzle, a heavy storm with frequent thunder and a quiet version for sleeping, each as a preset, instead of three copies of the theme.

Presets are made and changed in the [Theme Editor](Theme-Editor), by an Admin. Any user who can play channels picks them on a channel (see [How to pick a preset on a channel](#how-to-pick-a-preset-on-a-channel)).

---

## What a preset stores

For every track:

- its **Volume** (for Ebb & Flow, both knobs)
- its **Interval** (Intermittent) or **Duration** (Ebb & Flow)
- its **Mode**
- whether it is muted
- **Gapless**
- Ebb & Flow's **Rise**, **Pause between plays** and **Pause** range

For every group:

- its **Volume**, its **Interval** or **Duration**, and whether it is muted
- an Intermittent group's **Gap**, so one preset can bring the thunder more often than another
- an Ebb & Flow group's **Pause between plays** and **Same Rise for every file**

A preset does **not** store the theme's name, icon, description or categories, a group's kind or **Crossfade** (they belong to the theme), or a file's **Fade in** and **Fade out** (they belong to the file). Speakers and the channel's volume belong to the channel.

**Each channel picks its preset.** Two channels can play the same theme with different presets, for example the quiet version in the bedroom and the storm in the living room.

**Switching presets is smooth.** Picking a preset on a playing channel glides the mix to it over 3 seconds: volumes and intervals move gradually, and tracks the preset turns on or off fade in or out. The channel doesn't stop.

**Default settings** on a channel (**— Current settings —** in the Theme Editor) is the theme with no preset: the values set in the editor.

---

## The default preset

A theme can have one default preset, marked **★**. When a channel is given the theme, Sonorium picks its default preset with it. The first preset made in a theme becomes its default; when the default preset is deleted, the first one left takes its place.

### How to set the default preset

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit** (see [Theme Editor](Theme-Editor#how-to-open-the-theme-editor)).

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-default.png)

**3:** Click the **Preset** field at the bottom of the window. The list opens.

**4:** Click the **☆** next to the preset. It becomes **★**, the message says it "is the default", and the star moves off the old default.

**5:** Click **Save theme**.

**Set as default** in the presets **⋯** menu does the same for the loaded preset (see [The presets ⋯ menu](#the-presets--menu)).

---

## Preset marks

- **★** marks the theme's default preset.
- **⚭** (two overlapping circles) marks a preset that turns on a file linked from another theme (see [Files from another theme](Theme-Editor#files-from-another-theme)).
- The sequence icon (a square, a triangle and a circle) marks a sequence, listed after the presets (see [Sequences and Playlists](Sequences-and-Playlists)).

The marks show in the Theme Editor's **Preset** list, on the channel cards and in a channel's Edit window.

---

## How to create a preset

A new preset is made from the mix as it is in the editor at that moment.

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit**.

Set up the mix the way you want it: volumes, modes, mutes and so on (see [Track Settings](Track-Settings)). To start from an existing preset, pick it in the **Preset** field first.

![Steps 3 to 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-new.png)

**3:** Click **New**, at the bottom of the window. The **New preset** box opens.

**4:** Type a name for the preset, for example "Evening calm" (up to 80 characters).

**5:** Click **OK**. The preset is saved and is now the one loaded in the **Preset** field; the message says "Saved".

**6:** Click **Save theme**. The editor closes.

The preset is now in the **Preset** list of every channel playing this theme, and can be a step of a [sequence](Sequences-and-Playlists). Two presets of a theme can't have the same name: a taken name shows "A preset with that name exists".

**Keyboard:** press the Enter key instead of clicking **OK**; press the Esc key to close the box.

---

## How to change a preset

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-pick.png)

**3:** Click the **Preset** field at the bottom of the window. The list shows **— Current settings —**, then the presets, then the sequences.

**4:** Click the preset. Its values are loaded into the editor and the message says "Loaded "Rain shower"".

Make your changes in the track list. As soon as the mix differs from the preset, **Mix changed** appears next to the buttons, and **Reload** appears next to **New** (it loads the preset again, dropping your changes).

![Steps 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-save.png)

- **A: Mix changed:** the mix differs from the loaded preset.

**5:** Click **Save preset**. The message says "Saved" and **Mix changed** goes away.

**6:** Click **Save theme**. The editor closes.

**When channels hear it:** a channel playing this preset keeps its saved values while you edit; when you click **Save preset**, it glides to the new values over 3 seconds. Changes are heard at once with **Preview mix**, and on channels playing the theme with no preset, because loading a preset in the editor copies its values into the theme's settings. **Cancel** puts the theme's settings back.

---

## The presets ⋯ menu

![The presets menu](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-menu.png)

The **⋯** next to the **Preset** field. Every item but **Import…** acts on the loaded preset, and can't be clicked while **— Current settings —** is loaded.

- **A: Rename…:** channels and sequences that use the preset follow the new name (see [How to rename a preset](#how-to-rename-a-preset)).
- **B: Set as default:** makes the loaded preset the theme's default. Can't be clicked when it already is.
- **C: Import…:** adds a preset from preset text exported from another theme or another Sonorium.
- **D: Export:** shows the loaded preset as text, to copy.
- **E: Delete…:** asks before deleting the loaded preset (see [How to delete a preset](#how-to-delete-a-preset)).

Exporting a whole theme (see [How to export a theme](Themes#how-to-export-a-theme)) includes all its presets and sequences.

### How to rename a preset

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit**.

**3:** Click the **Preset** field.

**4:** Click the preset (see the picture under [How to change a preset](#how-to-change-a-preset)).

![Steps 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-rename-1.png)

**5:** Click **⋯** next to the **Preset** field.

**6:** Click **Rename…**. The **Rename preset** box opens with the present name.

![Steps 7 and 8](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-rename-2.png)

**7:** Type the new name.

**8:** Click **OK**. The message says "Renamed to "Spring shower"".

**9:** Click **Save theme**.

Channels and sequences that use the preset keep using it under its new name.

### How to delete a preset

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit**.

**3:** Click the **Preset** field.

**4:** Click the preset.

![Steps 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-delete-1.png)

**5:** Click **⋯** next to the **Preset** field.

**6:** Click **Delete…**. A box asks **Delete "Rain shower"?**

![Step 7](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-delete-2.png)

**7:** Click **Delete**. The message says "Deleted "Rain shower"" and the **Preset** field goes back to **— Current settings —**.

**8:** Click **Save theme**.

### How to export a preset

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit**.

**3:** Click the **Preset** field.

**4:** Click the preset.

![Steps 5 and 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-export-1.png)

**5:** Click **⋯** next to the **Preset** field.

**6:** Click **Export**. The **Export Preset** window opens.

![Steps 7 and 8](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-export-2.png)

- **A: Preset JSON:** the preset as text: its name, and each track's settings.

**7:** Click **Copy to Clipboard**. The message says "Copied to clipboard". Paste the text wherever you keep it, or send it to someone.

**8:** Click **Close**.

### How to import a preset

Importing adds a preset from text made by **Export**. Settings for tracks this theme doesn't have are dropped; tracks the text doesn't mention follow the theme's settings.

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** On the theme's card, click **Edit**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-import-1.png)

**3:** Click **⋯** next to the **Preset** field.

**4:** Click **Import…**. The **Import Preset** window opens.

![Steps 5 to 7](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-import-2.png)

**5:** Type a name in **Preset Name**, for example "Light rain". Left empty, the preset keeps the name in the text.

**6:** Click the **Preset JSON** box and paste the exported text.

**7:** Click **Import**. The message says "Imported preset: Light rain" and the preset is added to the list. An imported preset is never the default.

**8:** Click **Save theme**.

Text that isn't a preset shows "Import failed:" followed by the reason, and nothing is added.

---

## How to pick a preset on a channel

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/presets-channel.png)

**1:** On the **Channels** page, click the channel's **Preset** field. The list opens: **Default settings** (the theme with no preset), the presets, then the theme's sequences.

**2:** Click the preset. A playing channel glides to it over 3 seconds, without stopping.

Picking a preset stops a sequence that was running on the channel. More on channels: [Channels](Channels#change-the-preset-or-start-a-sequence). In Home Assistant, each channel's preset is a select entity (see [MQTT Entities](MQTT-Entities#preset)).

---

## Preset ideas

- **Time of day:** for a forest theme, "Morning" with birds often (a high Interval) and the owl muted; "Evening" with birds rarely and crickets and the owl on.
- **Work and rest:** "Focus" mutes the sounds that catch your attention (bird calls, thunder) and lowers the base; "Relax" turns everything on.
- **A storm that builds:** "Distant storm" (thunder rarely, light rain), "Approaching" (thunder more often, more wind), "Overhead" (thunder often, heavy rain), "Aftermath" (light rain, no thunder). Put them in a [sequence](Sequences-and-Playlists) and the storm rolls in and clears.
- **Steady or changing rain:** for Ebb & Flow rain, knobs close together and a long Duration for steady rain; far apart for rain that gets heavier and lighter.

Name presets for what they sound like or when you'd use them: "Calm morning" says more than "Preset 1". Make the one most people would want the default.
