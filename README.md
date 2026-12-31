# House of Frost — Curling

An original, complete curling game that plays **offline in a desktop browser**
from static files. No network request, no libraries, no build step: the whole
game is `game/index.html` (Canvas + synthesized WebAudio sound).

You are **AURORA** (cyan) against the AI **EMBER** (orange), or play two-player
on one keyboard. A match is 4 ends, 6 stones a side. The sheet is seen from
above with the house, both teams' stones, a brush trail while sweeping, and
the end, hammer and score always on screen.

## Play

Open `game/index.html` in desktop Chrome (or serve `game/` with any static
server). Then:

- **Mouse / ← →** — aim the delivery line
- **Q / E** — curl left / right (**W** for straight)
- **Hold SPACE or mouse** — charge power (draw ≈ 55–65, takeout ≈ 78–92)
- **Release** — deliver the stone
- **Hold SPACE / mouse while it slides** — sweep: the stone travels farther
  and holds its line, leaving a brush trail
- **M** mute · **P** pause · **R** restart

Rules implemented: alternating throws, hammer throws last, closest stone to
the button scores one per stone nearer than the rival's best, a stone short
of the far hog line untouched is removed, stones out the sides or through
the back are removed, blank end keeps the hammer, otherwise the team that
did not score gets the hammer. The AI draws, guards and plays takeouts.

## Hand-in program

`main.ts` (Node 22.18+) copies `game/` and `screenshots/` to `/output` and
writes `/output/dossier.json` using `buildDossier` from
`vendor/makefun-game.ts` — the make.fun kit copy, unchanged
(sha256 `dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`).
Locally: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts`.

## Screenshots

`screenshots/` holds 4 renders of the game's own code (cover/menu, aiming,
sweeping delivery, end score), produced by executing the game script through
the recording canvas shim in `tests/render-ops.mjs` because headless Chrome
was blocked in the build sandbox. Before submitting, re-take them in a real
desktop Chrome with `tests/screenshots.sh` (same scenes, `?scene=` URLs).

## Self-test

`node tests/selftest.mjs` drives the real game logic in headless Chrome
(throw, slide, collision, sweep, scoring, end change, full match) and
checks for console errors. See `tests/RESULTS.txt`.

## License

MIT (OSI-approved) — see `LICENSE`. `vendor/makefun-game.ts` is the kit's
file, copied unchanged as the competition requires.
