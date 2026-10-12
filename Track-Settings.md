# Track Settings

This page explains how Sonorium decides when, and how loudly, each sound file in a theme plays: the four playback modes, the three kinds of group, and every setting on a track or group, with its range and default. All of them are set in the [Theme Editor](Theme-Editor). The editor's **?** button holds a short version of this page.

Think of a theme as a small band. Each track is a player, and these settings are the instructions you hand each one: some play the whole time, some only now and then, some get louder and quieter as they go.

Some values behind these settings are the same for every theme, for example the longest wait of an Intermittent track or how long a mute takes to fade. They are on [Advanced Settings](Advanced-Settings#values); this page gives their defaults.

---

## Playback modes

Every track has a **Mode**, and the mode decides which section of the editor it sits in:

| Mode | What the track does | Typical sounds |
|---|---|---|
| **Unassigned** | Nothing: it is kept in the theme but not played. | New uploads, waiting to be sorted |
| **Background** | Plays all the time, looping smoothly. | Steady rain, a stream, a fire, room tone |
| **Intermittent** | Plays once, goes quiet for a while, then plays again. | A bird call, a thunder crack, a door |
| **Ebb & Flow** | Plays all the time, drifting between a lowest and a highest volume. | Wind, surf, rain that gusts |

Change a track's **Mode**, or drag it into another section, and it moves there and plays that way. A track in a group plays its group's way (see [Groups](#groups)).

---

## Settings every track has

| Setting | Where | Range | Default | What it does |
|---|---|---|---|---|
| **Volume** | Track row | 0–100% | 100% | The track's level in the mix. In Ebb & Flow it has two knobs (see [Ebb & Flow](#ebb--flow)). |
| **Mute** | Track row | on / off | off | Silences the track but keeps its settings. Muting and unmuting fade over 3 seconds (**Switch fade** on Advanced Settings). |
| **Fade in** | Track's ⋯ menu | 0–30 s, steps of 0.5; empty is off | off | Fades the file in over that many seconds each time it starts. |
| **Fade out** | Track's ⋯ menu | 0–30 s; empty is off | off | Fades the file out each time it ends, including each loop. |

**Fade in and Fade out** are for recordings that start or end abruptly, with a click or a sudden cut. Leave them empty for sounds that should hit hard, like a thunder crack. Sequences and advanced transitions use them too (see [Sequences and Playlists](Sequences-and-Playlists#advanced-transitions)). They belong to the file: presets don't change them.

A track that joins or leaves the mix fades in or out over 6 seconds (**Track fade** on Advanced Settings).

**Reset track** in the track's ⋯ menu puts every setting on this page back to its default.

---

## Unassigned

**What it is:** a holding area. Uploads and files added from another theme land here.

**Why it exists:** a new file doesn't start playing in the middle of your mix before you've decided what it should do. Nothing in Unassigned is played, or even read from disk.

**What to do:** pick the file's **Mode**, or drag it into a section or a group. The row shows the file's length (for example 2:43) to help you decide.

---

## Background

**What it does:** the track plays all the time. When the file reaches its end, Sonorium blends the end into the start over 1.5 seconds (**Loop crossfade** on Advanced Settings), so you don't hear a seam.

**Use it for:** the base of a scene, the sound that is always there. One or two Background tracks (or one Merry-go-round group) are usually enough.

**Settings:**

- **Volume**, **Mute**, **Fade in**, **Fade out**: see [Settings every track has](#settings-every-track-has).
- **Gapless** (the track's ⋯ menu, outside groups; default off): loops the file end to start with no crossfade. Use it only for files made to loop perfectly. If you hear a click where the file starts over, turn it off.

![A Merry-go-round group and a Background track](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/track-settings-bg.png)

- **A: Crossfade:** the Merry-go-round group's overlap, in seconds.
- **B:** a track in the group plays as **Merry-go-round**.
- **C:** a Background track outside any group.

### Merry-go-round groups

**What it does:** a Background group plays one file at a time and crossfades into another file of the group, picked at random, never the same one twice in a row. It works like a DJ blending one record into the next: the sound never stops, and it never repeats the same way. A group with a single file crossfades into itself.

**Use it for:** three or more recordings of the same scene, for one long bed of sound that doesn't loop noticeably.

**Settings:**

- **Crossfade** (under the group's name): how many seconds one file overlaps the next. Empty means 10 seconds. The value is kept within the **Merry-go-round crossfade range** on Advanced Settings (1 to 60 seconds by default). If a recording fades in and out, set the Crossfade at least as long as that fade, so the next file is already playing while this one fades away. Presets don't change it.
- **Volume** and **Mute** (group row): apply to every track in the group.

**Example: a forest bed.** Three forest recordings of 3 to 5 minutes in a Background group, Crossfade 12 seconds. One plays; near its end the next, picked at random, fades in over 12 seconds as the first fades out. The bed never stops, and the order changes from pass to pass.

---

## Intermittent

**What it does:** the track plays its file once, from start to finish, then stays silent for a while before playing again.

**Use it for:** short sounds that would be annoying on a loop. A three-second bird call repeated back to back sounds like a broken record; heard every few minutes, it sounds like a bird.

**Settings:**

- **Interval** (track row, 0–100%, default 100%): the wait between plays. Higher comes back sooner; lower plays less often. In a group, it sets how fast the track's weight wears off instead (see [Intermittent groups](#intermittent-groups)).
- **Volume**, **Mute**, **Fade in**, **Fade out**: see [Settings every track has](#settings-every-track-has).

### How Interval sets the wait

The Interval slider picks a point between the shortest and the longest **Wait between plays** on Advanced Settings: 3 minutes at 100% and 30 minutes at 0%, by default.

| Interval | Wait between plays |
|---|---|
| 100% | about 3 minutes |
| 75% | about 10 minutes |
| 50% | about 16½ minutes |
| 25% | about 23 minutes |
| 10% | about 27 minutes |
| 0% | about 30 minutes |

Each wait is varied by up to 30% either way (**Wait randomness** on Advanced Settings), so a track doesn't play on a fixed beat. At 50%, for example, each wait is somewhere between about 11½ and 21½ minutes.

**Example: an owl.** A 4-second owl call at 40% Interval waits about 19 minutes on average, anywhere between about 13 and 25. In an hour you hear it two or three times, never at the same spacing.

### Intermittent groups

**What it does:** an Intermittent group takes turns: only one of its tracks plays at a time, never overlapping. Think of a talking stick: only the track holding it plays, and it hands the stick on when its file ends. On its turn a track plays its whole file once, start to finish. The group decides when its tracks play.

**Use it for:** sounds that shouldn't pile up. Three thunder cracks at once sound fake; one at a time sounds like a storm. Songs from one musician are another example: a lute player can't play two songs at once.

**How the next track is picked (Weight):** each time a track plays, it gets heavier and less likely to be picked next. The weight wears off as other tracks play; a track's **Interval** sets how fast (higher wears off sooner, so the track comes round again sooner). The same track never plays twice in a row.

**Settings:**

- **Gap** (under the group's name, minutes, two boxes): after a track finishes, the group waits a random time between the two numbers before the next one starts. Empty means 2 minutes (**Gap after a group's track** on Advanced Settings). If only one box is filled, that value is used for both; if the second is smaller, they are swapped. Different groups don't wait for each other. Each preset keeps its Gap, so one preset can bring the thunder more often than another.
- **Volume**, **Interval** and **Mute** (group row): apply to every track in the group; Volume and Interval multiply each track's value.

**Example: songbirds.** A cuckoo, a jay and a wren in a group called "Songbirds", Gap 1 to 4 minutes. One bird calls; when its call ends the group waits between 1 and 4 minutes, then picks another bird, never the same one twice in a row. Set the cuckoo's Interval higher than the others' and it is picked more often.

---

## Ebb & Flow

Tracks can be configured with a minimum and maximum volume, and will automatically move to any value between those two limits randomly for a period of time. This interval is controlled by the Duration and Rise sliders.

Duration increases or decreases the amount of time the track is at a value, while the Rise increases or decreases the speed at which the track reaches that value.

**Use it for:** wind, surf, a bird chorus, rain that gusts: sounds that are always there but never at one level.

![The Ebb & Flow section](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/track-settings-ebb.png)

- **A: Pause between plays** of an Ebb & Flow group.
- **B:** the group's **Duration**.
- **C: Volume:** the two knobs of a track, lowest and highest level.
- **D: plays at:** the range the track really plays at once the group's Volume is applied.
- **E: Duration** of a track, from **Shorter** to **Longer**.

**Settings:**

| Setting | Where | Range | Default | What it does |
|---|---|---|---|---|
| **Volume** | Track row, two knobs | 0–100% each | 20% to 100% | The level drifts between the left knob (lowest) and the right knob (highest). A knob can't pass the other one. |
| **Duration** | Track row | **Shorter** to **Longer** (0–100%) | Longer (100%) | How long each rise and fall takes and how long the level holds. At **Shorter**, glides take 2 to 6 seconds and holds 2 to 10 seconds; at **Longer**, glides take 15 to 40 seconds and holds 20 to 60 seconds; in proportion between. |
| **Rise** | Track's ⋯ menu | **Gradual** to **Sudden** | Gradual | How fast it rises compared with how it falls. **Gradual**: every rise and fall has the same smooth curve. **Sudden**: a rise takes up to 85% less time and starts fast, and a fall takes up to 50% longer, like a gust. |
| **Pause between plays** | Track's ⋯ menu | on / off | off | Off: the file loops and is always heard. On: it plays once from start to finish, fades out at its end, then pauses before it comes back. |
| **Pause** | Track's ⋯ menu | seconds, two boxes | 30 to 300 | With Pause between plays on: how long it stays quiet, picked at random between the two numbers each time (600 is 10 minutes). It also staggers when tracks first start, so they don't all begin together. |

**How the level moves:** each move is a step from where the level is, and usually keeps going the same way as the last one; it turns back about a third of the time (**Turn chance** on Advanced Settings), and always at a knob. So it drifts rather than swinging between the two knobs. Now and then (12% of the time, **Long pause chance**), it holds two to four times longer than usual.

An Ebb & Flow track that is switched on (by a preset, a sequence step or unmuting) starts from the beginning of its file and rises from silence over about 6 seconds.

**Example: a breezy day.** Use the same wind recording twice:

- **A steady breeze:** a narrow range (30 to 70%), Duration near **Longer**, Rise **Gradual**. The wind stays near one level and drifts slowly.
- **Gusts:** a wide range (10 to 90%), Duration near **Shorter**, Rise near **Sudden**. The wind jumps up quickly, holds briefly and eases back down.

Together they make one breezy day. Turn on **Pause between plays** for the gusts, with a Pause of 60 to 600 seconds, and the gusts come and go completely between quiet spells.

### Ebb & Flow groups

**What it does:** every file in the group plays at once, each moving between its own lowest and highest volume. Each file keeps its own settings; the group's **Volume** and **Duration** scale them down together.

**Settings:**

- **Pause between plays** (under the group's name, default off): on, every file in the group pauses between plays, at staggered times, so at least one is always playing: a file only fades out for its pause while another unmuted file of the group plays, and a paused file comes back at once if none is playing. The group is never silent. Off, each file follows its own Pause between plays, so you can keep one file always playing and let the others come and go. While the group's switch is on, the files' own switch shows "set by group".
- **Same Rise for every file** (the group's ⋯ menu, default off): one Rise for the whole group instead of each file's own. Switched on, it starts halfway between **Gradual** and **Sudden**.
- **Volume**, **Duration** and **Mute** (group row): apply to every track in the group.

**Example: rain on the leaves.** "Rain on leaves" and "Dripping branches" in an Ebb & Flow group with Pause between plays on. One of them is always playing; they take their pauses at different times, so the rain thickens and thins without stopping.

---

## Groups

| Section | Group kind | Tracks in it | Group row controls | Under the name |
|---|---|---|---|---|
| Background | **Merry-go-round** | One plays at a time, crossfading into the next | Volume, Mute | Crossfade |
| Intermittent | Takes turns | One plays at a time, a Gap between them | Volume, Interval, Mute | Gap |
| Ebb & Flow | **Ebb & Flow** | All play at once | Volume, Duration, Mute | Pause between plays |

A group's sliders multiply its tracks' values: a track at 50% in a group at 50% plays at 25%. The track row shows the result as "plays at …". Muting the group mutes every track in it. The group's Volume, Interval or Duration, Mute, Gap, Pause between plays and Same Rise are saved in presets; its Crossfade and its kind are not.

How to make groups and move tracks is on [Theme Editor](Theme-Editor#how-to-make-a-group).

---

## Changes and presets

Changes in the editor are heard at once with **Preview mix**, and on channels playing the theme with no preset. A channel playing a preset hears them after **Save preset**, gliding to the new values over 3 seconds. Which settings a preset keeps is listed on [Presets](Presets#what-a-preset-stores).

---

## Recipe: building a soundscape

1. **Base.** Pick one or two steady sounds that set the scene (a stream, a fire, room tone) and put them in **Background**, or several recordings of one scene in a Merry-go-round group.
2. **Movement.** Pick two or three sounds that should swell and ease off (wind, a bird chorus, surf). Put them in **Ebb & Flow** and set their Volume range, Duration and Rise.
3. **Accents.** Pick a few short sounds (a bird call, a branch snapping, a dog) and put them in **Intermittent** at 15 to 40% Interval.
4. **Turns.** Put accents that shouldn't overlap in an Intermittent group.
5. **Balance.** Click **Preview mix** and adjust volumes until no single sound takes over.
6. **Save presets.** Save the mix as a preset, then make variations such as "Morning" and "Night" (see [Presets](Presets)). A [sequence](Sequences-and-Playlists) can glide from one to the next.
