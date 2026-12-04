<div align="center">
<h1>Slay the Spire 2 Run Tracker</h1>
<p><strong>Desktop app around slay the spire 2 run tracker</strong></p>
<p>Run history, card and relic stats, and win rates that show where the climb breaks.</p>

<a href="https://gryphondeputy.github.io/spire-2-run-ledger/#download"><img src="https://img.shields.io/badge/get-the%20build-b3543a?style=flat-square" alt="Get the build"></a>
<a href="https://gryphondeputy.github.io/spire-2-run-ledger/"><img src="https://img.shields.io/badge/landing-page-b3543a?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-b3543a?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-b3543a?style=flat-square" alt="MIT license">
</div>

## The short version

For **slay the spire 2 run tracker**, Slay the Spire 2 Run Tracker keeps everything in one panel on Windows. Nothing runs behind the game, and there is no cloud profile to sync. You set what you want, it writes a plain local file and stays out of the session.

## Scope decisions

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Readable state.** Every toggle shows its current value without a second window.
- **Focused scope.** Six features, one purpose, no filler tabs.
- **Quiet by default.** No notifications, no autostart clutter.

## Included, section by section

| Feature | What it does |
|---|---|
| **Run history** | Every climb is stored as a row: character, ascension level, act reached, boss faced, outcome and the date you played it. |
| **Win-rate statistics** | Win rates split by character, ascension level and act, so you can see whether the Silent runs fail early or the Necrobinder. |
| **Deck breakdown** | The deck you finished with, grouped by card type and energy cost, with cards added in each act marked apart from starter. |
| **Card and relic stats** | Pick any card or relic to see how many runs you took it in, how often those runs were won, and which. |
| **Defeat analysis** | Tag each loss with what actually ended the run — an act two elite, a boss you had not seen, a deck. |
| **CSV export** | Export the history as a table with one row per run and columns for character, ascension, deck size, relics and outcome, ready. |

## Using it

1. **Log the climb.** After a run ends, enter the character, ascension level, act reached and outcome, then pick the cards and.
2. **Tag the defeat.** Mark what ended the run — a specific elite, a boss, or a deck too slow to block.
3. **Compare and export.** Open the statistics view to compare win rates by character and ascension, then export the filtered history to.

Start the app, adjust what you need, then launch normally. Close the panel whenever you like; the profile is already saved.

## Fair use

- Enter runs by hand after the summary screen; the tracker reads no game memory and writes.
- Win rates reflect only logged runs; skip a climb and the percentages will not match your.
- Keep separate profiles if several people share the PC, so one player's win rate never mixes.
- Card and relic stats describe your own logged picks and should not be read as a.
- Use the history for your own review; sharing a full run log with others is your.

This build is for offline sessions and single-player modes. It does not interact with other players, modify game servers or bypass ownership checks. Read the notes on the landing page before your first launch.

## What you need

| Item | Detail |
|---|---|
| System | Windows 10 or Windows 11, 64-bit |
| Disk | A few hundred megabytes for the build and saved entries |
| Extras | Nothing to install alongside it |
| Windows 10 or 11, 64-bit |
| Slay the Spire 2 installed on the same. |
| Runs entered from the post-run summary after each. |
| A second screen is handy for the statistics. |

## Where to get it

Everything ships from one address: [https://gryphondeputy.github.io/spire-2-run-ledger/](https://gryphondeputy.github.io/spire-2-run-ledger/). No mirror list, no installer wizard - the button there is the release for 1.0.0.

Give it admin rights the first time if the chosen folder is protected, then run it normally.

## Before you ask

<details>
<summary>Does the tracker read Slay the Spire 2 automatically?</summary>

No. You enter each run from the post-run summary: character, ascension, act reached, cards and relics.
</details>
<details>
<summary>Can I track runs across different characters?</summary>

Yes. Every run is tagged with its character, so win rates, deck breakdowns and card stats can be filtered to the Ironclad, the Silent, the Necrobinder.
</details>
<details>
<summary>How does defeat analysis decide what killed the run?</summary>

It does not guess. You tag the fight or the problem after each loss, and the view groups those tags so repeated causes — one elite.
</details>
<details>
<summary>What goes into the CSV export?</summary>

One row per run, with columns for character, ascension level, act reached, outcome, deck size, relics taken and your defeat tag.
</details>
<details>
<summary>Does it help with ascension climbing?</summary>

Ascension level is recorded on every run, so you can compare win rates at ascension 5 against ascension 12 and see where the extra difficulty starts.
</details>
<details>
<summary>Is the win rate based on all attempts?</summary>

Only on runs you have logged. Abandoned climbs can be marked as such and kept out of the percentage, while still appearing in the history list.
</details>

## Queries

slay the spire 2 run tracker, spire 2 run history, slay the spire 2 win rate tracker, slay the spire 2 deck breakdown, slay the spire 2 relic stats, slay the spire 2 defeat analysis, sts2 run log csv, slay-the-spire-2, run-tracker, run-history, win-rate, deck-breakdown, card-stats, relic-stats, defeat-analysis, csv-export, roguelike-deckbuilder

## Not affiliated

An independent build, maintained outside of any publisher. Product names are used to describe compatibility and are the property of their owners. Backup before edits, offline modes only.

<sub>1.0.0 · 2026 · MIT</sub>
