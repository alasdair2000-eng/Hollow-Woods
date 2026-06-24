# Hollow Woods

A series of self-contained educational games for children in UK Key Stage 2 (Years 3–6), built as single HTML files playable on a tablet or laptop with no installation required.

## The world

Susie is a squirrel trying to find her way home through a dark forest. She is guided by Hazel, a wise owl, and pursued by the Hollow — a shadow creature that advances when she makes mistakes. The tone is storybook-spooky rather than frightening, and a catch is never a true loss: it triggers a jump scare, then immediately resets.

Correct answers earn acorns, which accumulate across all games in a shared hoard stored in the browser.

## Games

### English series

| Game | Topic |
|------|-------|
| Hollow Woods | Spelling patterns |
| Susie's Locked Gates | Punctuation |
| Susie's Crooked Signposts | Grammar and word choice |
| Susie's Riddle Traps | Reading comprehension |

### Maths series

| Game | Topic |
|------|-------|
| Susie's Stepping Stones | Multiplication and division |
| Susie's Waymarkers | Number and place value |
| Susie's Hollow Market | Fractions, decimals and money |
| Susie's Fallen Tower | Geometry: shape and space |
| Susie's Reckoning | Measurement: time, units and scale |

## Curriculum

All games are aligned to the England National Curriculum for Key Stage 2 (Years 3–6). Each game has three levels corresponding roughly to Years 3–4, Years 4–5, and Years 5–6, so a child can grow into the same game over time.

## How to play

Open any `.html` file in a browser. No internet connection is required after the file is loaded. No installation, no account, no server. Works on Chrome, Firefox, Safari and Edge.

Designed for touch input on a tablet, but fully usable with a mouse on a laptop.

Progress and acorn totals are stored in the browser's local storage. Clearing browser data will reset progress. Each game uses its own storage key, so games do not interfere with each other.

## Design principles

**Wrong answers drive the mechanic, not a timer.** There is no countdown. The Hollow advances on wrong answers and retreats on correct ones. A child who thinks carefully and gets things right is never penalised for taking time.

**Hazel teaches method, not answers.** Each game includes a three-tier hint system keyed to question type rather than individual questions. Hazel's first hint points to the right approach. Her second gives a concrete analogy. Her third scaffolds the reasoning to one step short of the answer. She never gives the answer directly.

**A catch is a scare, not a failure.** Four wrong answers before completing a level brings the Hollow close enough to catch Susie — producing a deliberate jump scare — then immediately resets. Progress is acknowledged visually on reset so the child can see how far they got.

**Maths content is derivable.** The maths games are designed around the principle that almost everything in the KS2 curriculum can be reasoned from a small number of understood rules, rather than memorised as isolated facts. Knowing how to find a fraction of a quantity transfers to every fraction-of-quantity problem the child will encounter.

## Technical notes

Each game is a single `.html` file with all CSS and JavaScript inline. There are no external dependencies, no build step, and no network requests at runtime. Files can be copied, shared, or hosted anywhere.

Local storage keys used:

| Key | Contents |
|-----|----------|
| `hollowwoods-acorns` | Shared acorn total across all games |
| `hollowwoods-spelling` | Spelling game progress |
| `hollowwoods-punctuation` | Punctuation game progress |
| `hollowwoods-grammar` | Grammar game progress |
| `hollowwoods-comprehension` | Comprehension game progress |
| `hollowwoods-multiplication` | Multiplication game progress |
| `hollowwoods-number` | Number and place value game progress |
| `hollowwoods-fractions` | Fractions game progress |
| `hollowwoods-geometry` | Geometry game progress |
| `hollowwoods-measurement` | Measurement game progress |

## Licence

Made for personal and educational use. Free to use, copy, and share. Not for commercial use.
