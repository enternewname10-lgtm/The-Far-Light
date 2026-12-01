# 05: EVENT PLANNER: *The Far Light* (30-Day Timeline)
Builds on docs 01-04 (unchanged). Replaces the earlier 21-day draft of this file.
**Legend:** **[C]** = author's timeline (as submitted). **[S]** = my suggestion, not yet approved. **[FLAG]** = needs decision.
Each day is ~5 minutes of core gameplay [C]. Red = red-light event. Never explained, never shown as a creature [C, doc 04].

## Approved Decisions: Player, Death, Perspective [C]
1. **Burn is the only playable character** for the whole game. No switching to Loonie, Mikey or DJ; they are AI/script-controlled.
2. **Burn's death = game over.** The playthrough ends and the player restarts from the most recent major checkpoint. Control never passes to another character.
3. **Burn can be endangered by:** hunger, cold, fatigue, dangerous exploration, environmental events, story encounters. HUD stays exactly 3 bars (Hunger, Cold, Fatigue); no health or psychological bars without approval.
4. **Other deaths:** **Loonie dies on Day 29 (guaranteed).** Mikey and DJ outcomes may vary with decisions; **no permanent deaths for them without approval.**
5. **Perspective:** every event is experienced through Burn. The player sees others' reactions, feels the consequences of choices, and never receives information Burn couldn't reasonably know.

**[S] Death design (needs approval):**
- Death comes from the survival bars, not from the red light. Per doc 04 the light never acts on the player; "story encounters" and "dangerous exploration" deaths must trace to cold, exhaustion, falls through ice, getting lost, etc.
- **Fairness:** always preceded by diegetic warnings (shivering, stumbling, tunnel vision) and a recoverable window; no instant deaths without a prior cue.
- **Death screen:** short, quiet, no gore; shows a one-line cause so the player learns, then offers checkpoint restart.
- **Checkpoints:** autosave at each dawn plus "major" checkpoints at Days 1, 4, 8, 14, 21, 24, 28 and 29 start. Restart returns to the latest of these; hidden state (trust, paranoia, supplies, gold) restores with it.
- **Failed-escape ending (Day 30) is a story ending, not a death game-over;** after it, the player may reload the Day 28 checkpoint.
- **Loonie's death (Day 29):** outcome fixed [C]. **Cause branches by player decisions [C: author chose B or C]; see "Loonie's Death: Branching Cause" below.** Burn is present and the death ties to his fear of being responsible [C, doc 03] and Loonie's fear of not getting home [C].

## Loonie's Death: Branching Cause
**[C]** Loonie dies Day 29 in every playthrough. Cause is **B (ambiguous)** or **C (human conflict)** depending on the player's decisions.

**[S] Hidden variable: `Trespass` (0-3).** Rises only through the player's own choices, never through random events:
| Choice | Day | Effect |
|---|---|---|
| Take food/supplies from a cache or stores that clearly belong to someone else when the group is starving | 17 (the "unusual object") or 26 | +1 / +1 |
| Ignore clear signs that the area is in use (marked trails, a trapline) and cut through anyway on the escape route | 28-29 | +1 |
| Disregard or hide evidence of others' presence from the group | 9-12 | +1 |
Choices are framed as survival decisions, with the ethical weight visible to Burn (he knows it belongs to someone).

**Branch rule [S]:** `Trespass` 0-1 → **B**. `Trespass` 2-3 → **C**.

**Branch B (ambiguous):** During the escape in bad conditions, Loonie separates from Burn in the dark and is found dead. Cause stays unresolved (cold, a fall, an animal, a person, the unexplained). Nobody is blamed; Burn must live with not knowing.

**Branch C (human conflict):** Burn and Loonie, travelling through land and stores the group has taken from, meet the people who depend on them. A confrontation Burn cannot fully understand ends in Loonie's death.

**Guardrails for C [C from doc 03; S for specifics]:**
- It is a **consequence of the men's own decisions**, never an unprovoked attack; the community's reasons are understandable and written from their perspective.
- The people are **individuals with agency**, not a faceless threat or "monsters"; no horror framing, music or camera treatment applied to them. Horror tools stay with the cold, dark and the red light.
- **No link to the red light.** No character explains the light through them, and the light is never attributed to any belief or group. Wendigo remains only a belief characters might mention, never a creature [C].
- Burn's limited knowledge [C]: he understands only what he could reasonably see and hear; no "omniscient" explanation.
- Terminology: use the specific community/nation name once chosen, never "tribe"/"natives" in game text. Name and details to be set with **Oji-Cree/Anishinaabe advisors**, who review before this content is built.
- Not in the prototype or vertical slice (Days 1-4).
- Day 30 endings still follow [C]; in C, the law-vs-survival theme (doc 01) can surface in the aftermath, e.g., how the survivors' account will be judged. To be decided in the narrative task.

