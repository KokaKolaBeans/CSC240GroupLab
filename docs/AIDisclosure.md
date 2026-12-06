# AI Disclosure

Every AI-assisted piece of the project. Each member can explain every file listed.

| Date | Member | Tool | What was asked | Files | What we did with it |
|---|---|---|---|---|---|
| 2026-11-26 | Kazim | Gemini | Template and General Ideas on AI Decision Tree implementation | | Used as a starting point for AIDecisionTree; the final code is tested by `test_ai.cpp` (4 scenarios, all pass) |
| 2026-11-29 | Kazim | Gemini | Review of AI Decision Tree and Main implementations | | Reviewed the feedback; final code merged in PR #9 |
| 2026-11-29 | Adrian | Claude Code | Write a failing test driver and a stub header for the HashTable | `tests/test_hashtable.cpp`, `src/HashTable.h` (declarations and pre/postconditions; bodies are stubs) | Kept as the test-first starting point for the HashTable |
| 2026-11-29 | Adrian | Claude Code | Implement HashTable (separate chaining, polynomial hash) until the driver passes | `src/HashTable.h` | Kept; `test_hashtable.cpp` passes (40 checks) |
| 2026-11-29 | Adrian | Claude Code | Draft the shared headers from the agreed signatures (adds `Monster::getSpeed`), plus test-only stand-in bodies | `src/Move.h`, `src/Monster.h`, `src/Player.h`, `tests/support/TestMonsterPlayer.cpp` | Headers used as the shared interface; the stand-in was deleted once the real classes landed (PR #7) |
| 2026-11-29 | Adrian | Claude Code | Test-first TurnHeap (speed max-heap, ties to player) | `src/TurnHeap.h`, `src/TurnHeap.cpp`, `tests/test_turnheap.cpp` | Kept; `test_turnheap.cpp` passes (28 checks) |
| 2026-11-29 | Adrian | Claude Code | Test-first GameState (Players in `HashTable<Player*>`, KO'd active returns nullptr) | `src/GameState.h`, `src/GameState.cpp`, `tests/test_gamestate.cpp` | Kept; `test_gamestate.cpp` passes (25 checks) |
| 2026-11-30 | Dhun | Claude | Finish my started Monster.cpp/Player.cpp to match the shared headers; add types and move effects (corrupt, heal) to Move.h/Monster.h; reformat to the repo's style | `src/Move.h`, `src/Monster.h`, `src/Monster.cpp`, `src/Player.h`, `src/Player.cpp`, `tests/test_monster.cpp` | Kept my attack, type and corrupt logic; reviewed the added bounds checks and clamping; `test_monster.cpp` passes (66 checks) |
| 2026-11-30 | Dhun | Claude | Debug pointer/memory handling in my MoveStack and MoveHistory undo/redo implementation; help hook up `GameState::getActiveSlot` for slot restoration and expand `test_stack.cpp` | `src/MoveStack.h`, `src/MoveStack.cpp`, `src/GameState.h/.cpp` (one getter), `tests/test_stack.cpp` | Reviewed and kept the changes; traced undo/redo by hand; `test_stack.cpp` passes (54 checks) |
| 2026-12-06 | Adrian | Claude Code | Wire `TurnHeap::rebuild()` into the battle loop (only this round's attackers act); checked against recorded battle output from before the change | `src/Main.cpp` (attack-order block) | Kept; merged in PR #11 |
| 2026-12-06 | Adrian | Claude Code | Draft the four Feature Documentation answers for the TurnHeap CFF | `docs/GroupLab_FeatureDocumentation.md` | Draft kept as the basis of the final Feature Documentation answers |
