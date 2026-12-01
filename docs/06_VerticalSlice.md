# 06: VERTICAL SLICE: *The Far Light* (Days 1-4)
Builds on docs 01-05 (unchanged). Design only; no code or Unreal assets yet.
**Legend:** **[C]** = from approved docs/brief. **[S]** = suggestion, needs approval. **[FLAG]** = decision needed.

## 1. Goals [C]
- ~20 min: four days of ~5 min each. Burn is the **only** playable character; Loonie, Mikey, DJ are AI/scripted [C].
- Proves: movement, interaction, firewood + campfire, rationing, 3-bar HUD, lantern/darkness, one scripted red-light encounter, character reactions.
- Red light stays mysterious; no creature, no explanation; no hidden-stat HUD (morale, paranoia, trust, lantern oil hidden) [C].
- Not in slice: Loonie's Day 29 death and branching (still canon), Trespass system, Mikey's illness, Day 5+ events.

## 2. Slice Flow
| Day | Title | Time budget | Purpose |
|---|---|---|---|
| 1 | Trapped | 5:00 | Characters, setting, supplies, "help will come" |
| 2 | Work | 5:00 | Movement, firewood, campfire, return before nightfall |
| 3 | Supplies | 5:00 | Food, ration decision, visible consequences |
| 4 | The First Light | 5:00 | Red-light sighting, reactions, unsettling night |

Day clock [S]: **Dawn 0:30 / Day 2:30 / Dusk 1:00 / Night 1:00** per day. Days 1 and 3 can be less free-roam and more guided.

### Day 1: Trapped
| Beat | Time | Content |
|---|---|---|
| Wake | 0:30 | Burn wakes in the cabin; frost on the window; breath visible indoors; quiet intro |
| Look outside | 0:45 | Heavy snow and whiteout beyond the clearing; the trail is gone (explains why they're trapped) |
| Assess | 2:00 | Interact with woodpile, food shelf, lantern, tools, gold box; each shows a short line and a visible state, no menus |
| Meet the group | 1:00 | Mikey takes charge and lists what to check; DJ confident and a little restless; Loonie looks to Burn for reassurance; **they agree to wait for help** [C] |
| Close | 0:45 | Dusk; Mikey sets the day's plan; fade to Day 2 |
**Environmental storytelling [S]:** a trade ledger with torn pages, tally marks scratched on a beam, old boots by the door, a cold stove: the post's earlier occupants, nothing threatening.
**Optional [S]:** Burn can glance at one spot in the cabin; no UI, no reveal, a single quiet beat acknowledging he's already set aside part of the gold (the player knows; others don't) [C, doc 03].
**Checkpoint:** start of Day 1 (major) [C, doc 05].

### Day 2: Work
| Beat | Time | Content |
|---|---|---|
| Tasks | 0:30 | Mikey assigns wood duty; DJ complains; Loonie offers to help |
| Tutorial | 0:30 | Movement, camera, interaction prompts introduced naturally |
| Gather | 2:00 | Collect fallen limbs/logs at the **firewood area** (~40 m from cabin); carry 2 per trip; target **6 logs** |
| Campfire | 0:30 | Burn adds logs; campfire lights and warms; cold recovers near it |
| Return deadline | 1:00 | Light fades; getting back before full dark is the goal; late return raises Cold and dims vision |
| Night | 0:30 | Group by the fire; short end beat; sleep skip |
**Rule [S]:** the cabin window glow and campfire are always visible from the firewood area. Loonie calls out and swings a lantern if Burn is late (fairness).
**Checkpoint:** dawn autosave.

