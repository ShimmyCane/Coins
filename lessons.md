# Coins — lessons

## 2026-12-21: house-style restructure

- The site's maths and its Coin Club content are both in plain browser scripts with no build step, so the logic cannot be loaded in Node without a stub `document`. Keep logic in `js/core.js` free of DOM calls where possible, so a Node test can load it later.
- The old settings button and the settings bar were two separate controls. Moving the bar into the shared drawer (`Kit.addSection`) removes the second button without losing any control.
- The shared drawer adds a fixed ⚙️ button bottom right. On a phone it can sit over the bottom of the page; check the screenshots at 390 by 844 for overlap.
- The archive folder names (V1 to V5, "V3 - love this") have no dates, so the older version log entries carry no dates.
- The Coin Club greeting used a child's first name. It was removed from the live site. Older archive copies still hold it and were left unedited.
- `css/kit.css` sets its drawer variables on `:root`, which loads after the page CSS and so overrides any `:root` values the page sets. Set `--kit-bg`, `--kit-ink` and `--kit-accent` on `body` instead, so they win.
- The Coin Walk, Rose and Map views are hidden until a prediction is made (predict-first mode). The start screen does not change this.