## Phases [C, overlap fixed]
Author's headings overlapped (Days 1-10 and 8-15). Used here: **1-7 Establishing**, **8-15 Growing unease**, **16-23 Trust breaking**, **24-30 Desperation**.

## Timeline [C]
| Day | Title | Events | Type |
|---|---|---|---|
| 1 | The Situation | Wake at camp; weather has trapped them; assess food, firewood, supplies; Mikey organizes camp; agree to wait for rescue | STORY/tutorial |
| 2 | Firewood | Burn and Loonie gather wood; DJ complains; Mikey insists everyone contributes; wood-gathering mechanics | Tutorial/REL |
| 3 | Supplies | Inspect food; supplies won't last; first rationing decision | CAMP |
| 4 | The Forest | Burn explores; notices something between the trees; faint **red light**; gone when he looks again | **RED #1** |
| 5 | A Normal Day | Repair cabin; Loonie talks about getting home; quiet end | QUIET/REL |
| 6 | Strange Sounds | Noises outside at night; Mikey: animal; DJ: someone nearby; nobody investigates | SND |
| 7 | First Argument | Food portions dispute; Mikey wants stricter rationing; Burn decides response; trust shifts | CAMP/REL |
| 8 | Another Sighting | Red light farther into forest; Burn sees it; others disagree | **RED #2** |
| 9 | Exploration | Explore nearby area for supplies; find sign somebody travelled through before | OBJ |
| 10 | The Gold | Discuss the gold; argue about getting home; Burn's hidden gold undiscovered | REL/STORY |
| 11 | Missing Supplies | Something missing; suspicion; nobody admits taking it | OBJ/CAMP |
| 12 | The Footprints | Unfamiliar footprints near camp leading to forest; origin unclear | SND/OBJ |
| 13 | A Difficult Decision | Food low; player divides portions; someone unhappy | CAMP |
| 14 | The Light Gets Closer | Red light much closer; DJ wants to investigate; Mikey refuses | **RED #3** |
| 15 | The Argument | Major argument; old frustrations; Burn supports or challenges Mikey | REL |
| 16 | Bad Weather | Conditions worsen; tasks harder; fire harder to maintain; **Mikey falls ill (approved; non-fatal; Day 16 onset is my suggestion)** | CAMP |
| 17 | Searching | Burn searches; finds unusual object/disturbance; meaning unclear | OBJ |
| 18 | Loonie's Worry | Loonie talks about his mother; wants home; Burn responds | REL |
| 19 | DJ's Decision | DJ proposes a risky trip for help; Mikey disagrees; player involved | REL/CAMP |
| 20 | The Secret | Someone questions whether all gold is accounted for; Burn's secret riskier; player handles suspicion | CAMP/REL |
| 21 | The Red Light | Appears near edge of camp; all notice; nobody agrees; no explanation | **RED #4** |
| 22 | Disappearance | An important item missing; argument; suspicion harder to control | OBJ/CAMP |
| 23 | No Sign of Rescue | Realize nobody is coming; hope weakens; discuss whether to keep waiting | STORY |
| 24 | The Plan | Mikey proposes escape plan; disagreement; Burn decides support | STORY/REL |
| 25 | Preparation | Prepare supplies; decide what to carry; gold becomes conflict | CAMP |
| 26 | The Last Supplies | Food and firewood serious; hard rationing; relationships break | CAMP |
| 27 | The Closest Sighting | Red light extremely close; something moves/makes sound; nobody gets clear look; can't agree | **RED #5** |
| 28 | The Decision | Stay or escape; earlier choices decide who cooperates; plan finalized | STORY |
| 29 | Leaving Camp | Escape begins; harsh conditions; consequences of choices; red light again; **Loonie dies (guaranteed, witnessed by Burn; cause TBD)** | **RED #6** / DEATH |
| 30 | The Far Light | Final sequence by decisions. **Escape:** survivors reach safety; light appears once more, identity unknown. **Failed:** light extremely close; cut to black; fate never confirmed | ENDING |

## Review Against Approved Docs
**What works:** RED days (4, 8, 14, 21, 27, 29) escalate in distance and follow quiet days (Day 5), matching doc 04's pacing; the four relationship pressure points (rationing, Mikey, DJ's risk, Loonie's mother) map to doc 03.

