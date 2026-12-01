# 04: HORROR MECHANICS: *The Far Light*
Builds on [01_GameConcept.md](01_GameConcept.md), [02_CoreLoop.md](02_CoreLoop.md), [03_Characters.md](03_Characters.md). Approved docs are unchanged.
**Legend:** **[C]** = Confirmed (from brief/approved docs). **[S]** = Suggestion. **[P]** = Prototype scope. **[FLAG]** = Needs author decision.

## Flags
1. **[FLAG] Creature direction vs. approved docs.** Doc 01 says "unreliable perception without monsters" and "the truth stays human." The new direction allows the red light to be *one possible* creature. **Resolution used here [S]:** the creature is only ever one unconfirmed reading among several (person, signal, environment, exhaustion). It is never seen, named or designed, so it is not a "generic monster." This doc supersedes doc 01 only on that point; doc 01 is not edited. Please confirm.
2. **[FLAG] Cultural rule still applies [C].** The creature reading must never be linked to the wendigo or any Indigenous belief, and no character may call it that as an explanation the game endorses (see doc 03 locked rules).
3. **[FLAG] Fairness vs. "never explained."** Every event must be fair to the player (clear rules, no unavoidable death), even though its meaning stays open.

## 1. Horror Direction [C]
Sources of fear: isolation, darkness/limited visibility, starvation and exhaustion, distrust among the four, uncertainty about outside, fear of hurting others, the red light. Atmosphere and suspense over jumpscares. **No jumpscares as a core tool; silence and anticipation matter.**

## 2. The Red Light
**Rule [C]: its identity is never confirmed, and no creature is ever shown.**

**Readings the player may hold [C]:** unknown creature / a person with a lantern / distant signal / trick of environment or exhaustion / something else.

**Behaviours [C]:** appears between distant trees; vanishes when the player looks away; sometimes closer than before; occasionally somewhere it shouldn't be; causes disagreements; accompanied by occasional unexplained sounds; grows more threatening over the story.

**[S] Design rules to keep it ambiguous:**
- **Every behaviour must support at least two readings.** Example: it vanishes when you look away (creature hides / lantern covered / your eyes fatigued).
- **Never act on the player directly.** No chase, no attack, no damage. Threat is implied by proximity and what people do.
- **Evidence is partial and contradictory.** Tracks that could be anyone's, a snapped branch, a cold spot; no tracks at other times.
- **Witness splits.** Each sighting, characters disagree about color, distance, number, movement. Never show one "correct" version.
- **Color and shape:** a dim, steady, slightly warm red point; no flicker pattern that suggests a fire or lantern too clearly. Sometimes slightly bigger, sometimes two points (only in late game, only briefly).
- **Distance only, never detail.** It is always at the edge of lantern range, behind trees or in fog.
- **Anchored to real 1907 explanations** (lantern with red cloth, fire embers, snow-glare, sun-dog/ice halo at dusk) so it is plausible, but none is ever proven.

## 3. Darkness & Lantern
**[C]** Lantern oil is hidden from the HUD. Brightness communicates remaining oil. Exploration should be uncomfortable but fair.

| Element | Design [S] |
|---|---|
| **Brightness** | Flame size/radius drops in steps (full, steady, dim, guttering) as oil runs down. Four readable states. **[P]** |
| **Visibility radius** | ~full radius at start; ~40% at "guttering." Never goes to total black while the player can see the cabin light. **[P]** |
| **Warning** | Flame sputter audio + a character line when low ("That lantern's going."). Oil never runs out without a clear warning. |
| **Fairness** | The cabin window glow is always visible from the clearing. A lit path/campfire marker near the cabin. If oil hits zero, the player can walk back toward the cabin sound/light, not a death. |
| **Silhouettes** | Tree shapes and the cabin silhouette are always readable against the sky; unknown shapes appear only at the edge of the radius. |
| **Sound beyond sight** | Snow crunch, branch cracks and distant calls with directional audio but no visuals; occasionally a sound with no source. **[P]** |
| **Uncertainty** | Darkness hides detail, never the way home. Ambiguity comes from *what* is out there, not *where* the player is. |
| **Tradeoff** | Bright light is safer for navigation but burns oil; dim light saves oil but makes sightings and sounds more uncertain. |

## 4. Character Psychology (no new HUD bars) [C]
Paranoia, distrust, fear, fatigue and changing relationships appear only through dialogue, body language, behaviour, environment and how characters interact.

| State | Dialogue | Body language / behaviour | Environment / interaction |
|---|---|---|---|
| **Paranoia** | Short, guarded answers; repeated questions ("Where were you?") | Glances at doors/windows; sits facing exits | Doors latched; belongings moved/hoarded |
| **Distrust** | Talking over each other; blame in jokes | Turns away, sits apart, avoids shared tasks | Separate food portions, locked-away items |
| **Fear** | Whispers, silence after a noise | Frozen mid-task, shallow breathing | Fire kept bigger, lantern never put out |
| **Fatigue** | Slurred or trailing sentences | Slow movement, head drops, stumbling | Tasks left undone, mistakes |
| **Changing relationships** | Names/tone shift (first name vs. surname/nickname) | Who stands/sits near whom | Who shares tools, who works alone |

