# xQc-inspired vibe-coding prompts

These are original, reusable prompts adapted from the working patterns in [PLAYBOOK](PLAYBOOK.md). They are not recovered private prompts or exact quotations. Use them with your own assets and goals.

## 1. Start a vertical slice

```text
Okay, here's the game: [one sentence]. Think [reference] for [specific feel], not a clone. The player starts at [state], does [action], gets [result], then uses that result to [next action].

But for this pass, lock in on [one slice]. Leave [out-of-scope systems] alone. Placeholder assets are fine. I should be able to [three observable steps] and see [specific result].

Inspect what's already there. Then build the smallest working version and run that exact flow. Tell me what you changed and what you actually confirmed. If you can't run it, give me the precise repro steps and say it's untested.
```

## 2. Block out a map from a screenshot

```text
Look at the sketch we're working from. [Color A] means [zone]; [color B] means [zone]; [marker] is [spawn/entrance]. [Route] connects [A] to [B]. First get the scale, landmarks, and traversal right. Keep [specific existing routes/spawn] intact. No decorative assets, quests, or economy yet.

I should be able to spawn at [start], reach [destination] in about [time], and tell where to go with no UI. Test that in the editor and note the actual travel time. Stop after the blockout.
```

## 3. Turn a playtest complaint into a fix

```text
Hold up. In [mode], I spawn at [location] and do [steps]. It currently [actual result]. I want [expected result]. Treat [what should stay the same] as fixed. No new features in this pass.

Reproduce it, fix the smallest thing that explains it, and run the same test again. If this involves two players, verify it with two clients and report what each client sees. Include files changed and any untested cases.
```

For a cycling control, give the full sequence: “Start at [empty]. The first click shows [half], the second [full], the third [empty] again. Verify the displayed and stored state after each click. Check the visual restyle separately.”

## 4. Dial back an overbuilt pass

```text
It went too far. Keep [specific behavior or component]. Revert or disable only the unwanted additions from the last pass: [list]. Don't touch unrelated edits. Give me the plain version of [slice] first so we can judge [scale/feel/loop] without the extras. Then stop and show what still works.
```

## 5. Split a bigger build without stepping on changes

```text
You're coordinating this pass. Lock the shared interface first: [inputs, outputs, shared paths]. Give [task A] and [task B] to separate workers only if their edit boundaries don't overlap. [Integrator] owns shared files. Work toward [playable acceptance check], not a bundle of disconnected features. If the tasks can't be separated cleanly, do them serially. Don't publish, spend money, install new dependencies, or broaden permissions unless I specifically approve it. Bring me the combined test result and stop.

Keep coding workers and running game instances under separate caps: [worker limit] and [test-client limit]. Reuse idle test clients. If the machine hits the limit, run editor checks in sequence; don't spin up more instances just because I said swarm.
```

For a reference-driven polish pass: “Compare [specific traits] in [same view or fixture] before and after. Give a reviewer those checks, not the instruction to keep iterating until it looks good. Stop when they pass or after [pass limit], whichever comes first. Show what improved and what still differs; don't publish.”

For a prototype comparison: “Make [number] distinct alternatives for [one design choice]. Keep [same scene, camera, and interaction] fixed. Give each alternative an isolated edit scope. Show the result of the same check for each and tell me the trade-offs. If they share an editor, test them serially. Don't merge any variant until I pick one.” This is an adaptation of the Dec 19 comparison idea, not a recovered prompt.

For an audio comparison: “Put the candidate sounds in a review catalog with one labeled play control per sound. Let me switch from [option A] to [option B] without playing both. Verify that each control selects the matching sound. Keep the candidates unmerged until I choose.” This is an adaptation of the [Dec 27 catalog request](https://www.twitch.tv/videos/2970555268?t=6h21m52s), not a quotation.

For a first-run playtest: “Use the current build as-is. Start from a fresh save with no hints. Tell me what you think the goal is, what you tried first, and where you stopped making progress. Don't edit the build during the test; propose one fix afterward.” This adapts the [Dec 29 playtest question](https://www.twitch.tv/videos/2972581237?t=10h22m35s); the fresh save and no-edit rule are additions.

For a playable handoff: “Give me the launch steps for the target device and one way to encounter the new mechanic. Tell me what you actually tested, where you ran it, and what I still need to verify.” This is an adaptation of the [Dec 31 request to try the mechanic](https://www.twitch.tv/videos/2974282403?t=7h24m11s), not a transcript of a prompt.

## 6. Port a shorthand command to another coding assistant

Adapted from the verbal handoff in [transcript](Transcripts/X-2131635631868825607.md), not a recovered prompt.

```text
When I say “swarm this,” I mean: split this task into independent pieces and delegate only the pieces that can be worked on and checked separately. First tell me the pieces, who owns each, and who integrates them. Keep one conversation as the place I issue tasks and get results; workers return their results to the integrator. If delegation is unavailable or the tasks share an editor or files, say so and work serially. “Zerg it” does not multiply worker or test limits; keep the existing approval and spending limits. Acknowledge the rule now; don’t start work until I give you a task. On the first real run, report which workers actually ran and what the combined check verified.
```

For an item-dependent route: “Start a fresh run without [item]. Try [route] and verify [what should be harder or unavailable]. Get [item] through [normal acquisition path], equip it, then repeat the same route and verify [observable difference]. Don't turn a soft incentive into a hard lock unless I asked for one.” This is an adaptation of the [Dec 24 flashlight-and-vents brief](https://www.twitch.tv/videos/2967923651?t=10h12m4s), not a quotation.

## 7. Keep the xQc-isms

See the [glossary](XQC-ISMS.md) for sourced phrases and an original mock-firing prompt.

## Short follow-up formula

> I did **[steps]**. It did **[actual]**. I wanted **[expected]**. Keep **[invariant]**. Fix only **[slice]**. Show **[proof]**.