**[FLAG] 1. Session length mismatch.** 30 days x 5 min = ~2.5 hrs core play. Doc 01 says ~8-10 hrs; doc 02 says a day is 8-12 min. *Recommend:* accept ~5 min/day as the new target and update docs 01 and 02 later (not edited now).

**[FLAG] 2. Footprints and "somebody travelled through" (Days 9, 12).** Risk: reads as a threatening outsider, and could point suspicion toward Indigenous people, which doc 03's locked rules forbid. *Recommend [S]:* Day 9 shows signs of the post's *earlier occupants* (abandoned traders/trappers), not a lurking presence. Day 12 prints stay ambiguous (could be the men's own, an animal, a sleepwalker, a returning member), and no character blames Indigenous people. Camp suspicion stays inside the four.

**[FLAG] 3. Illness/injury (Mikey's illness approved).** Mikey is sick from Day 16 [S: weakened but alive through Day 29; his control is slipping, which hits his fear of losing; Burn carries more work; his Day 24 escape plan comes from a weakened position]. **Loonie's cause of death:** resolved as branching B/C by player decisions (see "Loonie's Death: Branching Cause"); drivers and guardrails await approval. Loonie's Day 29 death is now approved. Doc 02 still expects illness in Act II. *Recommend [S]:* one illness/injury event (e.g., Day 16 or 26), non-fatal, affecting Burn or an NPC's behavior. No other permanent deaths without approval. Needs approval before it's written in.

**[FLAG] 4. Day 11 and Day 22 repeat the same beat (missing item).** *Recommend [S]:* Day 11 = missing food; Day 22 = a tool the escape plan needs (snowshoes/axe/lantern oil), so it pays off on Days 24-28. Keep oil fair per doc 04: warn before it matters.

**[FLAG] 5. Act III / NWMP and consequences.** Concept's third act (outside authorities arriving months later) isn't in the 30 days. *Recommend [S]:* an epilogue after Day 30, or leave it to the later narrative task. Your call.

**[FLAG] 6. Day 27 "something moves or makes a sound."** Acceptable only if it stays ambiguous (animal, person, wind-blown, imagination). No clear look, no creature design [C].

**[S] Smaller notes:** Day 4 happens in daylight/dusk? Make it dusk so the light is visible and Burn is outdoors by choice. Day 14: let the player choose whether to side with DJ or Mikey, but keep every choice from revealing the truth. Day 21: the "edge of camp" sighting is the best candidate for the vertical-slice horror sequence if you want a bigger one.

## Pacing Rules Check [S]
Max 1 major event/day, 2 minor. RED gaps: 4, 8, 14, 21, 27, 29 (gaps 4, 6, 7, 6, 2) meets doc 04. QUIET days: 5 and 23 (consider 1-2 more in Days 16-22). Silence before/after each RED.

## Event Template [S]
```
Day / ID:    ## (type)
Trigger:     slot (dawn/day/dusk/night) + conditions
Location:    cabin / clearing / treeline / woodpile / ice
Cues:        sights and sounds (no creature shown)
Readings:    >=2 (person / signal / environment / exhaustion / creature-unconfirmed)
Witnesses:   who sees it; how accounts differ
Player opts: ignore / watch / tell / investigate / go out / douse lantern
Effects:     small hidden changes (paranoia, morale, trust); no direct damage
Fairness:    cabin glow visible; warnings given; no unrecoverable loss
```

## Planner Logic [S]
Fixed days above; hidden state (paranoia, morale, trust, supplies, gold-discovered) alters *flavor* (who argues, who notices, how bad), never skips a RED. Data stored in a simple table (CSV/JSON) so events can be added without code.

## Prototype / Vertical Slice [S]
**Days 1-4 (~20 min)** fit the 15-20 minute slice target: situation, firewood, rationing choice, first red-light sighting as the ending hook. If you want a bigger horror sequence inside the slice, use a short version of Day 6 sounds at the end of Day 3.
Postponed: dynamic scheduling, state carryover across many days, branching endings.

## Decisions Needed
1. Accept 5 min/day and revise docs 01/02 later?
2. Approve Flag 2 (footprint/earlier-occupant handling).
3. Add a non-fatal illness/injury event (Flag 3)? Also: cause/circumstances of Loonie's Day 29 death, and the death/checkpoint design above.
4. Approve Day 22 = escape-critical tool (Flag 4).
5. Epilogue/NWMP handling (Flag 5).
