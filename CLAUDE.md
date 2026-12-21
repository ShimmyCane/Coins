# Coins — Claude Code pointer

Purpose: a small, kid-friendly web tool about US coins: values, counting, and making an amount with a set number of coins. Built for the author to learn with his children, and for a child (about 5 to 9) with an adult helper.

Track: Visualize Maths, the Coins topic (shared house style, version 2.0.0).

- Design: `schematic.md` (the plan and status log)
- Open work: `TODO.md` (each open idea links to its file in `research/`)
- Questions and answers: `convo/` (current: `convo v0.1.md`). Never compact an old convo; start a new version.
- Research: `research/README.md` (index of questions and options)
- Lessons: `lessons.md`
- Old sites: `Archive/V1` to `Archive/V6` (copies only; do not edit them)

How to run: open `index.html` in a browser (tablet or phone width). No build step, no server. Shared settings drawer: `js/kit.js` and `css/kit.css` (same file in every ShimmyCane repo; edit with care).

Rules:
- No student or child data is stored or uploaded. The notes drawer saves to the device only (localStorage) and sends nothing anywhere.
- Label anything that is a teaching model rather than a fact (for example the Coin Walk guides and the "two-step" method). Do not present a teaching device as a standard or documented method.
- Coin values and sizes are US Mint facts (penny 1¢, nickel 5¢, dime 10¢, quarter 25¢, half dollar 50¢, dollar 100¢). Keep the maths correct; check any new fact against a named source.
- Child-facing text: short sentences, plain words.
- Do not put a real child's name, school or photo in the repo.
- Keep the settings drawer (`Kit.init`) as the only settings button. Version log and notes stay in it.
