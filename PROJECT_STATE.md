# PROJECT STATE: The Far Light

**Updated after Task 04.**

## Documents
| File | Status |
|---|---|
| CLAUDE.md | Project instructions |
| docs/01_GameConcept.md | Approved |
| docs/02_CoreLoop.md | Approved (HUD = 3 bars: Hunger, Cold, Fatigue) |
| docs/03_Characters.md | Approved; flags resolved |
| docs/04_HorrorMechanics.md | **Drafted, awaiting approval** |

## Locked Decisions
- Playable: Burn only. NPCs: Loonie, Mikey, DJ.
- Loonie carries a pouch of coins (no "loonies": 1987 anachronism).
- Setting: abandoned trading post the four prospectors found.
- Indigenous people: non-playable, real agency, advisor review; never the source of the red light or horror; wendigo is only a belief, never a creature.
- Hidden: morale, paranoia, trust, lantern oil. Visible: Hunger, Cold, Fatigue.
- Red light: never explained, never shown as a creature, unexplained in every ending.

## Task 05 Update: Approved Decisions
- **Burn is the only playable character.** No character switching; Loonie, Mikey, DJ are AI/scripted.
- **Burn's death = game over;** restart from the most recent major checkpoint. Control never passes to another character.
- **Checkpoint restart system:** autosave at dawn plus major checkpoints (proposed days in docs/05; awaiting approval).
- **Loonie dies on Day 29 (guaranteed).** Mikey/DJ: no permanent deaths without approval.
- All events from Burn's perspective; player never learns what Burn couldn't know.
- HUD remains 3 bars (Hunger, Cold, Fatigue); danger sources: hunger, cold, fatigue, exploration, environmental events, story encounters. The red light never kills directly.

- **Mikey gets sick** (non-fatal; proposed onset Day 16).

## Open Flags
- **Loonie's Day 29 cause of death:** author chose B (ambiguous disappearance) or C (human conflict with a local community) depending on player decisions. Proposed `Trespass` variable and guardrails in docs/05 await approval; advisor review required before C is built; not in prototype.
- Confirm 04 Flag 1: creature as one unconfirmed reading supersedes doc 01's "no monsters / truth stays human."

## Prototype Scope (from 04)
Lantern (4 brightness states), cabin glow anchor, one red-light event, three ambient sounds, 2-3 NPC reactions.
Postponed: off-camera NPC AI, hallucinations, procedural events, large map.

## Task 05: Event Planner
docs/05_EventPlanner.md holds the author's 30-day timeline (~5 min/day) plus review flags, awaiting approval. Open: session-length mismatch with docs 01/02, footprint/Indigenous-suspicion handling, illness/death events, Day 22 item, NWMP epilogue. Slice suggestion: Days 1-4.

**Task 05 status: APPROVED** (30-day timeline, Burn-only play, death/checkpoints, Loonie B/C branching death, Mikey's illness).

## Task 06: Vertical Slice Design: COMPLETE (design drafted; items in docs/06 section 10 await approval)
docs/06_VerticalSlice.md: Days 1-4, ~5 min each. Outdoor campfire, firewood, 3-option ration choice (Day 3), scripted red-light sighting (Day 4 dusk), unsettling night, lantern with 4 brightness states, Day 2-only death rule. UE5 + Blueprints, no complex AI.
Build order recommendation: see docs/06 / task summary.

## Next Task
Task 07: not started (per instruction).
