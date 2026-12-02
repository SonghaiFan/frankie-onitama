# Onitama editorial introduction maintenance

English: https://songhaifan.github.io/frankie-onitama/ · Chinese: `zh/`.
The App action uses `site/project.json` (`https://onitama-game.vercel.app`). The introduction builds independently of Next.js and never needs environment files, model calls or database access.

## Editorial contract

Read `site/RESEARCH.md` and `site/DESIGN.md` before editing. The page explains the game’s design, authorship and implementation; the deployed App handles play. Keep exactly one genuine App screenshot at the opening, with a direct App CTA. Below it use sourced prose and, only if useful, sparse static conceptual diagrams. Do not restore board/card controls, galleries, GIF walkthroughs, screenshot tabs or generic feature cards.

`site/landing.py` owns both languages and the semantic structure; `site/landing.css` owns editorial composition. `site/build.py` remains the build entry point and preserves the brand metadata/family navigation. Final HTML does not load legacy `cards.js` or old demonstration markup, even though the compatible earlier build stage still emits their assets. Keep both languages, canonical/hreflang, Open Graph, favicon and the useful anchors `#rules`, `#use`, `#screens`, `#start`.

## Claim owners

| Topic | Read before editing |
| --- | --- |
| Designer, publisher, thematic context, basic rules | [Arcane Wonders](https://www.arcanewonders.com/product/onitama/), [official rulebook](https://www.arcanewonders.com/wp-content/uploads/2021/05/Onitama-Rulebook.pdf). Credit Shimpei Sato. Never frame the theme as proof of ancient origin or imply official endorsement. |
| Moves, orientation, exchange, capture and temple | `src/utils/gameManager.ts`, `src/types/game.ts`. |
| Deal and wind behavior | `src/utils/dataLoader.ts`, `gameManager.ts`. The App guarantees at least three wind cards; do not claim physical-rule equivalence. |
| Local AI and restrictions | `src/utils/aiService.ts`, `ai/aiFactory.ts`, `ai/algorithms/baseAI.ts`, `aiRestrictions.ts`. |
| Advantage percentage | `src/utils/ai/winProbability.ts`. Describe heuristic mapping, never calibrated odds. |

## Image provenance

The sole narrative App image is `site/assets/board-current.png`, copied to `media/board.png`. Existing metadata in `site/project.json` dates it to 2026-11-06, revision `084853d692473a67c60e9cafe8a9975d685555aa`; this redesign did not recapture it. `ASSET-INVENTORY.md` retains historical provenance of other assets, which are not displayed in the editorial page. Approved `public/frankie-onitama-lockup.svg` and signature are reused unchanged.

To replace the image, capture an actual settled Standard Pack game with all five cards visible and no private content. Update provenance, both alt/caption strings and responsive crop. Do not synthesize gameplay or mislabel an old capture as current deployment verification.

## Build and review

```sh
python3 site/build.py --out _site
python3 -m http.server 8360 --directory _site --bind 127.0.0.1
```

Inspect EN and `zh/` at 1440, 390 and 320 pixels. Check no horizontal overflow, one main image, no broken images, valid App/source links, keyboard skip/focus, useful old anchors, fixed paper identity under dark preference and reduced-motion behavior. The stylesheet is content-hashed to prevent stale caches. No App build, live match or model request is required. Publishing remains a separate root-coordinated action; this task does not commit, push or deploy.