### Day 3: Supplies
| Beat | Time | Content |
|---|---|---|
| Inventory | 1:30 | Burn inspects food (flour, salt pork, beans, tea, lard); the amount is shown as shelf levels, not numbers; Mikey does the counting out loud |
| Reality check | 0:45 | They realize it won't last forever [C] |
| Chores | 1:15 | Short wood top-up task (fast version of Day 2) |
| **Ration decision** | 1:00 | Burn serves the evening meal; three options (below) |
| Reactions | 0:30 | Behavior at the fire shows how it landed |
**Ration options [S]:** (A) **Full shares** for all; (B) **Light shares** for all, saving food; (C) **By work**: bigger portions for those who worked hardest (Burn and Loonie).
| Option | Burn's Hunger | Hidden effect | Visible reaction |
|---|---|---|---|
| A | Restored | + morale, small trust gain with DJ/Loonie, Mikey disapproves quietly | Relaxed talk; Mikey counts what's left |
| B | Partly restored | Small trust gain with Mikey, small morale loss | Quiet table; DJ grumbles |
| C | Restored | Trust gain with Loonie, trust loss with DJ/Mikey (small) | DJ looks at his bowl; Mikey silent |
Effects stay **hidden**; the player learns only through behavior [C]. Differences are small so the slice can't be failed.
**Checkpoint:** dawn autosave.

### Day 4: The First Light
| Beat | Time | Content |
|---|---|---|
| Normal day | 1:30 | Routine wood and chores; optional short talks with Loonie, DJ, Mikey (character moments, no full scenes) |
| Venture out | 1:00 | Burn goes toward the treeline for more wood at **dusk**, alone, with lantern |
| **The light** | 0:45 | See below |
| Return | 0:30 | Back to the fire; Burn may tell the group or stay quiet |
| Reactions | 0:45 | Differing reactions (below) |
| Night | 0:30 | Unsettling sequence (below) |
**Checkpoint:** start of Day 4 (major) [C, doc 05].

#### The Red-Light Encounter [S, within doc 04 rules]
- **Trigger:** Burn passes a marked spot near the treeline at dusk; a small camera hint (a faint reflection, distant crack) makes him look up.
- **Appearance:** a small, steady, dim red point between far trees, ~100-150 m away; no flicker pattern that suggests a clear source.
- **Behavior [C]:** visible while Burn watches; **disappears once Burn looks away or the view is obscured** (drifting snow/branches); if he walks toward it, a natural barrier (drifts, fallen spruce, thickening dark) stops him before danger; no sound or movement is added.
- **Duration:** ~10-15 s visible; ~3 s minimum before it can vanish.
- **Rules:** never gets closer; no creature, shape or sound tied to it; no damage; no explanation. Lantern is at "steady" or "dim" (see §5) with the glow of the cabin visible behind him.

#### Reactions [C: different reactions; S: details]
| Character | If Burn tells them |
|---|---|
| Mikey | Dismisses: a trapper's lantern, snow-glare, tired eyes; wants everyone to keep to the work |
| DJ | Excited; wants to go look; checks who's listening |
| Loonie | Quiet and uneasy; keeps looking toward the treeline; asks Burn if he's sure |
If Burn **stays silent**, behavior shifts slightly: Loonie notices he's distracted; Mikey is unaware. Both paths lead to the same night sequence (small hidden trust/paranoia differences).

