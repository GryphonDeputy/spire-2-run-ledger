<div align="center">
<h1>Spire 2 Run Ledger</h1>
<p><strong>Offline toolkit - slay the spire 2 run tracker</strong></p>
<p>Run history, card and relic stats, and win rates that show where the climb breaks.</p>

<a href="https://gryphondeputy.github.io/spire-2-run-ledger/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://gryphondeputy.github.io/spire-2-run-ledger/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://gryphondeputy.github.io/spire-2-run-ledger/"><img src="assets/hero.svg" alt="Spire 2 Run Ledger preview banner" width="920"></a>
</div>

## Overview

Spire 2 Run Ledger covers **slay the spire 2 run tracker** as a local desktop tool. Six jobs, one window, nothing that phones home. Profiles live next to the app, updates replace one archive, and the whole thing assumes an offline, single-player session.

## Why it stays small

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Local profiles.** Nothing to register, verify or pay for.
- **Reversible.** Any change can be undone before the next launch.
- **Small surface.** One window, one build, no bundled extras.

## The toolbox

| Feature | What it does |
|---|---|
| **Run history** | Every climb is stored as a row: character, ascension level, act reached, boss faced, outcome and the date you played it. Scroll back through a whole season of attempts. |
| **Win-rate statistics** | Win rates split by character, ascension level and act, so you can see whether the Silent runs fail early or the Necrobinder runs stall at the act two boss. |
| **Deck breakdown** | The deck you finished with, grouped by card type and energy cost, with cards added in each act marked apart from starter cards you never removed. |
| **Card and relic stats** | Pick any card or relic to see how many runs you took it in, how often those runs were won, and which act you usually picked it up in. |
| **Defeat analysis** | Tag each loss with what actually ended the run — an act two elite, a boss you had not seen, a deck that ran out of block — then filter the history by tag. |
| **CSV export** | Export the history as a table with one row per run and columns for character, ascension, deck size, relics and outcome, ready for a spreadsheet. |

## Where to get it

The current build is distributed from the project landing page:

**[https://gryphondeputy.github.io/spire-2-run-ledger/](https://gryphondeputy.github.io/spire-2-run-ledger/)**

Open the page, select **Download** and follow the on-screen note. The page always points at version 1.0.0, so there is no second copy to hunt for. Keep it bookmarked for updates.

Run as administrator on the first start only when the app cannot create its folder. Ordinary launches are fine afterwards.

## Boundaries

- Enter runs by hand after the summary screen; the tracker reads no game memory and writes nothing into the game.
- Win rates reflect only logged runs; skip a climb and the percentages will not match your in-game totals.
- Keep separate profiles if several people share the PC, so one player's win rate never mixes with another's.
- Card and relic stats describe your own logged picks and should not be read as a tier list for other players.
- Use the history for your own review; sharing a full run log with others is your choice and your responsibility.

Play it offline and in single-player. There is no code path that reaches other players or game servers.

## Quick start

1. **Log the climb.** After a run ends, enter the character, ascension level, act reached and outcome, then pick the cards and relics you finished the deck with.
2. **Tag the defeat.** Mark what ended the run — a specific elite, a boss, or a deck too slow to block — and note the card you regret taking. Tags feed the defeat analysis.
3. **Compare and export.** Open the statistics view to compare win rates by character and ascension, then export the filtered history to CSV when you want to dig deeper.

That is the full loop. Preferences persist between sessions and nothing has to stay open while you play.

## System needs

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Storage | A few hundred megabytes for the build and saved entries |
| Extras | Nothing to install alongside it |

## FAQ

<details>
<summary>Which Spire 2 Run version does this work with?</summary>

The panel is not wired into the Spire 2 Run binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Spire 2 Run online protection notice Spire 2 Run Ledger?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Spire 2 Run files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Spire 2 Run Ledger itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Disclaimer

Spire 2 Run Ledger is maintained separately from any studio. Trademarks referenced belong to their owners. Stick to supported offline modes and save a backup first.

<sub>Released under MIT · Spire 2 Run Ledger 1.0.0 · 2026</sub>