Character-specific hooks (from doc 03 [C]): Loonie fidgets with his coins and looks to Burn; Mikey takes charge and eats/acts first; DJ takes visible risks and checks who's watching; the relationship between Burn and each of them is shaped by the player's choices.
**[S]** Implementation: a hidden state per NPC (fear, trust-in-Burn, suspicion) selects from animation/dialogue sets. No numbers shown.

## 5. Environmental Horror
**Grounded events [S]**, each with a plausible explanation, though not always shown:
| Event | Plausible explanation(s) |
|---|---|
| Footsteps outside the cabin | Snow settling, an animal, another person, a character who went out |
| Unexplained knocks | Frost contracting wood, a loose shutter, wind, someone |
| Objects out of place | A tired character moved it, or someone is hiding something |
| Distant lights | Lantern, signal, snow-glare, the red light |
| Sounds from the forest | Animals, trees cracking in cold, a person, nothing |
| Disagreement about what was seen | Fatigue, hunger, lying, fear |

**Rule [C]:** Some events stay unexplained. **[S]** Roughly 70% get a plausible answer eventually; ~30% never do, and the unexplained ones should cluster around the red light.

## 6. Player Interaction
| Action | Design [S] |
|---|---|
| **Search the cabin** | Hold-to-search interaction at spots (shelves, floorboards, bunks). Finds food, oil, notes, signs of the post's past, or evidence of someone's secret. Takes time (costs daylight/warmth). |
| **Investigate sounds** | Player can walk to a sound's direction: reveals a plausible cause (or nothing). Costs cold, fatigue, lantern oil. |
| **Leave the cabin** | Always a choice, never forced. Risk: cold, oil, fatigue, and being away while the others talk. Reward: information, supplies, sightings. |
| **Manage the lantern** | Light/shutter/turn down. Burn bright to see, dim to save oil. No refill mid-trip. |
| **Trust others** | Choose to tell someone what you saw, back or contradict their account, share/hide a finding. Effects are shown in their behaviour. Burn's hidden gold [C] is a trust risk if discovered. |
| **Respond to sightings** | Options: watch, tell the group, ignore, go toward, signal back, put out the lantern. Each is a real choice with different consequences, and none reveals the truth. |

## 7. Progression
| Phase | Red light | Environment | Characters |
|---|---|---|---|
| **Early: Unease** | Rare, far, brief | One odd sound, one misplaced object | Dismiss concerns, make light of it |
| **Middle: Dread** | Closer, sometimes in a new direction | Footsteps, knocks, unexplained events | Disagree about what they saw; trust starts to crack |
| **Late: Psychological pressure** | In places it shouldn't be (e.g., near the woodpile line, behind the cabin, at the ice) | Events harder to explain | Suspicious, frightened; morally hard survival choices; player doubts what is real |

**Pacing [S]:** Long quiet stretches between events. At most one major event per in-game day. Silence before and after every sighting.

## 8. Endings and the Red Light [C]
The light stays unexplained in every ending.
- **Successful escape:** They leave the region; aftermath sequence; the light appears once more, suggesting it followed them or is simply a distant light; ends unexplained.
- **Failed escape:** The light is much closer than ever; characters notice it; total silence; cut to black; their fate is never shown.
- Never show a monster attack or creature design.
**[S]** Both endings should reuse the same visual and audio language as earlier sightings, so the final image feels like a recognized moment, not a new reveal.

## 9. Prototype Scope [C]
One cabin; a small snowy forest; basic lantern mechanics; **one** red-light event; a few environmental sounds; basic character reactions. **No** complicated AI, hallucination systems or open world.

**Prototype recommended [S]:**
1. Lantern with four brightness states and a visibility radius. **[P]**
2. Cabin window glow as a safe-return anchor. **[P]**
3. One scripted red-light sighting at the forest edge (appears, vanishes when player looks away, reappears slightly closer). **[P]**
4. Three ambient sounds with directional audio (branch crack, footsteps in snow, a knock). **[P]**
5. Two or three scripted NPC reactions (looks out the window, disagrees about what he saw, goes quiet). **[P]**

**Postpone [S]:**
- NPC autonomous behaviour that changes off-camera (complex AI).
- Peripheral hallucinations/figures at the lantern edge.
- Procedural event system.
- Per-NPC hidden psychology simulation.
- Large map, weather system, multiple endings logic.

## 10. Rules Check [C]
Only 3 HUD bars (Hunger, Cold, Fatigue). Morale, paranoia, trust and lantern oil hidden. No generic monsters. Identity never revealed. Grounded psychological survival horror. 1907 only (lanterns, oil, fire, snow; no modern items). No full dialogue scenes.
