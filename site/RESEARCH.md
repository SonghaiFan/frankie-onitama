# Onitama: editorial research

Inspected 2026-12-02. Research and design concern only the independent introduction; no game behavior changed, model calls made, or environment files read.

## Thesis and distinct role

**Interpretation:** Onitama makes a move a transfer of future possibility. Position alone does not describe a position: the two hands, shared card and player to move also matter. Pages earns a distinct role by explaining this design and its implementation, with a single authentic opening App capture; play belongs in the deployed App.

## Claim ledger

| Claim | Status | Owning source |
| --- | --- | --- |
| Game design is credited to Shimpei Sato; Arcane Wonders publishes the cited edition. | Confirmed | [Publisher product page](https://www.arcanewonders.com/product/onitama/); [official rulebook, credits](https://www.arcanewonders.com/wp-content/uploads/2021/05/Onitama-Rulebook.pdf#page=2). |
| Martial-arts schools/shrine language is the publisher's thematic fiction, not evidence of an ancient traditional game. | Confirmed theme; historical inference explicitly avoided | Same publisher page and rulebook. No historical origin/date claim used. |
| Five cards circulate: two per player plus one shared; the card used is exchanged with the shared card. | Confirmed | Publisher product page; `src/utils/gameManager.ts:544–580`; `src/utils/dataLoader.ts` regular selection and createNewGameAsync. |
| Two wins: capture the opposing master, or bring your own master to the opposing temple arch. | Confirmed in implementation; rulebook reference supplied | `src/utils/gameManager.ts:678–712`; official rulebook. |
| Five-by-five board; same ordinary move patterns for master and students; Blue reverses both coordinate axes. | Confirmed | `gameManager.ts:11–25,36–50,109–146`; `dataLoader.ts:createInitialBoard`. |
| Normal legal destinations are on board and do not contain a friendly piece. | Confirmed | `gameManager.ts:isValidTargetPosition/getPossibleMoves`. Special piece handling is separate. |
| State includes board, hands, shared card, player, winner and variant phase. | Confirmed | `src/types/game.ts:GameState`; `gameManager.ts:createInitialGameState`. |
| The used card becomes shared, prior shared replaces its hand slot, then player changes and wins are checked. | Confirmed | `gameManager.ts:completeTurn`. |
| AIService calls AIFactory directly; factory has easy, AlphaBeta and three Monte Carlo algorithms. AlphaBeta delegates iterative-deepening negamax to BaseAI, with alpha-beta bounds and transposition table. | Confirmed source architecture, not strength/performance validation | `src/utils/aiService.ts`; `src/utils/ai/aiFactory.ts`; `src/utils/ai/algorithms/alphaBetaAI.ts`; `baseAI.ts:503–704`. |
| AI is disabled for selected windway or dual packs. | Confirmed | `src/utils/aiRestrictions.ts`. |
| Win percentage is logistic mapping of heuristic/search score, with constant 300; no calibration claim. | Confirmed | `src/utils/ai/winProbability.ts:scoreToWinProbability`. |
| Wind variant has neutral center spirit and first/second move state; deal guarantees at least three wind cards; dual cards choose patterns by piece type. | Confirmed implementation, physical-rule equivalence unverified | `dataLoader.ts:selectWindwayCards/createInitialBoard`; `gameManager.ts:getMovesForPiece/handleWindDualMoveFirst/Second`. |
| Changing a hand changes legal moves even on the same board; using a strong card also makes it available to the opponent after their next move. | Interpretation directly derived from confirmed exchange and legality rules | Publisher page; `gameManager.ts:getPossibleMoves/completeTurn`. |

## Limits and publication rules

No official endorsement, affiliation or asset/rulebook license is established. Credit original game; link primary sources; paraphrase briefly. No claim of measured AI strength, calibrated win odds, exhaustive rules parity, or fresh capture. `board-current.png` is an existing actual-App capture dated 2026-11-06 in `project.json`; do not label it a new recording. App URL uses current `project.json`, not stale GUIDE prose. Search surfaced the official PDF's indexed content; direct full-PDF open failed due to its size, so avoid detailed quotations. No paid API, database or live gameplay action was needed.
