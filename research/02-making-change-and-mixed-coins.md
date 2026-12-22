# 02. Making change and mixed coins

## Question
Why is making change hard for young children, and what order of steps do teachers use to build it?

## What we found
- **Making change needs two jobs at once.** Understood.org explains that change-making needs mental addition or subtraction while holding each coin's value in memory. This is why it is harder than counting one kind of coin. (Source: understood.org, "Working with money and coins")
- **Children who lack money experience struggle with equivalent amounts.** NRICH (University of Cambridge), drawing on 1980s research, notes that children with little money experience find equivalent amounts and giving change difficult. It suggests starting with tokens that show value without digits. (Source: nrich.maths.org, article 2586)
- **Start with the biggest coin.** Edutopia describes a first-grade classroom store where children match coin combinations to prices, and advises starting with the highest-value coin when building a target amount. (Source: edutopia.org, money classroom store)
- **Mixed sizes confuse.** The same Edutopia source warns that nickels are bigger than dimes but worth less, so children need to use value, not size. (Source: as above)
- **Kindergarten to grade 2 progression.** The U.S. Mint kids site groups money work from kindergarten to first grade, and grade 2 covers counting coins and combinations (CCSS 2.MD.C.8). (Source: kids.usmint.gov, "kindergarten to first grade")

Judgement: the site already has a Trade panel (exchange game) and a Two-step panel. A child who is stuck should get a hint only when they ask, and the hint should be the "biggest coin first" idea.

## Options for the site

### Option A: "Pay exactly" stage before change
- **What:** A short mode where the child builds an exact amount from a single target (for example 35 cents) using at most N coins, with no change given. It reuses the existing Coins and Value check. Change-making (swap one coin for smaller ones) stays in the Trade panel.
- **Why it helps:** It separates the two jobs. The child first builds an amount, then learns to trade.
- **How it is tested:** Logic tests in Node (the `ways` and `solved` functions already exist in `js/core.js`). Check that every generated target has at least one solution.
- **Size:** Medium. A new mode flag and a filtered problem picker.

### Option B: Greedy hint on request
- **What:** A "Show me a clue" button in the Trade panel that says "Start with the biggest coin that fits" and highlights it, only when the child asks. The existing `minMax` function already gives the fewest-coin answer, so the hint can use it.
- **Why it helps:** It matches the Edutopia advice and keeps the child in control. It does not give the answer.
- **How it is tested:** Node test that the hinted coin is always the largest coin that does not exceed the remaining amount.
- **Size:** Small.

### Option C: Mixed-size warning
- **What:** When the child has a nickel and a dime on the table, a one-line note in the Table panel: "The nickel is bigger, but the dime is worth more." Shown once per session.
- **Why it helps:** It addresses the size-versus-value confusion in the Edutopia source.
- **How it is tested:** Check in the browser that the note appears once and is dismissible.
- **Size:** Small. Judgement on wording; the note must be checked by the owner.
