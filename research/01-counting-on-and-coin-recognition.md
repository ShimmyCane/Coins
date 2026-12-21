# 01. Counting on and coin recognition

## Question
How do young children (about 5 to 7) learn to recognise coins by value, and how do they move from counting every coin to counting on from a known value?

## What we found
- **Introduce one coin at a time.** A Starfall research summary for kindergarten says coins are introduced one at a time through activities, and a new coin comes only after the first is understood. Kindergartners learn coin values through play such as pretend purchases, and are not expected to count change correctly at that stage. (Source: Starfall, "K Math Unit 4 research", teach.starfall.com)
- **Count on from the known coin.** The same summary describes a child who sees a nickel and two pennies, recognises the nickel as five, and counts on two more, instead of counting from one. (Source: Starfall, as above)
- **Counting on is a general early-number skill.** The North Carolina Early Learning and Development Progressions (birth to five) describe counting on as continuing from the last number without starting again. They suggest pretend store play where a child pays the last few cents. (Source: earlylearningprogressions.fpg.unc.edu, age 16 pages)
- **Coins are hard to count for some children.** Understood.org explains that counting money asks a child to hold each coin's value in memory while adding, which is why some children struggle. (Source: understood.org, "Working with money and coins: why some kids struggle with it")
- **Size and value differ.** Edutopia warns that young students can be confused because a nickel is larger than a dime but worth less. (Source: edutopia.org, money classroom store)
- **Research base is thin.** The search found mostly practitioner guides. One 2019 study (Johnson et al., preschool counting) argues that standard tests may under-state what young children know about counting, so play-based coin tasks may show more than a quiz does. (Source: sci.sdsu.edu, johnson_et_al_2019_mtl.pdf)

Judgement: the site should not assume a child knows coin names before the first screen. Every coin needs a visible picture and its value in cents.

## Options for the site

### Option A: "Meet the coin" first (one coin at a time)
- **What:** Coin Club already has picture cards. Add a short path that opens one coin at a time (penny, then nickel, then dime, then quarter). Each step shows the coin, its value, and a single question ("How many pennies is this?"). The half dollar and dollar come last and stay off by default.
- **Why it helps:** It follows the one-coin-at-a-time approach in the Starfall summary and keeps the screen simple.
- **How it is tested:** Look-and-tap check in headless Chromium (each step reachable, answer shown). A short check with an adult and child, if possible.
- **Size:** Small to medium. About one new page section and a short list of steps. Reuses the Coin Club images.

### Option B: "Count on" game from a known coin
- **What:** Show a known coin (for example a nickel) and some pennies. The child taps the nickel and then taps each penny, saying the running total ("5, 6, 7"). The site shows the running total after each tap.
- **Why it helps:** It practises counting on from a known value, which the Starfall and NC sources both describe as the step after recognition.
- **How it is tested:** Automated check that the running total is correct for every tap. Watch whether a child says the numbers aloud.
- **Size:** Medium. A new small view with its own tests (pure logic can be tested in Node).

### Option C: Always-visible value key
- **What:** A thin strip of the enabled coins with their values, shown on the coin pages, so the child can check a value without leaving the screen.
- **Why it helps:** A US Mint lesson plan advises displaying coin values where students can see them during play. (Source: kids.usmint.gov, "Making Cents" lesson plan PDF)
- **How it is tested:** Screenshot check at 1024 by 768 and at 390 by 844 that the strip does not push the table off screen.
- **Size:** Small. The coin chips in the settings drawer could move into this strip.
