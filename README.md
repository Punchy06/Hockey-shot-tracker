# 🏒 Shot Tracker

*Document designation: Customer-Facing (public)*

A simple app for tracking hockey shots during a game, from the stands or the bench. Tap where a shot came from on a rink diagram, mark it as a shot, an attempt or a goal, and the app does the math: shots on net, shooting %, save %, faceoff %, period-by-period totals, and season stats.

It runs on Android phones and tablets (and in any modern browser), works **without a signal** once installed, and keeps all of your data **on your own device**.

---

## Contents

- [Install it](#install-it)
- [First-time setup](#first-time-setup)
- [Track a game](#track-a-game)
- [Game report](#game-report)
- [Season stats](#season-stats)
- [Seasons and teams](#seasons-and-teams)
- [Goalies](#goalies)
- [Move data between devices](#move-data-between-devices)
- [Backups and exports](#backups-and-exports)
- [Your data and privacy](#your-data-and-privacy)
- [Updating the app](#updating-the-app)
- [Troubleshooting](#troubleshooting)
- [For maintainers: publishing changes](#for-maintainers-publishing-changes)

---

## Install it

You need an internet connection the first time only.

### Android phone or tablet (recommended)

1. Open **Chrome** and go to the app's address: `https://punchy06.github.io/shot-tracker/`
2. Tap the **⋮** menu (top right).
3. Tap **Install app** (on some phones it says **Add to Home screen**).
4. Open **Shot Tracker** from your home screen. It now works offline, like any other app.

### iPhone or iPad

1. Open the address in **Safari**.
2. Tap the **Share** button, then **Add to Home Screen**.

> The app was built and tested for Android. It should work on iPhone and iPad, but sharing files and keeping the screen awake may behave differently.

### Computer

Open the address in Chrome or Edge. You can use it in the browser, or install it from the install icon in the address bar.

---

## First-time setup

1. Tap the **season / team bar** at the top of the **Games** tab. It opens **Seasons & teams**.
2. Tap **Rename** next to the team and enter your team's name (for example, `U13 Yellow`). This name appears on game reports.
3. Optional: go to **Data → Goalies → + Add goalie** and add your goalies. A jersey number like `#30` is enough.

---

## Track a game

1. On the **Games** tab, tap **+ New game**.
2. Enter the **opponent**, **date**, **game type** (League, Tournament, Exhibition or Playoff) and **starting goalie**, then tap **Start tracking**.

### The game screen

| Part of the screen | What it does |
|---|---|
| **P1 · P2 · P3 · OT** | The current period. Every tap is saved with the period that's selected. |
| **Scoreboard** | Goals and shots on net for both teams, plus faceoffs. |
| **Our goalie in net** | Who is in goal. Change it mid-game and later shots against go to the new goalie. |
| **Our shots / Their shots** | Which team you're recording for. |
| **Rink** | Five zones. Each zone shows **shots · attempts · goals**. |
| **Shot / Attempt / Goal** | Records the result in the zone you tapped. |
| **Faceoff won / Faceoff lost** | Faceoffs from your team's point of view. |
| **↶ Undo** | Removes the last thing you recorded. |

### Recording a shot

1. Pick **Our shots** or **Their shots**.
2. **Tap the zone** the shot came from. It gets highlighted.
3. Tap **Shot**, **Attempt** or **Goal**.

The phone vibrates briefly to confirm the tap, and a short message shows what was saved. Tapped the wrong thing? Hit **Undo**.

**What the words mean**

- **Shot**: a shot on net that was saved.
- **Attempt**: a shot that missed the net or was blocked.
- **Goal**: a goal.
- **Shots on net** = shots + goals.
- **Shots taken** = shots + attempts + goals.
- **Slot shots** = shots + goals from zone 5.

### The zones

| Zone | Area |
|---|---|
| 1 | Left faceoff circle |
| 2 | Left point |
| 3 | Right point |
| 4 | Right faceoff circle |
| 5 | The slot, in front of the net |

### Tips for game day

- **On a tablet, turn it sideways.** The rink fills the left side and the buttons sit on the right, so nothing needs scrolling.
- The screen stays on while a game is open.
- Remember to switch the period at the start of each period.
- You can close the app at any time. Everything is saved after every tap.

---

## Game report

Open a game and tap **📄** (top right), or **📄 Game report** at the bottom of the game screen. The report shows:

- the final score and result,
- **both rinks**: your shots and the opponent's shots, by zone,
- a stats table for both teams (shots, attempts, goals, shots on net, shots taken, slot shots, shooting %),
- **By period**: goals and shots on net for each team in each period, with a Final column,
- **faceoff %**, with a won/lost bar,
- each of your goalies' shots against, goals against and save %.

Buttons at the bottom:

- **Share image**: makes a picture of the report and opens your share menu, so you can text or email it to coaches and parents.
- **Print / PDF**: print the report or save it as a PDF.

---

## Season stats

The **Season** tab shows the active team's season:

- record (W-L-T), goals for and against, shots on net per game, save % and goals-against average, faceoff %,
- a **game-by-game** table,
- a **Goalies** table: games played, shots against, slot shots against, goals against, save % and GAA for each goalie,
- a rink showing **where your shots come from**, with shooting % for each zone.

Use the chips at the top (All, League, Tournament…) to filter by game type.

> **GAA note:** a goalie who played part of a game still counts as one game played, so GAA is per game, not per 60 minutes.

---

## Seasons and teams

The app is organized as **season → teams → games**. Each team keeps its own games, goalies and stats.

Tap the **season / team bar** at the top of the Games, Season or Data tab to open **Seasons & teams**. From there:

- **Tap a team** to switch to it.
- **+ Add team to …** tracks another team in the same season.
- **+ New season** creates the next season. You can **Copy teams**, which brings over team names and goalies but no games, or **Start empty**.
- **Rename** or **Delete** seasons and teams. Deleting asks you to confirm and tells you how many games will be removed.

---

## Goalies

- Add, rename or remove goalies on **Data → Goalies**. You can also add one from the goalie picker on the game screen.
- Each shot or goal against is credited to whoever is selected in **Our goalie in net** at that moment.
- Goalie lists are per team.

---

## Move data between devices

Use this to keep a phone and a tablet in step, or to pass games to another scorekeeper.

**On the device that has the games:**

1. Go to **Data → Share between devices**.
2. Tap **Send this team**, or **Send everything** for all seasons and teams.
3. Pick **Quick Share**, Google Drive, email or a messaging app from the share menu.

**On the device receiving them:**

1. Save the file you received (it usually lands in **Downloads**).
2. Open the app and go to **Data → Import & merge…**, then choose the file.
3. Check the summary (for example, "1 new team · 3 new games · 1 game updated to a newer copy") and tap **Merge**.

**How merging works**

- New games are added.
- If a game is on both devices, the most recently changed copy is kept.
- A game deleted on one device is removed on the other too.
- Goalies with the same name or number are matched up.
- New teams and seasons are added. Nothing else is replaced.
- Merging the same file twice is harmless.

> **Use the same season and team names on both devices** so they line up. If each device has just one team in a season and one is still unnamed, they're matched automatically.

Merging is done by hand. The devices do not sync automatically.

---

## Backups and exports

Everything is on **Data**:

| Button | What you get |
|---|---|
| **Season summary (CSV)** | One row per game for the active team. Opens in Excel or Google Sheets. |
| **Shot-by-shot log (CSV)** | Every tap with its time, period, team, zone and goalie. |
| **Full backup (.json)** | Every season, team, goalie and game. |
| **Restore from backup (replaces everything)** | Replaces **all** data on this device with a backup file. To combine data instead, use **Import & merge**. |
| **Delete all games for …** | Deletes the active team's games only. |

**Make a Full backup regularly**, especially before updating the app, clearing Chrome's data, or getting a new device.

---

## Your data and privacy

- All games, teams and goalie names are stored **only on the device** where you entered them, inside the app's browser storage.
- **Nothing is sent to a server.** The website only delivers the app itself.
- Data leaves your device only when **you** share a report, an export or a backup file.
- Backup files, exports and shared reports include goalie names. For youth teams, consider using **jersey numbers instead of names**, and share files only with team staff.
- **Removing the app or clearing Chrome's site data deletes your games.** Back up first.

---

## Updating the app

When a new version is published, open the app **with an internet connection**. It picks up the new version automatically. If it still looks the same, close it fully and open it again. It can take up to about 10 minutes after publishing for the new version to reach everyone.

Your games are not affected by updates.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| No **Install app** option | Make sure you're in Chrome (not an in-app browser), then reload the page. |
| The app won't turn sideways | Remove the app from the home screen and install it again from Chrome. **Back up first:** removing the app also deletes its data. Then restore the backup. |
| Shot / Attempt / Goal buttons are greyed out | Tap a zone on the rink first. |
| Shots against show "Not assigned" | No goalie was selected when they were recorded. Pick one in **Our goalie in net** before the next shot. |
| **Send** saves a file instead of opening the share menu | Some devices don't offer file sharing. Send the file from your **Downloads** folder instead. |
| After merging, a team appears twice | The team had different names on the two devices. Delete the duplicate, rename the team to match on both devices, and merge again. |
| The new version isn't showing | Open the app with a signal, close it fully, and open it again. |

---

## For maintainers: publishing changes

The app is a plain web app (a Progressive Web App) hosted free on **GitHub Pages**. There is no build step.

| File | Purpose |
|---|---|
| `index.html` | The whole app: layout, styles and code. |
| `sw.js` | Offline support (service worker). |
| `manifest.webmanifest` | App name, icon and install settings. |
| `manifest-test.webmanifest` | The same, for the TEST version. |
| `icons/` | App icons: `icon-*` for the real app and orange `test-*` for the TEST version. |
| `README.md` | This guide. |

### First-time hosting setup

1. Create a **public** repository (for example, `shot-tracker`).
2. Upload the files above, keeping the `icons` folder.
3. Go to **Settings → Pages**, set **Source** to **Deploy from a branch**, **Branch** to **main** and the folder to **/ (root)**, then click **Save**.
4. After a minute or two the site is live at `https://<your-username>.github.io/shot-tracker/`.

### The TEST version

Changes are tried in a separate **TEST version** first, so the app used at games is never affected by unfinished work.

- The TEST version is a second repository named **`shot-tracker-test`**, with its own site at `https://<your-username>.github.io/shot-tracker-test/`.
- It uses **exactly the same files**. The app sees `test` in its address and switches itself to TEST mode:
  - an orange **TEST VERSION** banner and an orange icon named **Shots TEST**,
  - **its own games, teams and goalies**, completely separate from the real app on the same phone,
  - its own offline files, so it never interferes with the real app working without a signal,
  - "TEST VERSION" on game reports and `TEST-` at the start of exported file names,
  - a warning before importing a file from the other version.
- Both versions can be installed on the same phone side by side.

**One-time setup:** create a public repository named `shot-tracker-test`, upload the same files, and turn on GitHub Pages as in [First-time hosting setup](#first-time-hosting-setup). Open its address in Chrome and **Install app**.

### Publishing an update

1. In `sw.js`, raise the version number in `const VERSION = 'vN';`. This tells installed apps to fetch the new files.
2. **Test first:** upload the changed files to **`shot-tracker-test`** (**Add file → Upload files**, then **Commit changes**). Wait for the green ✓ on the **Actions** tab, open **Shots TEST**, and try the change out.
3. **Release:** when you're happy with it, upload **the same files** to **`shot-tracker`**. Real users get the update the next time they open the app with a signal.

> If a test goes wrong, the real app is untouched: fix the files and upload them to `shot-tracker-test` again.
