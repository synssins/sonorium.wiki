# Themes

A theme is a folder of sound files (tracks) that Sonorium mixes into one stream. Each track plays in a different way: some all the time, some now and then, some rising and falling. The result is a scene that keeps changing instead of a recording on repeat.

**Think of it like this:** a "Rainstorm" theme might hold separate recordings of rain, thunder, wind and distant traffic. Rather than a pre-recorded rainstorm on repeat, you hear rain falling on the ground, on the roof and in the leaves of the trees. Thunder comes now and then, as often as you set it to. The rain ebbs and flows in waves, as it does in real life. What you hear is a storm, not a loop.

This page covers the **Themes** page: finding, creating, importing, exporting and deleting themes, and their categories. What goes on inside a theme (its tracks, groups and presets) is set in the [Theme Editor](Theme-Editor). How each track plays is explained in [Track Settings](Track-Settings).

Only an Admin can create, change, import and delete themes; a User sees them (see [Sign-in and Users](Sign-in-and-Users)).

---

## The bundled themes

Sonorium comes with three themes:

| Theme | What it is | Presets |
|---|---|---|
| **A Rainy Day... Or is it?** | Light rain that can turn into a thunderstorm: rain and wind rise and fall, thunder cracks come and go. | Three presets, from light sprinkles (**Were those sprinkles?**) to a heavy storm; **Mild Summer Storm** is the default. Its sequence **Storm builds** plays them in order. |
| **Sleigh Ride** | Falling snow, a horse-drawn carriage and bells. | **Just the ride** (default) and **Caroling in the sleigh**. |
| **Tavern** | A medieval inn: a fire and pub chatter all the time, with glasses, cutlery, a door and a lute song now and then. | **Slow night at the inn** (default). |

They are ordinary themes: you can change them, export them or delete them.

---

## Opening the Themes page

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-open-1.png)

**1:** On the **Channels** page, click **Themes** in the menu on the left.

---

## The Themes page

![The Themes page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-parts.png)

