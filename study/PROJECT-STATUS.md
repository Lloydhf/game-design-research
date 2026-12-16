# One gap, one instruction, two timings

**Design review · 15 December 2026** · [Pilot protocol v0.1](PROTOCOL.md) · [Return to the essay overview](../README.md)

The proposed test asks when to teach a movement. In [DASHER Rush 0.11.4](https://github.com/Lloydhf/Lloydhf/blob/main/projects/dasher/README.md#crystal-run), a keyboard player can press **Q** to Dash. In [Circuit 0.13](https://github.com/Lloydhf/Lloydhf/blob/main/projects/dasher/README.md#spillway), that player may have chosen Glide, Double Jump or Wall Jump instead. An instruction to Dash would be useless for those players, however well it was timed.

The candidate test is a separate, single-player segment inspired by Rush. Give everyone the same Dash, one approach and one marked landing. Remove the ability picker, alternative paths, upgrades, opponents and race rewards. The prototype and both study versions still need to be built.

## What the player would see

Use the same short prompt, **“Press Q to dash forward across the gap.”** This is draft wording for a keyboard build. The study clock starts with the first instruction or movement control, whichever comes first.

| Moment | A · Before movement | B · At the point of use |
| --- | --- | --- |
| Start | Show the prompt, then enable movement. Reading time counts. | Enable movement and start the clock. |
| Safe approach | The path to the gap stays clear. | Show the same prompt once at the marked approach. |
| At the gap | The player chooses when to Dash. | The player chooses when to Dash. |
| After a fall | Count one reset. Keep the clock running. | Use the same reset and clock rules. |
| End | Stop at the target, withdrawal or 300 seconds. | Use the same stopping rule. |

The key risk is **repeated exposure**. If walking back into the approach shows the prompt again, a player who falls three times in B can receive extra teaching. The draft therefore shows the prompt once per session in both conditions. A second risk is the amount of time during which a player can move. Before testing, check that the same display duration and input lock apply wherever the prompt appears.

## Checks before inviting anyone

1. Verify that every route crosses the approach zone and that a normal jump alone cannot bypass the intended move. Confirm that the prompt leaves the gap and target visible.
2. Freeze the wording, display duration, input lock, spawn point, trigger boundary and target in a dated build. Record the commit and any protocol amendment before recruitment.
3. Walk through a fall, re-entry and a finish at exactly 300 seconds. A fall should produce a single failure. Re-entry should not reset the clock or repeat the prompt.
4. Check the [data dictionary](DATA-DICTIONARY.md) against the build. A finish with a hint remains a completed run but does not count as independent success. Keep the assigned condition if a player quits before reaching the prompt.

This is a proposal for a future build. The Rush prototype, automated Circuit runs and synthetic analysis tests supply **no participant observations**. The [study protocol](PROTOCOL.md) remains unchanged.

## Earlier design review · 8 October 2026

The Unity project grew from a movement exercise into two playable prototypes. **Polar Relay** uses magnets and a ball. [**SHIFT — Mass Protocol**](https://github.com/Lloydhf/Lloydhf/blob/main/projects/shift/README.md) uses a robot that switches between light and heavy modes at stations. Version 0.2 adds eight campaign levels, weight-driven lifts, collectible cores, stars, local progress and a separate three-level portfolio tour.

The lift's heavy-down / light-up rule is a possible subject for a future instruction study, but it has not replaced the parkour task in the current protocol. Stars and best times describe game progress; they are not study records or evidence of improved learning.

This creates more material for future game-design questions, but it does not supply evidence for the [existing onboarding pilot](PROTOCOL.md). No real participants have completed that study; the data template remains empty. Game logic tests, automated traversal and developer feedback must not be imported as participant sessions or used to claim improved clarity, completion or retention.

## Before choosing a study build

1. Select one stable segment and target within one game. Comparing SHIFT with DASHER would change much more than instruction timing and would not answer the existing question.
2. Implement both instruction-timing variants with the same text, geometry, controls, mechanism behavior and reset rules.
3. Verify the clock and event definitions against the protocol. SHIFT's in-game elapsed time, mode changes and respawn counters are development feedback; they do not constitute the study's consent, allocation or data-collection system.
4. Record the build commit and any dated protocol amendment before recruitment. A SHIFT-specific mechanism study would require an explicit adaptation, not silently replacing the parkour task.

The next useful output is a stable, instrumented test build and a recorded pilot procedure. There are no empirical results to add to the essay at this time.
