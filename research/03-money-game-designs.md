# 03. Money game designs

## Question
What do good free and paid children's money games do, and which of those patterns fit this site?

## What we found
- **Free, standards-aligned activities exist.** The U.S. Mint kids site has a free "Counting with Coins" game, plus "Coin Combination Riddles" and a "Money Patterns" activity. (Source: kids.usmint.gov, media download pages)
- **Pre-K to grade 2 curriculum from the FDIC.** Its Money Smart pre-K to 2 parent guide has a lesson on counting coins and links to Practical Money Skills' "Peter Pig's Money Counter", where children identify, count and sort money. (Source: fdic.gov, Money Smart pre-K to 2 parent guide, module 1)
- **Race to a target.** Virginia's grade 2 plan "Race to a Dollar or Two!" focuses on counting, comparing and representing coin values. Education.com's "Dollar Games: Race to $1.00" uses the same target. (Sources: doe.virginia.gov; education.com)
- **Riddles for kindergarten.** Education.com has a "Coin Riddles: What's in Your Wallet?" activity for kindergarten. (Source: education.com)
- **Sort then count.** A kindergarten activity has children cut out coins, sort them, and place them on a picture graph. (Source: education.com)
- **Progression by skill.** SplashLearn groups money games as Identify Coins, Counting Money, and Add and Subtract Money. Its change-finding game is tagged for grades 2 and 3 (CCSS 2.MD.8). (Source: splashlearn.com/math/money-games)

Judgement (not from the sources): the site already matches the "race to a target" idea through its Coin Combinations target (N coins, A cents). The gap is a clear first screen for a child and a simple progression from identifying coins to counting to making change.

## Options for the site

### Option A: Start screen with four large choices
- **What:** Four big buttons on the first screen: "Make an amount" (Coin Combinations), "Surprise me" (a random solvable problem), "Crystal Garden", and "Coin Club". A fifth button is not needed.
- **Why it helps:** A child can see the choices without reading the tabs. It follows the "race to a target" and "identify first" patterns above.
- **How it is tested:** Headless Chromium: each button leads to the right page; the first screen has no more than five buttons; no horizontal scrolling at 390 by 844.
- **Size:** Small. The start page is built into `index.html`, with a few lines in `js/app.js`.

### Option B: Race to one dollar mode
- **What:** A timed-free mode where the child races to $1.00 with a fixed number of coins, using the enabled coin types. No timer. A "coins left" count and a "cents to go" count are shown, as in the status pills already on the page.
- **Why it helps:** It is the Education.com and Virginia structure. It uses the existing target logic. Without a timer it does not punish slow children.
- **How it is tested:** Node tests on the target generator (every target has at least one solution); browser test that the status pills update.
- **Size:** Medium. A new mode, a problem generator, and a result message.

### Option C: Sort and identify quiz (Coin Club extension)
- **What:** Coin Club gets a short "Which coin is this?" card: a picture of one coin and three value choices. Each answer is checked and explained, using the existing True or False card pattern.
- **Why it helps:** It is the "identify" step from the SplashLearn progression, and it uses images and code that already exist.
- **How it is tested:** Node test that each question has exactly one correct value; browser check that the answer reveals the explanation.
- **Size:** Small to medium. New card type in `js/learn.js` and content in the deck.

Sources used: kids.usmint.gov; fdic.gov (Money Smart); doe.virginia.gov; education.com; splashlearn.com. Searches were run 2026-12-21.
