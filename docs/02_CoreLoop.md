# TASK 02: CORE GAMEPLAY LOOP
Builds on [01_GameConcept.md](01_GameConcept.md). Prototype-scope items marked **[P]**.

## Loop Overview (one "Day" = ~8-12 min)
1. **Dawn: Assess** - Check stores, injuries, camp mood via the cabin ledger and people's behavior. **[P]**
2. **Day: Work** - Spend limited daylight on 2-3 tasks outside the cabin. **[P]**
3. **Dusk: Return** - Weather and light fade; getting back late costs warmth and sanity. **[P]**
4. **Night: Camp** - Share food, tend fire, hear conversations, make a decision. The red light may appear. **[P]**
5. **Sleep: Consequences** - Time skip resolves hunger, illness, morale, and what changed while you slept.

Storm days replace "Day: Work" with a lockdown: repair, ration, talk, and watch each other.

## Player Actions
| Action | Cost | Reward / Risk |
|---|---|---|
| Chop/gather firewood **[P]** | Fatigue, daylight | Keeps fire alive; cold if short |
| Check traplines / hunt | Distance, cold, time | Food; risk of injury or late return |
| Fish through ice | Time, patience | Low steady food |
| Repair cabin (chinking, door, roof) | Wood, daylight | Warmth retention |
| Tend fire **[P]** | Wood | Warmth, light, mood |
| Cook/ration food **[P]** | Food | Hunger vs. fairness (see below) |
| Care for sick/injured | Supplies | Prevents decline, builds trust |
| Talk/observe **[P]** | Time | Reveals secrets, shifts trust |

## Survival Meters (the only 3 visible bars: Hunger, Cold, Fatigue; also shown diegetically)
- **Hunger** - slows stamina recovery; severe: weakness, tunnel vision.
- **Cold** - rises when outdoors/low fire; severe: clumsiness, risk of frostbite.
- **Fatigue** - lowers work speed and perception reliability.
All three drain faster in storms and nights, and recover via fire, food, sleep.

## Camp Meters (shared)
- **Morale** (how bearable life is): affected by food, warmth, fairness, hope.
- **Paranoia** (how suspicious the camp is): affected by secrets, hoarding, missing items, the red light, unexplained absences.
- **Trust (per character, hidden):** drives who cooperates, who lies, who leaves.
Low morale + high paranoia = conflicts, theft, refusals, someone going missing.

## Rationing: The Central Decision
Each night, split limited food among four people. Options: equal shares, favor workers, favor the sick, withhold a share. Every option helps someone and lowers someone else's trust. Someone will notice if the numbers don't add up.

## Diegetic Feedback (minimal HUD)
| State | Cue |
|---|---|
| Cold | Shivering, hunched posture, hands tucked, visible breath, frost on collar **[P]** |
| Hunger | Slower walk, slumped shoulders, stomach sounds, hands trembling when working |
| Fatigue | Head drops, stumbles, slower turning, blinking/darkening screen edges |
| Injury | Limp, slower speed, favoring one side **[P]** |
| Light | Lantern fuel visible via flame size; visibility radius shrinks as it dims **[P]** |
| Fire | Flame size and room warmth; cabin breath fades when warm **[P]** |
| Morale/paranoia | NPC posture, conversation tone, seating, who eats alone |
| Resources | Ledger/tally marks, woodpile, shelf, barrel levels |

**HUD: exactly 3 bars** - Hunger, Cold, Fatigue (small, minimal, bottom-left, fade out when stable). Morale, Paranoia, Trust and Lantern oil stay hidden and are read only through the diegetic cues above.

## Light & Darkness Rule
- Lantern oil is a resource; running dry means near-blind navigation.
- Outside the radius, details vanish; sounds and the distant red light become the only information.
- Fire and lantern light attract attention from people, not monsters.

## Escalation Across the Winter
- **Early:** Enough wood and food; tasks feel routine. Red light is a curiosity.
- **Mid:** Supplies shrink, traplines yield less, illness starts, secrets surface.
- **Late:** Every task costs something; rationing creates open conflict; the light becomes part of group arguments.

## Systems Needed (feasibility)
- Day/night + weather timer, 3 needs meters, inventory of ~6 items, fire/warmth zones, 4 NPC state machines (task, mood, trust), a nightly event/decision picker, animation sets for cold/hunger/injury.
- Cut for prototype: hunting, fishing, illness progression, full relationship graph.

## Prototype Loop **[P]**
One day: wake -> chop wood -> return before dusk -> tend fire -> share a meal and make a ration choice -> see the red light. Validates that cold, light, and trust create tension.

## Risks (pushback)
- **Chore fatigue:** keep days short and let every task change a relationship or reveal information.
- **Too many meters:** three personal + two camp meters is the cap.
- **Unfair feeling:** show consequences clearly through behavior so the player learns from their choices.
