# Coins — schematic

Status: draft v2.0.0 (2026-12-21). Restructured to the house style. Awaiting the owner's review of the questions in `convo/convo v0.1.md`.

## 1. Purpose and audience

- **Purpose:** help a child see how coins make an amount. Values, counting, and "make this amount with exactly N coins" puzzles, shown in several ways (a table top, a table, equations, a walk, a rose, a map).
- **Child:** about 5 to 9. Can read short sentences with help. Knows some coin names, may not know all values.
- **Adult helper:** a parent or teacher who sits beside the child, sets the first problem, and uses the settings drawer for notes and the version log.
- **Not a test.** No score is shown as a grade. Wins are shown as a tick and a short word.

## 2. How the site is visited

### 2a. Visit flow

```
arrive (index.html)
  │
  ▼
first screen: "Start here"  ── 4 big choices
  │
  ├── Make an amount ─────► Coin Combinations (coin table, views, strategies)
  ├── Surprise me ────────► Coin Combinations with a random solvable problem
  ├── Crystal Garden ─────► crystals made from the solutions
  └── Coin Club ──────────► coin pictures and short facts / true-or-false
  │
  ▼
main paths (top tabs always visible: Start | Coin Combinations | Crystal Garden | Coin Club)
  │
  ▼
return: reload brings the child back to "Start here" (no hidden state needed)
```

### 2b. Moving between topics

```
any page ── tap a top tab ──► that page (its last state is kept while the page is open)
any page ── tap ⚙️ ──────────► settings drawer (page settings, notes, version log)
                                   │
                                   └── Kit.setContext(topic) so a note says where the child was
```

A child moves between topics with the top tabs. Each page keeps its own state while the tab is open. Reloading the page returns to Start.

## 3. Strategy for helping the child explore

A ladder the child can climb at their own pace. Each rung works on its own.

1. **Look.** The first thing a child sees is a picture: coins on a table, or a coin in Coin Club. No reading is needed to start.
2. **Try.** The child drags a coin onto the table, or taps a coin in the tray. Every try changes the status pills at once.
3. **Check.** The status pills say "Coins 3 / 5 · 2 more" and "Value 35¢ / 50¢ · 15¢ to go". Feedback is shown, never a buzzer.
4. **Explore.** The child opens a second view (for example Equations or the Walk) for the same problem. Views always agree.
5. **Remember.** Found combinations are kept in Solutions, and history can be undone.

**Gentle hints only on request.** Hints are behind a "Show me one" or "Show a hint" button. The site never gives an answer by itself. Predict-first is optional and off by default.

**What a child sees first.** The Start screen with four large buttons. No tables, no equations, no settings button in the way (the ⚙️ is small and bottom right).

**Progress without pressure.** Found combinations show as a count ("Found 3 of 12") and a tick. No streak is shown in the first screen. No timers. No loss state. A "Too many coins" or "Too much money" message is information, not a fail.

**Options from research** are in `research/`. Each one is a judgement until tested with a child.

## 4. Pages and what each does

| Page | Who it is for | What it does |
|---|---|---|
| Start here | first visit, any time | four big buttons: Make an amount, Surprise me, Crystal Garden, Coin Club |
| Coin Combinations | main activity | the problem bar (amount, number of coins, coin types), status pills, then views and strategies in tabs |
| Views (inside Coin Combinations) | seeing the problem | Coin Walk, Table, Equations, Rose, Map |
| Strategies | trying a method | Trade, Two-step, Peel-off, Bounds, Two types, Balance, Families |
| Progress | keeping track | Solutions (all combinations found), History (undo, click to restore) |
| Crystal Garden | a visual reward and a second look | one crystal per solution, three styles, three palettes, paged |
| Coin Club | learning about coins | picture cards of coins, facts, true-or-false and a wonder card |

Top tabs: Start | Coin Combinations | Crystal Garden | Coin Club. The settings button (⚙️) opens the drawer on every page.

## 5. Settings (the ⚙️ drawer)

The drawer is built by `js/kit.js` and styled by `css/kit.css`. It has four parts, in this order:

1. **About this version:** site name, version 2.0.0, date.
2. **Page settings:** the coin type chips (Penny to Dollar), Fewer and More types, and "Predict first". These were the old settings bar and are moved, not removed.
3. **Notes for improvement:** write a note, see open or all notes, mark done, delete, copy all. Notes stay in this browser.
4. **Version log:** the version history, from version 2.0.0 back through the archive entries.

There is one settings button only. The old "⚙ Settings" button in the top bar was removed.

## 6. Files

| Path | What |
|---|---|
| `index.html` | the page: start screen, top tabs, Coin Combinations, Crystal Garden, Coin Club |
| `css/style.css` | page styles; `:root` sets the drawer colours (`--kit-bg`, `--kit-ink`, `--kit-accent`) |
| `css/kit.css` | settings drawer styles (shared) |
| `js/core.js` | coin values, state `S`, maths (ways, solutions, minMax), setCombo |
| `js/table.js` | the table top (drag coins, sort into piles) |
| `js/views.js` | header and status, Table, Equations, Coin Walk, Rose, Map |
| `js/strategies.js` | Trade, Two-step, Peel-off, Bounds, Two types, Balance, Families, Solutions, History |
| `js/crystals.js` | Crystal Garden |
| `js/learn.js` | Coin Club deck and gallery |
| `js/app.js` | tabs, click handling, page switching, Kit setup |
| `js/kit.js`, `css/kit.css` | shared settings drawer (copied from the shared kit; do not edit per site) |
| `assets/` | coin photographs used by Coin Club (`images/` cropped, `raw/` originals) |
| `research/` | research notes and options |
| `convo/` | Q&A record |
| `Archive/V1` to `Archive/V6` | older sites; V6 is the site before this restructure |

## 7. Status log (newest first)

- **2026-12-21:** Restructured to the house style. Previous site archived as `Archive/V6` (copy, verified by diff). Added the shared settings drawer (`js/kit.js`, `css/kit.css`) with notes and version log. Added the Start screen. Moved the old settings bar into the drawer. Wrote research notes (3 questions) and TODO. Version 2.0.0.