#### Night Sequence (unsettling, no scares) [S]
1. Wind drops to near silence; the fire pops loudly.
2. Burn can't sleep (Fatigue is up but sleep is hard); he sits by the fire; DJ lingers at the window; Loonie lies awake.
3. **Optional:** one distant, flat crack in the forest that only Burn hears; he tells nobody. (Day 6's first group-noticed sounds are unaffected.)
4. **Final shot:** Burn looks at the window; for a moment the glass shows a dim red glow as the fire shifts. It could be the fire's reflection or the light. It fades. Cut to black.
**Hook:** the player is left wondering whether they saw it; Day 5 is a quiet day [C].

## 3. Core Systems (Blueprint-friendly) [S]
| System | Slice design |
|---|---|
| **Movement** | Walk and jog (jog costs more Fatigue). Slower in deep snow and when cold/limping. No jump/crouch. |
| **Camera** | Third-person over-the-shoulder, tight follow-cam, small collision/zoom, slight sway; limited vertical range. |
| **Interaction** | One button, proximity prompt (small icon), short "hold" for work actions (pick up, serve). One prompt visible at a time. |
| **Firewood** | Logs/limbs scattered at the wood area; carry 2 max; drop at woodpile or campfire; visible on Burn's arms. |
| **Campfire** | Light radius + warmth zone; burns through logs over time; visible flame size shows fuel; the group gathers here. |
| **Rationing** | Day 3 and later: a diegetic serving moment (no spreadsheet UI) with 3 options. |
| **Lantern** | On/off; four brightness states from hidden oil (full / steady / dim / guttering); refilled each dawn in the slice. |
| **Darkness** | Dusk-to-night lighting plus fog; cabin window and fire as anchors. |
| **NPC reactions** | Scripted barks and idle animations triggered by events and Burn's choices. |
| **Red-light event** | One scripted actor, camera-visibility trigger, fade logic. |

## 4. Survival HUD (exactly 3 bars) [C]
Hunger, Cold, Fatigue: minimal icons, bottom-left, fade when stable. Hidden: morale, paranoia, trust, lantern oil [C].
| Bar | Rises/falls (slice tuning [S]) | Diegetic cue |
|---|---|---|
| **Hunger** | Falls slowly over the day; restored by meals (Day 3 choice sets amount) | Slower walk, trembling hands at low |
| **Cold** | Falls outdoors away from fire; recovers at campfire; faster after dark | Shivering, hunched posture, visible breath, frosted collar |
| **Fatigue** | Rises with work and jogging; recovers with rest at the fire and sleep | Head drops, slower turn, edge blur |
**Slice death rule [S, doc 05]:** possible only on Day 2 if Burn stays out after nightfall and ignores repeated warnings (Cold at max for ~20 s); Loonie's lantern signal and cues come first. Death = quiet screen with a one-line cause, restart from Day 2 dawn. Days 1, 3 and 4 have no death states.

## 5. Lantern and Darkness [S, doc 04]
| State | Visibility radius | When in the slice |
|---|---|---|
| Full | 100% | Day 2 dusk |
| Steady | ~80% | Day 4 dusk |
| Dim | ~60% | Day 4 sighting (fairness: still readable, atmospheric) |
| Guttering | ~40% | Not used in the slice |
Always visible: the cabin window glow and campfire. Never total darkness [C]. Oil never shown; the flame size is the signal.

## 6. Environment [C]
One wooden trading post (interior + clearing); a small snowy forest with a **firewood area**; one campfire; a limited boundary (whiteout/drift/dense dark so it reads as natural, not as an invisible wall). No open world.
**Audio [S]:** wind, snow crunch, wood creak, fire, lantern hiss, breath, one distant crack, silence; the silence on Day 4 night is the key sound.

## 7. Technical Direction (Unreal Engine 5) [C/S]
- UE5, **Blueprints only**; start from the **Third Person** template, adapting the camera to over-the-shoulder.
- **NPCs:** simple Blueprint state machines and **Level Sequences** for scripted moments; **no Behavior Trees or complex AI** in the slice [C].
- Day clock, bars and flags in a few Blueprints (GameMode/GameInstance); hidden values as plain variables.
- Assets from free/starter or licensed marketplace packs (check licenses); period props kept simple; low-poly OK because darkness hides detail [doc 01].
- Documentation/code editing in VS Code; Unreal builds and runs the game [C].

## 8. Slice Complete When [S]
- A player can play Days 1-4 without help in ~20 min.
- Cold, firewood and the return deadline create mild tension on Day 2.
- The Day 3 choice produces visible, different behavior.
- The red light appears, vanishes and leaves players unsure what it was.
- Players can describe each character's personality afterward.
- No stat is shown except Hunger, Cold, Fatigue.

## 9. Cut / Postponed
Hunting/fishing, cabin repair, illness, hidden-gold mechanic beyond the optional beat, NPC autonomous behavior, Trespass system, weather simulation, save system beyond checkpoints, Days 5+.

## 10. Decisions Needed
1. **Campfire vs. cabin hearth [FLAG]:** the brief lists one campfire, so I used an outdoor campfire at the cabin and no indoor heat in the slice. A period cabin would have a stove; add a stove later if you want.
2. Approve the three Day 3 ration options and the "by work" option.
3. Approve the optional distant crack and the window-reflection final shot.
4. Approve the Day 2 death rule (can die; restart from Day 2 dawn).
5. Approve the optional gold beat on Day 1 (one quiet moment).