- **A: Search themes:** finds themes whose name or description contains what you type. The **×** in the box clears it.
- **B: Category chips:** **All** shows every theme; **★ Favorites** shows the themes you starred; every other chip shows the themes in that category. The number on each chip is how many themes in it match the search. When nothing matches, the page says **No themes match**, with a **Clear filters** button.
- **C: Count:** how many themes Sonorium has. On a phone, a line above the list also says how many are shown, for example "3 themes".
- **D: Sort:** **Name** (A to Z), or **Most tracks** first.
- **E: Cards / List:** shows the themes as cards, or as a table with the columns **Name**, **Categories**, **Tracks** and **★**. A phone always shows cards. Sonorium remembers the choice in this browser.
- **F: ★:** adds the theme to **Favorites**, or removes it (☆). A message confirms "Added to favorites" or "Removed from favorites".
- **G: Preview:** plays the theme in this browser (see [The preview player](#the-preview-player)). It can't be clicked for a theme with no tracks.
- **H: Edit:** opens the theme in the [Theme Editor](Theme-Editor).
- **I: Channel badge:** the green badge names the channel playing this theme now. When several channels play it, it shows the first and "+1", "+2" and so on; point at it to see all their names.
- **J: ⋯:** **Export** and **Delete…** for this theme (see [How to export a theme](#how-to-export-a-theme) and [How to delete a theme](#how-to-delete-a-theme)).
- **K: Create theme:** see [How to create a theme](#how-to-create-a-theme).
- **L: ⋯:** **Import theme…**, **Manage categories…** and **Refresh**. **Refresh** scans the theme folders again, for themes copied in or changed on disk.
- **M: ?:** the page's help.

Each card also shows the theme's icon, its number of tracks ("14 tracks", or "No tracks"), its description and its categories.

---

## How to create a theme

A new theme is empty: you add its sound files in the Theme Editor afterwards.

**1:** On the **Channels** page, click **Themes** in the menu on the left (see [Opening the Themes page](#opening-the-themes-page)).

![Steps 2 to 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-create-2.png)

**2:** Click **Create theme** in the top right. The **New theme** box opens under the button.

**3:** Type a name for the theme, for example "Mountain Lake" (up to 80 characters).

**4:** Click **OK**.

The message "Created "Mountain Lake"" appears and the theme opens in the [Theme Editor](Theme-Editor), ready for its sound files (see [How to add sound files](Theme-Editor#how-to-add-sound-files)). If a category chip was selected on the Themes page, the new theme is put in that category.

To build a theme folder by hand instead, see [Theme Format](Theme-Format).

**Keyboard:** press the Enter key instead of clicking **OK**. Press the Esc key to close the box without creating a theme.

---

## How to import a theme

Importing adds a theme from a .zip file made by **Export** on another Sonorium (or on this one, as a backup).

**1:** On the **Channels** page, click **Themes** in the menu on the left.

![Steps 2 and 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-import-2.png)

**2:** Click **⋯** in the top right.

**3:** Click **Import theme…**. Your computer's file window opens.

**4:** Pick the .zip file and confirm (usually **Open**).

The message "Importing theme..." appears, then the theme is added to the list. What to expect:

- The imported theme always gets a new ID, so it never replaces a theme you already have. If a theme folder with the same name exists, the new folder gets "_1" (then "_2", and so on) after its name.
- Its sound files, settings, presets and sequences come with it.
- A theme from an older version of Sonorium is converted to the current format as it is imported.

---

## How to export a theme

Exporting saves a theme as a .zip file: its sound files, its settings (`metadata.json`), and its presets and sequences (`presets.json`). Files the theme uses from other themes (see [Files from another theme](Theme-Editor#files-from-another-theme)) are copied into the zip, so the exported theme is complete.

**1:** On the **Channels** page, click **Themes** in the menu on the left.

![Steps 2 and 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-export-2.png)

**2:** Click **⋯** on the theme's card.

**3:** Click **Export**.

The message "Preparing export..." appears, then the browser downloads the file, named after the theme's folder (for example `Tavern.zip`), and the message "Exported: Tavern.zip" confirms it. A large theme can take a few seconds.

The Theme Editor's **⋯** menu has the same command (**Export theme**).

---

## How to delete a theme

Deleting removes the theme's folder from disk, with its sound files, presets and sequences. It can't be undone: export the theme first if you may want it back.

**1:** On the **Channels** page, click **Themes** in the menu on the left.

![Steps 2 and 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-delete-2.png)

**2:** Click **⋯** on the theme's card.

**3:** Click **Delete…**. A box asks **Delete "Tavern"?**

![Step 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-delete-3.png)

**4:** Click **Delete**.

The message "Theme "Tavern" deleted" appears and the card disappears. Other themes that used one of its files (see [Files from another theme](Theme-Editor#files-from-another-theme)) now show that track as **Missing**.

**Keyboard:** press the Esc key to close the box without deleting.

---

## Categories

Categories sort themes into groups such as "Weather", "Nature" or "Christmas". A theme can be in several categories. Each category gets a chip on the Themes page.

### How to put a theme in a category

In the [Theme Editor](Theme-Editor), type the category's name in the **Categories** field and press the Enter key, then click **Save theme**. A name that doesn't exist yet creates the category. See [The top of the editor](Theme-Editor#the-top-of-the-editor).

### How to add a category

**1:** On the **Channels** page, click **Themes** in the menu on the left.

![Steps 2 and 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-categories-2.png)

**2:** Click **⋯** in the top right.

**3:** Click **Manage categories…**. The **Categories** window opens. It lists every category, with how many themes are in it.

![Steps 4 to 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-categories-3.png)

**4:** Click the **New category** box and type a name, for example "Ocean" (up to 60 characters).

**5:** Click **Add**. **Add** can't be clicked while the box is empty or the name already exists.

**6:** Click **Done**.

The new category gets a chip on the Themes page. It holds no themes until you put one in it.

**Keyboard:** press the Enter key instead of clicking **Add**; press the Esc key to close the window.

### How to delete a category

Deleting a category takes it off every theme in it. The themes stay.

**1:** On the **Channels** page, click **Themes** in the menu on the left.

**2:** Click **⋯** in the top right.

**3:** Click **Manage categories…** (see the pictures above).

![Step 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-categories-del-1.png)

**4:** Click the bin icon on the category's row. The row asks, for example, **Delete "Nature"? (1 theme)**.

![Step 5](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-categories-del-2.png)

**5:** Click **Delete**.

**6:** Click **Done**.

---

## The preview player

**Preview** plays a theme in the browser you're using, so you can hear it without sending it to a speaker. Speakers and channels are not touched. The theme plays with the theme's settings (no preset).

![The preview player](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/themes-preview.png)

- **A:** the theme being previewed, after **Local Preview:**.
- **B:** pause and play.
- **C:** the preview's volume, 0 to 100% (80% when it opens). It changes only this browser's volume.
- **D: ×:** stops the preview and closes the player.
- **E: Stop:** the card's **Preview** button becomes **Stop** while it plays.

Only one theme previews at a time: previewing another theme stops the first. The sound starts after a moment, while the browser fills its buffer. To hear a theme while you change it, use **Preview mix** in the [Theme Editor](Theme-Editor).

---

## Where theme folders live

Every theme is a folder in Sonorium's media folder:

- **Home Assistant app:** `/media/sonorium`, in Home Assistant's **media** folder (with the Samba share add-on, it is the `sonorium` folder in the `media` share).
- **Docker:** the folder you map to `/media/sonorium` in your compose file. In the example compose file it is `./sonorium/media` next to the compose file.

Each theme folder holds its sound files, a subfolder for each of its groups, and two settings files: `metadata.json` (the theme's name, description, icon, categories and each track's and group's settings) and `presets.json` (its presets and sequences). A theme folder copied into the media folder by hand shows up after **⋯ › Refresh** on the Themes page.

To build one by hand, see [Theme Format](Theme-Format).

---

## Building good themes

### The layer approach

Most good themes combine four kinds of sound:

| Layer | What it does | Examples | Playback mode |
|---|---|---|---|
| **Base** | The steady sound that sets the place | Steady rain, a stream, a fire, room tone | Background (several recordings in a Merry-go-round group) |
| **Movement** | Sounds whose level drifts | Wind, surf, a bird chorus | Ebb & Flow |
| **Accents** | Short sounds now and then | A bird call, a thunder crack, a door | Intermittent, Interval 15 to 40% |
| **Features** | Sounds that must not overlap | Songs, voices, thunder | An Intermittent group, so they take turns |

The modes are explained in [Track Settings](Track-Settings).

**Example: a forest morning.** A stream in Background, and three forest recordings in a Merry-go-round group for the bed. Wind in the leaves in Ebb & Flow with a narrow volume range, and gusts in Ebb & Flow with a wide one and a Sudden Rise. An owl and a woodpecker in Intermittent. A cuckoo, a jay and a wren in an Intermittent group, so only one bird calls at a time. The forest is never quite the same twice.

### Common mistakes

- **Everything in Background.** Every sound plays all the time, which is tiring and unnatural. Keep Background for one or two base sounds.
- **Short sounds in Background.** A 3-second bird call repeating every 3 seconds sounds like a broken record. Put short sounds in Intermittent.
- **Similar sounds that pile up.** Three thunder cracks at once sound fake. Put them in an Intermittent group so they take turns.
- **A recording that fades in and out, in Background.** The theme goes quiet each time it loops. Put it in a Merry-go-round group with a Crossfade at least as long as the file's fade, or set its **Fade in** and **Fade out** (see [Track Settings](Track-Settings)).

### Preparing sound files

- **Formats:** .mp3, .wav, .flac and .ogg.
- **Levels:** bring the files to similar loudness in an audio editor before uploading. The mix is easier to balance, and no file has to sit at a very low volume.
- **Sample rates:** use one sample rate for a theme's files (44.1 or 48 kHz) where you can.
- **Bit rates:** 128 kbps is enough for most ambient sound; 192 kbps or more for music.
- **Lengths:** longer files repeat less noticeably. Use files of a minute or more for Background, and keep files under 15 seconds for Intermittent accents.
