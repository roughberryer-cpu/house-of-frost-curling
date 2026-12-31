# House of Frost — build transcripts (clean session record)

Nature of this file: a compiled record of the clean, purpose-built session
that created this game for the make.fun "Make the best curling game"
competition. It contains only the competition requirements, design
decisions and test results from that build. It contains no private
conversation, no account details, and no credentials. Dialogue is not
reconstructed; entries are factual summaries of what was asked and done.

## Competition requirements used

- $100 prize pool, 50 paid places; deadline 2027-01-05 05:25 (Asia/Shanghai).
- A complete curling game as static offline files for a desktop browser,
  keyboard and mouse, with a top-down sheet, the house, both teams'
  stones, a sweeping trail, and ends / hammer / score on screen.
- Repository must contain `game/index.html`, root `main.ts` (Node 22),
  `vendor/makefun-game.ts` unchanged from the official kit,
  `screenshots/` with 3–4 real screenshots, and an OSI-approved license.
- AI judges compare entries pairwise from screenshots and source outline.

## Build decisions

- Original theme "House of Frost": AURORA (cyan, the player) vs EMBER
  (orange, AI), or two players on one keyboard. 4 ends, 6 stones a side,
  so a single player can finish a full match.
- One static file (`game/index.html`, Canvas + synthesized WebAudio),
  zero network requests, zero libraries, no build step.
- Controls: mouse / arrow keys aim; Q/E set curl (W straight); hold
  SPACE or mouse to charge power, release to deliver; hold SPACE while
  the stone slides to sweep (travels farther, holds its line, leaves a
  brush trail with sweepers); M mute, P pause, R restart.
- Rules implemented: alternating throws, hammer throws last, closest
  stone to the button scores one per stone nearer than the rival's best,
  a stone short of the far hog line untouched is removed, stones out
  the sides or through the back are removed, a blank end keeps the
  hammer, otherwise the non-scoring team gets the hammer.
- AI opponent plays draws, guards and takeouts based on the stones in
  the house.
- `vendor/makefun-game.ts` was taken from the official public kit and
  copied unchanged (sha256
  `dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`).
  `main.ts` follows the kit starter: it copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` via
  the vendor `buildDossier`.
- License: MIT.

## Self-test results

A local harness drives the real game logic (throw, slide, collision,
sweep, hog-line removal, scoring, hammer change, full match) and checks
for console errors:

```
PASS non-hammer throws first
PASS draw stone stops in play y=178 x=649
PASS turn alternates
PASS collision moves target moved=145px
PASS sweeping travels farther plain y=258 swept y=89
PASS short stone removed
PASS scores 2 for closest team [2,0]
PASS hammer to non-scoring team
PASS full match completes final 0-7 ends=[[0,0,0,0],[1,2,2,2]]
PASS no console errors
10 passed, 0 failed
```

Power/friction were calibrated during testing (stones initially ran
through the house). Running `main.ts` locally successfully produces
`dossier.json`.

## Fix pass (2026-12-31)

- Fixed "THE CALL" panel text overflow: the headline and sub-line are
  now wrapped with measured widths (with a safety margin for wider
  serif fallbacks), the headline shrinks to fit at most two lines, the
  sub-line is positioned below it, and the panel is clipped so text
  cannot spill past the frame. Self-test re-run after the fix:
  10 passed, 0 failed.
- Screenshots: headless Chrome is blocked in the build sandbox
  ("Hatch WebGL domain policy is required for browser startup"), so the
  four screenshots are renders produced by executing the game's own
  script through a recording Canvas shim, re-rendered after the
  overflow fix. They show the real game scenes (cover/menu, aiming,
  sweeping delivery, end score). They should be re-taken in a real
  desktop Chrome before submission using the same `?scene=` URLs.
