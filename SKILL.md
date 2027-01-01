---
name: xqc-vibe-coding
description: Use when rapid prototyping. Turn rough ideas into tested slices.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [prototyping, prompting, playtesting]
---

# xQc-inspired vibe coding

Turn informal product direction into a small, runnable iteration. Borrow the workflow, not the personality: concrete references, tight scope, firsthand feedback, quick correction. This is an original adaptation, not a leaked or recovered xQc configuration.

## When to use

- The user has a rough vision or screenshot and wants a working prototype instead of a long specification.
- The user says the thing feels wrong and can show what it did.
- A playable demo keeps expanding before anybody has verified the core experience.

Do not substitute this workflow for approval, safety checks, deployment review, or careful work on production data.

## Loop

1. **Pitch the experience in one sentence.** Pull out the outcome, reference and what quality to borrow from it. If ambiguity is reversible, state one assumption and proceed; ask only if guessing could cause rework or a real side effect.
2. **Write the loop as verbs.** “Start at A, do B, get C, use C for D.” On a layout pass, describe landmarks and routes. On a UI pass, describe what someone sees and clicks. On a bug pass, prefer an exact repro.
3. **Choose the smallest playable slice.** List what can change, at least one invariant, what's out of scope, and a visible stop condition. Use placeholders until scale, navigation or the interaction works.
4. **Translate references into constraints.** A sketch becomes named zones, spawn points, routes, dimensions, and a traversal check. A screenshot of a failure becomes mode, steps, actual and expected. A reference game is an example of a quality, not permission to copy its assets.
5. **Inspect, build, and actually run.** Verify the acceptance check against the real editor, app or tests where possible. For multiplayer, test with separate clients and report per-client results. Keep “implemented” distinct from “observed working.” If a tool or environment cannot run the check, report the exact blockage and a reproducible manual check.
6. **Use the result to drive the next prompt.** Name what happened; preserve what works; quantize the change when useful. Revert only scoped changes if a pass overbuilt; preserve user edits. Stop before piling on a second unrelated feature.
7. **Parallelize only disjoint work.** Give workers separate files or interfaces, name one integrator, and verify the combined result. Keep one user-facing conversation for dispatch and reporting. Treat “zerg it” as optional delegation within the same limits, never a literal multiplier. A task with a prerequisite or shared editor stays serial. Prefer one worker when the work is small. Cap concurrent editor or game instances separately from coding workers; reuse known idle clients or serialize tests when resources are constrained. Don't change reasoning budgets, spending, access, or deployment unless asked.

When the editor or test client starts struggling, pause new dispatch, preserve work already in progress, and resume at a lower concurrency limit. Treat a spoken resource estimate as a signal to check, not measured telemetry. The [Dec 22 replay at 04:04:14](https://www.twitch.tv/videos/2966164392?t=4h4m14s) illustrates a request to lower the cap, not a verified worker count.

When comparing prototypes, distinguish alternative count from worker count. Fix the same sample, view, and interaction; vary the design choice named in the brief. Keep candidates separate, test each against the same check, and wait for a selection before merging.

For a control that cycles, specify its initial state, each transition, and the reset or wraparound. Verify the whole cycle separately from its appearance.

When the user must choose among generated sounds, give each candidate a stable label and an individual audition control instead of delivering only a combined playback file. Test that switching candidates plays the selected sound without overlap. Keep the candidates separate until the user chooses.

For a route that depends on a new item or ability, test the same route from the starting state and after the normal acquisition step. Specify whether the change makes the route easier or unlocks it outright. Don't call it a hard gate unless the brief calls for one.

For repeated style audits, specify which reference traits to compare, hold the view or fixture constant, and stop at a pass limit or when the checks pass. A reviewer should report the differences it observed. A review loop does not authorize release.

If a user brings shorthand from another coding assistant (for example, “swarm this”), translate it into a trigger, concrete behavior, and a serial fallback. Treat acknowledgment as confirmation of intent only. On first use, verify actual dispatch and the integrated result; don't assume the same capabilities or persistence across tools. See [transcript](Transcripts/X-2131635631868825607.md) for the spoken handoff that motivated this rule.

For a first-run playtest, keep the current build unchanged during the test. Ask the tester to infer the goal and attempt one useful action before giving hints. Report observed behavior separately from any proposed fix. See the [Dec 29 playtest question](https://www.twitch.tv/videos/2972581237?t=10h22m35s) for the source of this adaptation.

For a playable handoff, identify the target device, give launch steps and one action that exercises the requested mechanic, and separate what you ran from what the player still needs to verify. A remote worker's reply doesn't establish that the build starts on the player's device.

## Optional xQc-style commands

Treat “mega swarm” as a request to consider disjoint parallel work, not as permission to use every worker. Treat “you’re fired” as feedback to stop or re-scope the current pass, not to destroy files or undo unrelated work. Translate “make no mistakes” into an observable check. The [glossary](XQC-ISMS.md) separates the stream’s bits from actionable instructions.

## Prompt skeleton

```text
Here's the idea: [experience and reference]. The loop is [A → B → C → D].
This pass, lock in on [one slice]. Keep [invariants]. Don't build [later work].
Use [sketch/fixture/repro] as the reference. [Observable acceptance condition].
Inspect, make the smallest useful change, run the check, and stop.
Show me what changed, what you actually verified, and what's still missing.
```

## Pitfalls

- “Make it better” without saying which behavior should change.
- Spending the first pass on decoration instead of a walkable blockout or usable loop.
- Sending several workers into the same files or treating their claims as verification.
- Calling build success a playtest, or launching publicly because a local test passed.
- Copying stream banter, costs, or risky permission shortcuts instead of the useful interaction pattern.

## Done when

The user can repeat a short, concrete check, see the intended behavior, and tell what is still unresolved. See `PROMPTS.md` in the research bundle for additional ready-to-use prompts.
