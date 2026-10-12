# Speakers

Sonorium plays sound on the speakers in your home. A channel sends one stream of audio to one or more speakers, and every speaker on the channel plays the same thing at the same time. Think of the channel as a radio station and the speakers as radios tuned to it.

This page covers where speakers come from, the **Speakers** page, speaker groups, and floors and areas. To make a channel and pick its speakers, see [How to make a channel](Channels#how-to-make-a-channel).

---

## Where speakers come from

### Home Assistant app

Every `media_player` entity in Home Assistant is listed, with the floor and area it has in Home Assistant. This covers Google Cast (Chromecast, Google Home, Nest), Sonos, Amazon Echo, Music Assistant players and any other speaker with a Home Assistant integration.

- **Sonos:** Sonorium plays to Sonos speakers directly, at the address Home Assistant's Sonos integration knows for them. Volume and stop still go through Home Assistant.
- **Google Cast:** Sonorium plays to Cast devices directly, at the address in Home Assistant's device registry. When it can't find the address, it asks Home Assistant to play the stream instead.
- Speakers on your network that Home Assistant doesn't know are not listed. To add them, switch on **Network speakers** on **Settings › Advanced** (see [Advanced Settings](Advanced-Settings)). After the restart, the Speakers page gains **Rescan network** and **Add speaker**, and Sonorium searches the network as in the Docker version.

### Docker

Sonorium searches your network for these kinds of speakers when it starts, and again every 10 minutes:

| Kind | Examples |
|---|---|
| Google Cast | Chromecast, Google Home, Nest Hub, Nest Audio, TVs with Chromecast built in |
| Sonos | Every Sonos speaker |
| DLNA / UPnP | Many network speakers and receivers (Yamaha, Denon and others) |
| AirPlay | AirPlay speakers and receivers |
| LinkPlay | Arylic, Up2Stream and other LinkPlay-based speakers |
| HEOS | Denon and Marantz HEOS speakers and receivers |

When Home Assistant is linked (**Settings › Connection**, see [Getting Started: Docker](Getting-Started-Docker#link-home-assistant)), its `media_player` speakers are listed as well, with their floors and areas.

A speaker the search doesn't find, for example one on another part of your network, can be added by its address (see [How to add a speaker by its address](#how-to-add-a-speaker-by-its-address)).

### One speaker found two ways

A speaker that Home Assistant knows and that Sonorium also finds on the network at the same address is listed once, with both sources on its row (**HA** and **Discovered**). **Play via** in its **⋯** menu picks the route Sonorium uses to play to it:

- **Home Assistant:** through Home Assistant. This is the default.
- **Google Cast (direct)**, **Sonos (direct)**, **DLNA (direct)**, **AirPlay (direct)**, **LinkPlay (direct)** or **HEOS (direct)**: straight to the speaker over your network. This route keeps working while Home Assistant is restarting or offline.

### Speakers start switched off

A speaker Sonorium finds for the first time has **Use** off. Sonorium only plays to speakers with **Use** on, and only those are offered when you build a channel. A speaker you add by its address is switched on when you add it.

---

## The Speakers page

Open it from the Channels page: click **Settings** in the menu on the left, then **Speakers** (see the first screenshot under [How to turn a speaker on](#how-to-turn-a-speaker-on)). Only an Admin sees Settings (see [Roles](Sign-in-and-Users#roles)).

### Toolbar and top bar

![The Speakers page toolbar](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-top.png)

- **A: Search speakers:** shows only the speakers whose name or address contains the text. The **×** in the box clears it.
- **B: All, Home Assistant, Discovered, Manual:** shows the speakers from one source. **Home Assistant** is there when Home Assistant is connected; **Discovered** and **Manual** when network speakers are on. The buttons are hidden when speakers come from one place only.
- **C: Hide offline:** hides speakers that can't be reached right now. It changes this list in this browser only; channels are not affected.
- **D: Last scan:** when the network was last searched and how many speakers it found, for example **Last scan 4 minutes ago · 5 found**. It shows **Scanning...** during a search and **Not scanned yet** before the first one. Shown when network speakers are on.
- **E: Rescan network:** searches the network again now. A search takes about 10 seconds; a message then says how many speakers were found (**Found 7 speakers**). Without network speakers (the Home Assistant app, as it comes), the button is **Refresh from HA** and reads the speaker list from Home Assistant again.
- **F: Count:** speakers with **Use** on / all speakers. **6 / 7** means six of seven are in use.
- **G: Add speaker:** adds a speaker by its address. Shown when network speakers are on.

Speakers are listed in sections by floor and area, such as **Ground Floor · Kitchen**. Speakers without an area are under **No area**. Each section header shows how many speakers it holds and how many of them are on (**1 of 1 on**). The arrow on the left of a section folds it away; this browser remembers it.

### One speaker's row

![One speaker's row](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-row.png)

- **A: Dot:** green when the speaker is online, dimmed when it can't be reached.
- **B: Name:** the name Sonorium uses. Click it to rename the speaker (see [How to rename a speaker](#how-to-rename-a-speaker)).
- **C: Source:** where the speaker comes from: **HA** (Home Assistant), **Discovered** (found on the network) or **Manual** (added by its address). A speaker found two ways shows two.
- **D: Type:** how Sonorium talks to it: **Cast**, **Sonos**, **DLNA**, **AirPlay**, **LinkPlay**, **HEOS**, **ESPHome** or **Denon / Marantz**. Home Assistant speakers of other kinds have no type badge.
- **E: Address:** the speaker's network address, or its Home Assistant entity ID (for example `media_player.kitchen`).
- **F: Area:** the area the speaker is in, in Sonorium. Channels and speaker groups can pick speakers by area.
- **G: Offset:** plays this speaker louder or quieter than the channel's volume: **−20%**, **−10%**, **0%**, **+10%** or **+20%**. Default **0%**.
- **H: Test:** plays a short chime on the speaker.
- **I: Use:** on, the speaker can be picked for channels, and speaker groups play on it. Off, it is left out everywhere.
- **J: ⋯:** more options (below). A small dot on it means the speaker was renamed or plays through a direct route.

Every change on a row is saved at once; there is no Save button.

### The speaker's ⋯ menu

![The speaker's menu](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-menu.png)

**1:** Click **⋯** on the speaker's row.

- **A: Rename:** opens the name for typing, as clicking the name does.
- **B: Reset name:** goes back to the name the speaker reports (or Home Assistant gives it). Can't be clicked when the name hasn't been changed; after a rename it shows the original name beside it.
- **C: Remove…:** shown for a speaker added by its address. You confirm with **Remove**. For a speaker that Home Assistant also knows, the item is **Remove the address added manually…** and removes only the added address; the Home Assistant speaker stays.

A speaker found two ways also has a **Play via** section in this menu, with one choice per route (see [One speaker found two ways](#one-speaker-found-two-ways)). The route in use has a dot.

---

## How to turn a speaker on

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-open.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Speakers**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-on.png)

**3:** Click the **Use** switch on the speaker's row.

The switch turns on and the section header counts the speaker as on (**1 of 1 on**). The speaker can now be picked in a channel's **New Channel** and **Edit Channel** windows, if it is online.

Switching **Use** off takes the speaker out of the channel windows and out of speaker groups. A channel that had it keeps it in its settings and plays to it again once it is switched back on.

---

## How to rename a speaker

The name in Sonorium changes; the name in Home Assistant or on the speaker doesn't.

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speakers**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-rename-1.png)

**3:** Click the speaker's name. The name becomes a text box.

![Step 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-rename-2.png)

**4:** Type the new name (up to 100 characters) and press the Enter key.

A message confirms it, for example **Renamed to “Playroom Speaker”**. To keep the old name, press the Esc key instead of Enter. Saving an empty box gives the speaker its original name back, as **Reset name** does.

---

## How to change a speaker's area

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speakers**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-area.png)

**3:** Click the speaker's **Area** box. A list of every area opens, with **No area** at the end.

**4:** Click the area.

A message confirms it (**“Kids Room Speaker” moved to Playroom**), and the speaker moves to that area's section. The area in Home Assistant doesn't change. Picking the area the speaker has in Home Assistant again removes Sonorium's change. To add an area first, see [Floors and areas](#floors-and-areas).

---

## How to set a speaker's offset

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speakers**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-offset.png)

**3:** Click the speaker's **Offset** box.

**4:** Click **−20%**, **−10%**, **0%**, **+10%** or **+20%**.

The offset is added to the channel's volume each time Sonorium sets this speaker's volume. See [Volume offset and channel volume](#volume-offset-and-channel-volume).

---

## How to play a test sound

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speakers**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-test.png)

**3:** Click the speaker's **Test** button.

What happens:

- Sonorium sets the speaker to 20% volume and plays a soft two-note chime, about 3 seconds long. A message says **Playing a test sound on** and the speaker's name.
- About 4 seconds after it starts, the speaker is stopped. A Home Assistant speaker gets its previous volume back.
- The button can't be clicked while the chime plays.
- A speaker that a playing channel uses can't be tested: the message says **This speaker is playing** and the channel's name, with **Stop it first.** Stop the channel, or test another speaker.
- When the speaker doesn't answer, the message is **Couldn't play on this speaker**. See [Speaker troubleshooting](#speaker-troubleshooting).

---

## How to add a speaker by its address

Use this for a speaker the network search doesn't find, for example one on another part of your network. It needs network speakers: on in the Docker version, and switched on under **Settings › Advanced** in the Home Assistant app.

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speakers**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-add-1.png)

**3:** Click **Add speaker** in the top right. The **Add speaker** window opens.

![Steps 4 to 9](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-add-2.png)

**4:** Type the speaker's address in **Address**.

**5:** Click **Type** and pick the kind of speaker, or leave it on **Detect automatically**.

**6:** Click **Area** and pick the area the speaker is in, or leave it on **No area**.

**7:** Type a name in **Name**, or leave it empty to use the name the speaker reports.

**8:** Click **Check connection**.

**9:** Click **Add speaker**.

The window closes, the speaker is listed with the **Manual** badge and **Use** on, and a message says **Added** and its name. If Home Assistant already has a speaker at the same address, the message adds **(same device as a Home Assistant speaker)** and the two are listed as one (see [One speaker found two ways](#one-speaker-found-two-ways)).

### The fields

| Field | What to enter | Default |
|---|---|---|
| **Address** | The speaker's IP address (`192.168.1.50`) or network name (`speaker.local`). Only the address: no `http://`, no `/` and no `:port`. | Empty (required) |
| **Port** | A number from 1 to 65535, only when the speaker uses a port other than the usual one for its type. | **Auto**: Google Cast 8009, Sonos 1400, DLNA 49152 (then 80, 8080, 49153, 49494 and 1400 are tried), AirPlay 7000, LinkPlay 80, HEOS 1255 |
| **Type** | The kind of speaker (below). | **Detect automatically** |
| **Area** | One of your areas, or **No area**. | **No area** |
| **Name** | Up to 100 characters. | The name the speaker reports |

| Type | Use it for |
|---|---|
| **Detect automatically** | Any of the kinds below. Sonorium tries them in this order and takes the first that answers: Sonos, Google Cast, LinkPlay, HEOS, DLNA, AirPlay. |
| **Google Cast** | Chromecast, Google Home and Nest speakers and displays, and other devices with Chromecast built in. |
| **Sonos** | Sonos speakers. |
| **DLNA / UPnP** | Network speakers and receivers that act as a DLNA media renderer. |
| **AirPlay** | AirPlay speakers and receivers. |
| **LinkPlay / Arylic** | Arylic, Up2Stream and other LinkPlay-based speakers. |
| **HEOS (Denon / Marantz)** | Denon and Marantz HEOS speakers and receivers. |

### Check connection

**Check connection** asks the address whether a speaker of the chosen type answers, without adding anything. It takes a few seconds per type: about 5 seconds for one type, and up to about 10 seconds with **Detect automatically**. The result shows under the fields, with a green dot when a speaker answered.

![The result of Check connection](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-add-3.png)

| Result | Meaning |
|---|---|
| A green dot and the speaker's details | Found. An empty **Name** is filled with the speaker's name, and **Detect automatically** changes to the type that answered. |
| **Can't find** … **on the network** | The network name doesn't resolve to an address. Check the spelling, or use the IP address. |
| **Found** … **but no supported speaker answered. Pick the type to try again.** | The address exists, but no type answered. Pick the type in **Type** and check again. |
| **No** *type* **speaker answered at** … | Nothing of the picked type answered at that address and port. Check the type and the port. |

**Add speaker** runs the same check before adding. If nothing answers, the window stays open with the message, and nothing is added.

The keyboard alternative: press the Enter key in **Address** to add the speaker. Click the **×** or **Cancel** to close the window without adding.

### Removing an added speaker

**1:** Click **⋯** on the speaker's row (see [The speaker's ⋯ menu](#the-speakers--menu)).

**2:** Click **Remove…**.

**3:** Click **Remove** to confirm.

---

## Changing a channel's speakers while it plays

Speakers can be added to or taken off a playing channel without stopping it.

![Step 1](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-channel-1.png)

**1:** On the **Channels** page, click the pencil (**Edit**) on the channel's card. The **Edit Channel** window opens.

![Steps 2 and 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-channel-2.png)

**2:** Tick the speaker to add, or untick the speaker to take off. Ticking a floor or an area ticks every speaker in it.

**3:** Click **Save Channel**.

Added speakers are sent the stream and set to the channel's volume; they join the sound where it is. Speakers taken off are stopped. The other speakers keep playing without a break. The list in the window shows only speakers with **Use** on that are online.

---

## Volume offset and channel volume

Two settings in Sonorium decide how loud a speaker plays:

1. **The channel's volume:** the slider on the channel's card (0 to 100%). Sonorium sets every speaker on the channel to it.
2. **The speaker's Offset:** added to the channel's volume for that one speaker, in percentage points.

The result is the channel's volume plus the offset, kept between 0% and 100%. A channel at 45% sets a speaker with **+10%** to 55%, one with **−10%** to 35%, and one with **0%** to 45%.

A volume set in Home Assistant or the speaker's app is replaced each time Sonorium sets the speaker's volume: when the channel starts, when its volume changes, and when the speaker joins.

**Example:** the kitchen speaker is small and the living room speaker is large. On one channel at 50%, the kitchen sounds quiet. Set the kitchen speaker's **Offset** to **+10%**: it now plays at 60% while the living room stays at 50%, and both follow the channel's slider together.

---

## Speaker groups

A speaker group is a saved set of speakers, for example "Downstairs" or "Whole house". In a channel's window you pick the group under **Speakers** instead of ticking each speaker. A group that holds a floor or an area also picks up speakers added to it later.

### The Speaker Groups page

![The Speaker Groups page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-groups-list.png)

- **A: Arrow:** shows or hides the speakers in the group.
- **B: Name:** the name a channel's window lists the group by.
- **C: Includes:** the floors, areas and speakers in the group, as chips. A crossed-out chip is left out of the group. With many chips, a **+** number shows how many more there are.
- **D: Speakers:** how many speakers the group plays on now. Speakers with **Use** off are counted but not played to.
- **E: Edit:** opens the group's window to change its name and what it includes.
- **F: ⋯:** **Delete…** (below).
- **G:** one speaker in the group, with its online dot. The arrow (**A**) shows these rows.
- **H:** where the speaker is and why it is in the group: **via floor**, **via area**, or **added** for a speaker ticked individually. A speaker that is left out shows **Excluded**.
- **I:** the speaker's type.
- **J: Add group:** opens the **Add group** window (see [How to make a speaker group](#how-to-make-a-speaker-group)).

### How to make a speaker group

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-groups-open.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Speaker Groups**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-groups-add.png)

**3:** Click **Add group** in the top right. The **Add group** window opens.

![Steps 4 to 7](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-groups-editor.png)

**4:** Type a name in **Name** (up to 60 characters).

**5:** Tick a floor. Its areas and speakers are ticked with it and can't be unticked.

**6:** Tick an area, or a single speaker, to add it as well.

**7:** Click **Add group**.

The window closes, a message says **Group created**, and the group is listed with its speakers shown. The line at the bottom left of the window counts what you ticked and the speakers it adds up to (**1 floor · 1 area = 3 speakers**).

- Ticking a floor or an area includes every speaker in it, also speakers added there later. Ticking a single speaker includes that speaker only.
- The window lists every speaker, also those with **Use** off and offline ones; the group plays only on speakers with **Use** on.
- Each floor and area has an arrow to fold it away.
- **Add group** asks for a name (**Enter a group name**) and for at least one tick (**Select at least one speaker**).
- Press the Enter key in **Name** to save. Click **Cancel** or the **×** to close without saving.

### Excluding speakers or areas

A group can leave out an area or a speaker that its floor or area would include, for example "Upstairs, but not the bedroom". Exclusions are set through the API (`exclude_areas` and `exclude_speakers` on `/api/groups`, see [API Reference](API-Reference)); the group's window has no control for them. The page shows them as crossed-out chips, the window marks them **Excluded**, and saving the group in the window keeps them.

### How to edit a group

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speaker Groups**.

**3:** Click **Edit** on the group's row. The **Edit group** window opens with the group's ticks.

**4:** Change the name or the ticks.

**5:** Click **Save**.

A message says **Group updated**. Channels that use the group play on the new set of speakers.

### How to delete a group

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Speaker Groups**.

![Steps 3 and 4](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-groups-delete.png)

**3:** Click **⋯** on the group's row.

**4:** Click **Delete…**.

![Step 5](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-groups-delete-2.png)

**5:** Click **Delete** to confirm, or **Cancel** to keep the group.

A message says **Group deleted**. The speakers are not changed.

---

## Floors and areas

Floors and areas say where speakers are, using Home Assistant's terms: a floor (Ground Floor, Upstairs) holds areas (Kitchen, Bedroom), and each speaker sits in one area. Speaker lists across Sonorium are sorted by them, and channels and speaker groups can pick a whole floor or area.

They are on **Settings › Floors & Areas**.

- **Home Assistant app:** the page lists Home Assistant's floors and areas, read-only: **From Home Assistant. Change them there.** Add or change them in Home Assistant (**Settings › Areas, labels & zones**), and Sonorium follows.
- **Docker:** you can add floors and areas. When Home Assistant is linked, its floors and areas are listed too, read-only. A floor or area of yours with the same name as one in Home Assistant becomes one, with both badges.

![Steps 1 and 2](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-spaces-open.png)

**1:** On the **Channels** page, click **Settings** in the menu on the left. The menu opens to show the settings pages.

**2:** Click **Floors & Areas**.

### The Floors & Areas page

![The Floors & Areas page](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-spaces-page.png)

- **A: Floor:** the floor's name. Its areas are listed under it. Areas without a floor are under **No floor**.
- **B: Badge:** where the floor or area comes from: **Sonorium** (made here) or **Home Assistant**. One with both badges exists in both.
- **C: Pencil:** renames a floor you made. A box opens with the name; type the new name and click **OK**.
- **D: Trash:** deletes the floor after you click **OK** in the question **Delete floor** … **? Its areas stay, without a floor.**
- **E: Area name:** type a new name for an area you made; it is saved when you click elsewhere or press the Tab key. Areas from Home Assistant show their name as plain text.
- **F: Badge:** as **B**, for the area.
- **G: Floor:** moves the area to another floor, or to **No floor**.
- **H: Speakers:** how many speakers are in the area (**No speakers**, **1 speaker**, **3 speakers**).
- **I: Trash:** deletes the area after you click **OK** in the question **Delete area** … **? Its speakers move to No area.**
- **J: Add floor:** opens the **Add floor** window (see [How to add a floor](#how-to-add-a-floor)).
- **K: Add area:** opens the **Add area** window (see [How to add an area](#how-to-add-an-area)).

Floors and areas from Home Assistant have no pencil, trash or **Floor** box here.

### How to add an area

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Floors & Areas**.

![Step 3](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-spaces-add-1.png)

**3:** Click **Add area** in the top right. The **Add area** window opens.

![Steps 4 to 6](https://raw.githubusercontent.com/wiki/synssins/sonorium/images/speakers-spaces-add.png)

**4:** Type a name in **Name** (up to 60 characters).

**5:** Click **Floor** and pick the floor, or leave it on **No floor**.

**6:** Click **Add area**.

The area is listed under its floor, with **No speakers**. Move speakers into it with their **Area** box on the Speakers page (see [How to change a speaker's area](#how-to-change-a-speakers-area)). Press the Enter key in **Name** to add the area without clicking; **Cancel** closes the window.

### How to add a floor

**1:** On the **Channels** page, click **Settings** in the menu on the left.

**2:** Click **Floors & Areas**.

**3:** Click **Add floor** in the top right (**J** above). The **Add floor** window opens.

**4:** Type a name in **Name**.

**5:** Click **Add floor**.

The floor is listed with **No areas**. Put areas on it with each area's **Floor** box (**G** above), or pick it when you add an area.

---

## Supported speakers

| | Home Assistant app | Docker |
|---|---|---|
| Home Assistant `media_player` speakers (Google Cast, Sonos, Amazon Echo, Music Assistant players and others) | Yes | Yes, once Home Assistant is linked |
| Google Cast, Sonos, DLNA / UPnP, AirPlay, LinkPlay, HEOS found on the network | With **Network speakers** switched on | Yes |
| Speakers added by address | With **Network speakers** switched on | Yes |

A Home Assistant speaker plays Sonorium if it can play an internet radio stream (MP3 over HTTP). Bluetooth speakers connected straight to a computer are not supported: Sonorium sends sound over the network, and a speaker fetches it from Sonorium's port 8008.

---

## Speaker troubleshooting

### A speaker is missing from the list

- **Home Assistant app:** check that Home Assistant has it: **Developer Tools › States**, filter for `media_player`. Then click **Refresh from HA** on the Speakers page.
- **Docker:** click **Rescan network**. The search only finds speakers on the same network as the computer running Sonorium; the Docker container needs `network_mode: host` (see [Getting Started: Docker](Getting-Started-Docker#running-without-host-networking)). Otherwise add the speaker by its address.
- Check **Hide offline** is off and the source buttons are on **All**. With a search typed, **No speakers match** shows with a **Clear filters** button.

### A speaker isn't offered when I build a channel

The channel windows offer only speakers with **Use** on that are online. Switch **Use** on (see [How to turn a speaker on](#how-to-turn-a-speaker-on)) and check its dot is green.

### A speaker is listed as offline

- Check the speaker is switched on and connected to your network.
- **Home Assistant app:** Home Assistant shows it as `unavailable`; fix it in Home Assistant's integration for that speaker.
- **Docker:** click **Rescan network**. A speaker added by its address is checked on its port; if its address changed, remove it and add it again, or add it by its network name.

### A speaker doesn't play

1. **Test it** with **Test** on its row. If you hear the chime, Sonorium can reach the speaker.
2. **Check the stream address.** The speaker fetches the sound from Sonorium, at an address such as `http://192.168.1.100:8008/stream/channel1`. It must be an address the speaker can reach. In the Docker version, set it on **Settings › Advanced › Stream URL** (see [Stream URL](Advanced-Settings#stream-url)); in the Home Assistant app, with `sonorium__stream_url` on the app's **Configuration** tab. Use an IP address: many speakers can't look up names like `homeassistant.local`.
3. **Check the network.** Speakers on a separate network (a guest Wi-Fi or another VLAN) often can't reach Sonorium's port 8008.
4. **Try Play via:** for a speaker found two ways, switch the route in its **⋯** menu.

### Sound cuts out

- A weak Wi-Fi signal at the speaker, or a busy network. Wired speakers are steadier.
- Too many channels for the computer running Sonorium: check its processor load.

### Speakers on one channel are slightly out of step

A small delay between speakers is normal: each speaker keeps a buffer, and different brands keep different amounts. A large delay usually means a busy network.

### The same sound plays twice on one speaker

The speaker is on two channels, or another app or automation plays to it as well. Check each channel's speakers, and remember that a speaker group or a ticked floor or area includes speakers you didn't tick one by one.

More help: [Troubleshooting](Troubleshooting).
