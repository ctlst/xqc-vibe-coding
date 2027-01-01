# How xQc prompts while vibe coding

Original research notes and a practical adaptation of the Dec 9–31, 2026 streams. [PROMPTS](PROMPTS.md) is the paste-ready version; [SKILL](SKILL.md) is the reusable agent workflow. The examples below cite replay timestamps, not the streamer's hidden system prompts or files.

## What to copy

**Say what you’re building, say what you’re not building, and test one concrete thing.** The pace and language are informal, but the most useful requests constrain the job precisely: an extraction-shooter city, *map only*; a labeled screenshot, *layout and scale only*; a two-player test, *each player must be able to use their own plot*. This is more repeatable than an unrestricted “build the game” request.[5][6]

1. **Pitch with references, then narrow the pass.** At [00:25:37](https://www.youtube.com/watch?v=tYfRXRhD23I&t=1537s), xQc describes an extraction shooter in a lively city, then asks only for the map. The next beats rule out loot and elaborate locations in favor of terrain, roads, bridges, and a few indicative buildings. In your prompt, name which property the reference conveys and explicitly defer features that don't help you test the current slice.[5]
2. **Describe the loop out loud, in order.** At [01:08:45](https://www.youtube.com/watch?v=atwowo-Nebg&t=4125s), the plant-defense prototype goes from garage storage to planting income and defense plants, to collecting money and buying upgrades. He initially sets the tutorial aside. He later expands the same pass to waves and balancing; take the ordered verbs, not the scope creep.[6]
3. **Turn pictures into constraints.** At [01:18:24](https://www.youtube.com/watch?v=atwowo-Nebg&t=4704s), a proposed screenshot labels grass, the waterline, the center play area, and home plots. He asks for basic land geometry first rather than interactions and decoration. At [01:20:17](https://www.youtube.com/watch?v=atwowo-Nebg&t=4817s), he adjusts plot count and then asks for a substantially larger center. For your own screenshot prompt, label every color or annotation, specify how it should be traversed, and say what must remain unchanged.[6]
4. **Re-prompt from the actual test.** At [01:34:21](https://www.youtube.com/watch?v=atwowo-Nebg&t=5661s), he reports confusion about which house is active during playtest and asks for the spawn house to be the playable one. By [01:36:29](https://www.youtube.com/watch?v=atwowo-Nebg&t=5789s), the request is a team test: all houses should be usable, and the second player should be able to play from their own spawn. That is a concrete acceptance check, not proof the fix landed.[6]
5. **Give a correction and preserve what works.** In the full Dec 10 Kick recording at [05:21:00](https://www.youtube.com/watch?v=DZVgSbvWzcA&t=19260s), he reacts to the layout and wants longer stretches and a road in place of the center runway. He likes the sides and explains why the middle matters: the player drives there, collects crates, and loads the car. In your prompt, explicitly pair “keep” with “change” and tell the agent the gameplay reason.[13]
6. **Treat parallel work as optional.** In the Dec 9 full replay, at [04:30:57](https://www.twitch.tv/videos/2954257006?t=4h30m57s) and [04:31:46](https://www.twitch.tv/videos/2954257006?t=4h31m46s), xQc describes a dependency on island sizing and asks one worker not to take the editor playtest while the forest team is using it. At [06:48:37](https://www.twitch.tv/videos/2954257006?t=6h48m37s), he describes using multiple test instances to avoid waiting on one editor. These are reported workflow choices, not proof of what ran. Give workers non-overlapping tasks, assign one integrator, and use one owner for shared editor state or separate confirmed test sandboxes.[16]
7. **Know when to cut back.** After calling one asset pass overbuilt at [01:17:49](https://www.youtube.com/watch?v=atwowo-Nebg&t=4669s), he pulls the brief back to a simple layout with fewer unwanted extras. Treat the big expenditure remarks as stream commentary, not verified billing. Tell the agent precisely which additions to remove, preserve user edits, and stop after the smallest useful build.[6]

8. **Define shorthand when switching tools.** At [00:10.180–00:26.080](https://x.com/alexmichael/status/2131635631868825607), xQc describes what “swarm” means in his existing assistant workflow. At 00:26.080–00:32.420 he asks the new assistant to do the same and explicitly equates “swarm it” with using subagents. At 00:38.840–00:42.980 he restates the trigger and asks if it understood. The clip shows a verbal handoff, not that workers launched or that the rule persisted. When porting a trigger, define it in the destination's terms, state when not to use it, and verify one real run before relying on it. See [transcript](Transcripts/X-2131635631868825607.md) for the separate audio and screen notes.[20]

9. **Cap test instances separately from workers.** At [01:36:09](https://www.youtube.com/watch?v=yLdvRbVcCLs&t=5769s) on the Dec 11 Kick mirror, xQc says too many game instances are running. He still wants the swarm, but asks to use the existing instances, cut a few, and accept a slower run. This is a spoken correction, not a verified process count. In your prompt, set separate caps for coding workers and live test clients; serialize editor tests if the machine reaches its limit.[21]

10. **Use one place to dispatch work; keep dependencies serial.** At [02:10:43](https://www.twitch.tv/videos/2957890644?t=2h10m43s), the apparent streamer describes issuing requests in one main chat and having it distribute tasks. Later, at [05:04:16](https://www.twitch.tv/videos/2957890644?t=5h4m16s), a participant notes that using more workers does not necessarily make the work faster, and the discussion turns to tasks that must run one at a time. The [Gaming edit at 03:06:01](https://www.youtube.com/watch?v=9Ua34HrWjXc&t=11161s) carries the latter exchange. Use one coordinator to decide which tasks can run independently and which must wait, then report actual dispatch and verification in that same conversation.[22][24]

11. **Specify the complete control cycle, including the reset.** At [01:37:35–01:38:34](https://www.twitch.tv/videos/2959784436?t=1h37m35s), the apparent streamer rejects the feeding UI, asks for a central view with per-character status, then describes the food and water buttons cycling from nothing to half to full and back to nothing. The [Gaming edit at 00:10:50](https://www.youtube.com/watch?v=TX7pBc03TPs&t=650s) corroborates the click sequence. Write the states and expected result after each click, then test the wraparound separately from the notebook-page styling; the speech does not verify either implementation.[25][26]

12. **Give a reference-driven review loop a stopping rule.** On the Dec 16 mirror at [02:53:41](https://www.youtube.com/watch?v=E40rOUkFAEs&t=10421s), the apparent streamer asks for repeated self-audits with fresh agents until the result looks as good as the reference in style. This is a spoken request, not evidence that the audits ran or the result improved.[28] In your own prompt, name the visual traits to match, compare the same view before and after, and stop after an agreed number of passes or when the checks pass. Keep any final release a separate decision.

13. **State what would make you keep, revise, or discard a pass.** At [04:18:16](https://www.twitch.tv/videos/2961588394?t=4h18m16s), the machine transcript has the apparent streamer ask for a “super swarm” and then say “make no mistakes.” In the follow-up at [04:18:39](https://www.twitch.tv/videos/2961588394?t=4h18m39s), he describes discarding a result that overshoots the reference or modifying one that captures the gist. The follow-up gives a decision rule that the swarm request alone does not. As an adaptation, name the reference trait, inspect one representative result, and decide whether to keep it, revise it, or discard the proposal before widening the work. The audio does not verify any worker count or completed run.[29]

14. **Ask for alternatives you can compare, not just more workers.** At [04:26:27–04:27:26 on Dec 19](https://www.twitch.tv/videos/2963322763?t=4h26m27s), the machine transcript has the apparent streamer keep earlier material techniques while asking for a pixel/voxel look and three different prototype builds. Later, he describes a small visual prototype as a reason to keep working on the game before settling the gameplay ([06:04:03–06:04:15](https://www.twitch.tv/videos/2963322763?t=6h4m3s)). Those are spoken intentions, not proof of dispatch or delivered builds.[30] As an adaptation, hold one scene, camera, and interaction constant, vary a named design choice, and review the candidates before merging anything.

15. **Track concurrent jobs by evidence, not by “cook mode.”** At [01:55:20 on Twitch](https://www.twitch.tv/videos/2965387318?t=1h55m20s), the apparent streamer asks to “swarm it” while describing a vibrant visual result. At [02:00:38](https://www.twitch.tv/videos/2965387318?t=2h0m38s), he says four things are in “full cook mode” and discusses starting another task with Codex. The [Kick mirror captions](https://www.youtube.com/watch?v=xLvPgVLUszY&t=7236s) corroborate the “full cook mode” phrase on a separate clock. Neither source proves which jobs started, how many workers were dispatched, or what finished.[34][36] As an adaptation, list each active job by deliverable and mark it requested, started, or verified; open another only if it has an independent scope.

16. **Lower concurrency when the work competes for the same machine.** At [04:04:14–04:04:44 on Dec 22](https://www.twitch.tv/videos/2966164392?t=4h4m14s), the apparent streamer says he stopped the mouse game because it was too demanding while he was doing other things, then asks to resume with only one or two agents at a time. The [Gaming edit at 02:29:40](https://www.youtube.com/watch?v=WkorNij7MKw&t=8980s) corroborates the exchange; the usage figures are spoken estimates, not measured telemetry, and the new cap is a request, not verified dispatch.[37][38] As an adaptation, if the editor or test client starts struggling, pause new jobs and let existing work drain before resuming at a lower limit.

17. **Name what the player starts without.** At [10:12:04–10:12:51 on Dec 24](https://www.twitch.tv/videos/2967923651?t=10h12m4s), the apparent streamer asks to remove the starting flashlight, sell it at the vending machine, and keep the vent route dark and awkward to navigate. The [Gaming edit](https://www.youtube.com/watch?v=GDSMbldhdA0&t=15932s) corroborates the exchange on its own clock. The later “swarm it” does not verify dispatch or a working build.[39][42] As an adaptation, test the same route twice: from a fresh start without the item, then after acquiring and equipping it. Distinguish an inconvenient route from a hard gate; the request describes discouraging traversal, not making entry impossible.

18. **Test the input timing, not just the animation.** At [04:58:03–04:59:15 on the Dec 26 Twitch mirror](https://www.youtube.com/watch?v=TlhcBWzXBFk&t=17883s), the apparent streamer describes steering combinations, asks for a slightly bigger jump arc, and says holding jump should not give the maximum jump. The request ends with “swarm it”; the captions establish a requested behavior, not a working implementation or parallel dispatch.[48] As an adaptation, compare an early press, a well-timed press, and a held press from the same starting state, and check the resulting jump heights.

19. **Make generated alternatives individually reviewable.** At [06:21:52–06:22:20 on Dec 27](https://www.twitch.tv/videos/2970555268?t=6h21m52s), the apparent streamer asks for an audio catalog he can click through one sound at a time and objects to reviewing them as one combined file. The machine transcript gives inconsistent counts; the usable constraint is individual audition, not a specific asset count.[53] As an adaptation, give each option a stable label and a separate preview control. Test that selecting one plays only that option. Don't treat the request as proof that the catalog was built.

20. **Test the view from spawn before expanding the map.** At [01:57:57 on Dec 29](https://www.twitch.tv/videos/2972581237?t=1h57m57s), the apparent streamer objects that the whole map is visible from spawn, then says he is building the town one thing at a time. The [Gaming edit](https://www.youtube.com/watch?v=PO9Vn2GaZ2c&t=832s) corroborates the pacing line on its own clock.[58][59] As an adaptation, compare the same spawn view before and after a single sightline change; defer new districts until that check passes.

21. **Ask a fresh playtester what game they just played.** At [10:22:35 on Dec 29](https://www.twitch.tv/videos/2972581237?t=10h22m35s), the apparent streamer asks for a playtest and an explanation of what the game is about. The [Gaming edit](https://www.youtube.com/watch?v=PO9Vn2GaZ2c&t=17549s) corroborates the question, not a test result.[64][65] As an adaptation, have the tester describe the goal, first useful action, and where they got stuck before giving hints or changing the baseline build.

22. **Separate an agent-side test from a build the player can launch.** At [05:11:13 on Dec 31](https://www.twitch.tv/videos/2974282403?t=5h11m13s), participants discuss whether cloud agents can playtest a game and where the game runs. The [Gaming edit](https://www.youtube.com/watch?v=gT-8Pbhpj9s&t=9730s) captions the same question; it does not establish that a cloud playtest ran.[70][71] Later, at [07:24:11](https://www.twitch.tv/videos/2974282403?t=7h24m11s), the apparent streamer asks how to play and says he wants to try the mechanic and enemy.[72] As an adaptation, state the target device, give the launch steps, and report separately what the agent actually tested and what the player can reproduce.

## Short operational recipe

`Reference → user actions → one slice → keep/change → run the check → next correction.`

Ask for the behavior and one observable outcome, not a particular implementation unless it is a real constraint. If the agent can't run the editor or lacks a second client, require a precise repro instead of a “works” claim. Save publishing, broad grants, dependencies, and paid tool changes for explicit approval. These guardrails are recommendations, not claims that xQc used them.

## What is and isn't covered

- **Dec 9 primary:** [full Twitch replay](https://www.twitch.tv/videos/2954257006) and [full Kick mirror](https://www.youtube.com/watch?v=4Ze0X0S9JfU), both listed at about 9h 15m. The mirrors did not expose English captions.[12][16] The full Twitch audio was processed locally in 38 segments. The exported [transcript](Transcripts/2954257006.md) excludes machine-generated cues wholly inside verified near-silent intervals; it does not reconstruct muted audio. The early map example comes from the xQc Gaming edit.[5][16]
- **Dec 10 primary:** [full Kick mirror](https://www.youtube.com/watch?v=DZVgSbvWzcA) and [full Twitch mirror](https://www.youtube.com/watch?v=mFH5Zwon5JM). Both caption tracks were converted to Markdown. They are simulcasts, not two independent days or twice as much distinct speech. The Twitch cap ends about 78 seconds before the listed runtime; the Kick track reaches the end by its cue metadata.[13][15][17]
- **Coding edits:** The xQc Gaming Dec 9 and Dec 10 cuts and the Dec 11 #5 upload were captioned separately to preserve useful timestamps.[5][6][9]
- Two further edited clips offered English captions but returned rate-limit errors on download; their titles are indexed but not used to infer spoken behavior.[7][8]
- **Dec 11 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2956082200) (`08:34:58`) and its [Kick simulcast mirror on YouTube](https://www.youtube.com/watch?v=yLdvRbVcCLs) (`08:34:41`) are one broadcast. [transcript](Transcripts/2956082200.md) uses the mirror's English automatic captions rather than trying to reconstruct Twitch's mute-labeled audio. The seek times are specific to each replay.[1][18][21]
- **Dec 13 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2957890644) (`11:38:44`). [transcript](Transcripts/2957890644.md) uses locally transcribed Twitch audio and preserves timing and mute labels. The [full YouTube replay](https://www.youtube.com/watch?v=XQNxOS3xkVA) did not offer speech captions at retrieval. The [Gaming edit](https://www.youtube.com/watch?v=9Ua34HrWjXc) is shorter and has its own clock; matching dialogue corroborates selected passages, not the full transcript.[22][23][24]
- **Dec 15 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2959784436) (`11:22:21`). [transcript](Transcripts/2959784436.md) covers the served Twitch audio and marks uncertain repeated text and mute-labeled intervals. The [Gaming cut](https://www.youtube.com/watch?v=TX7pBc03TPs) corroborates selected speech on its separate clock; it is not a second broadcast or a substitute for the replay.[25][26]
- **Dec 16 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2960869986) (`08:13:09`). [transcript](Transcripts/2960869986.md) uses the [full Twitch mirror's English automatic captions](https://www.youtube.com/watch?v=E40rOUkFAEs) on the mirror clock. The transcript marks a caption gap and does not reconstruct missing speech.[27][28]
- **Dec 17 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2961588394) (`10:12:18`). [transcript](Transcripts/2961588394.md) uses the original Twitch audio, marks mute-labeled stretches and uncertain repeated output, and does not reconstruct missing speech.[29]
- **Dec 19 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2963322763) (`10:40:05`). [transcript](Transcripts/2963322763.md) uses the original Twitch audio and marks mute-labeled intervals and uncertain repeated output.[30] The full [Twitch mirror](https://www.youtube.com/watch?v=z8Dca4WW97s) and [Kick mirror](https://www.youtube.com/watch?v=ZF-fzZ_MNrM) are the same broadcast, and neither advertised speech captions at review.[32][33] The [shorter xQc Gaming cut](https://www.youtube.com/watch?v=ZH6XdXoZdec) has its own clock and was not used to fill any replay gaps.[31]
- **Dec 21 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2965387318) (`04:58:47`). [transcript](Transcripts/2965387318.md) covers the served Twitch audio clock and marks mute-labeled intervals and uncertain output.[34] The [matching Twitch reupload](https://www.youtube.com/watch?v=nqGyxkYs6lM) offered no English speech captions during review. The [Kick reupload](https://www.youtube.com/watch?v=xLvPgVLUszY) is 84 seconds shorter than Twitch; its English automatic captions corroborate selected phrases but were not spliced into the Twitch transcript.[35][36]
- **Dec 22 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2966164392) (`10:41:21`). [transcript](Transcripts/2966164392.md) covers the served Twitch audio clock and marks mute-labeled stretches, long cue gaps, and uncertain output.[37] The [shorter Gaming edit](https://www.youtube.com/watch?v=WkorNij7MKw) corroborates one exchange on its own clock, not the entire replay.[38]
- **Dec 24 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2967923651) (`10:26:46`). [transcript](Transcripts/2967923651.md) covers the served Twitch audio clock and marks mute-labeled stretches, long cue gaps, and uncertain output.[39] Neither full YouTube mirror advertised speech captions at review.[40][41] The shorter Gaming edit corroborates selected lines only; no captions were spliced in.[42]
- **Dec 26 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2969723826) (`09:05:45`). [transcript](Transcripts/2969723826.md) uses the [full Twitch mirror’s English automatic captions](https://www.youtube.com/watch?v=TlhcBWzXBFk) on the mirror clock. The final cue ends 83 seconds before the replay boundary. The shorter [Kick mirror](https://www.youtube.com/watch?v=G3O0k4MILH0) carries nearly identical caption text and is not independent corroboration.[43][44][45]
- **Dec 27 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2970555268) (`10:27:46`). [transcript](Transcripts/2970555268.md) uses the original Twitch audio and marks mute labels, cue gaps, and withheld material.[49] Neither the [full Twitch mirror](https://www.youtube.com/watch?v=swPjc3BJvRo) nor the [full Kick mirror](https://www.youtube.com/watch?v=lk-zb3EYHkw) advertised timed English captions at review.[51][52]
- **Dec 29 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2972581237) (`10:48:32`). [transcript](Transcripts/2972581237.md) covers all served Twitch audio slices and marks mute labels, cue gaps, and withheld material. Neither full YouTube mirror advertised speech captions.[55][56][57] The Gaming edit corroborates selected lines on a separate clock; no captions were spliced in.[59][65]
- **Dec 31 primary:** [completed Twitch replay](https://www.twitch.tv/videos/2974282403) (`10:07:22`). [transcript](Transcripts/2974282403.md) covers the served Twitch audio and marks mute labels, long cue gaps, and withheld text.[66] Kick carried the same completed broadcast; the shorter xQc Gaming edit corroborates selected lines on its own clock. Neither is a second broadcast, and no Gaming captions were spliced into the transcript.[1][67]
- Machine transcripts can mistranscribe names and numbers, conflate chat/TTS and the streamer, or omit speech. Silent actions, typed-but-unspoken prompts, screen contents, hidden tool settings, and private skill files are not recovered. The workflow files are original adaptations.

## Sources

[1] https://kick.com/api/v2/channels/xqc/videos
[5] https://www.youtube.com/watch?v=tYfRXRhD23I
[6] https://www.youtube.com/watch?v=atwowo-Nebg
[7] https://www.youtube.com/watch?v=8xag9P9CjBQ
[8] https://www.youtube.com/watch?v=hchAxhGURCY
[9] https://www.youtube.com/watch?v=fPypzNCJI0Y
[12] https://www.youtube.com/watch?v=4Ze0X0S9JfU
[13] https://www.youtube.com/watch?v=DZVgSbvWzcA
[15] https://www.youtube.com/watch?v=mFH5Zwon5JM
[16] https://www.twitch.tv/videos/2954257006
[17] https://www.twitch.tv/videos/2955176565
[18] https://www.twitch.tv/videos/2956082200
[20] https://x.com/alexmichael/status/2131635631868825607
[21] https://www.youtube.com/watch?v=yLdvRbVcCLs
[22] https://www.twitch.tv/videos/2957890644
[23] https://www.youtube.com/watch?v=XQNxOS3xkVA
[24] https://www.youtube.com/watch?v=9Ua34HrWjXc
[25] https://www.twitch.tv/videos/2959784436
[26] https://www.youtube.com/watch?v=TX7pBc03TPs
[27] https://www.twitch.tv/videos/2960869986
[28] https://www.youtube.com/watch?v=E40rOUkFAEs
[29] https://www.twitch.tv/videos/2961588394
[30] https://www.twitch.tv/videos/2963322763
[31] https://www.youtube.com/watch?v=ZH6XdXoZdec
[32] https://www.youtube.com/watch?v=z8Dca4WW97s
[33] https://www.youtube.com/watch?v=ZF-fzZ_MNrM
[34] https://www.twitch.tv/videos/2965387318
[35] https://www.youtube.com/watch?v=nqGyxkYs6lM
[36] https://www.youtube.com/watch?v=xLvPgVLUszY
[37] https://www.twitch.tv/videos/2966164392
[38] https://www.youtube.com/watch?v=WkorNij7MKw
[39] https://www.twitch.tv/videos/2967923651
[40] https://www.youtube.com/watch?v=Wi7ohVGF1eE
[41] https://www.youtube.com/watch?v=QZ_0DTrtIBw
[42] https://www.youtube.com/watch?v=GDSMbldhdA0
[43] https://www.twitch.tv/videos/2969723826
[44] https://www.youtube.com/watch?v=TlhcBWzXBFk
[45] https://www.youtube.com/watch?v=G3O0k4MILH0
[48] https://www.youtube.com/watch?v=TlhcBWzXBFk&t=17883s
[49] https://www.twitch.tv/videos/2970555268
[51] https://www.youtube.com/watch?v=swPjc3BJvRo
[52] https://www.youtube.com/watch?v=lk-zb3EYHkw
[53] https://www.twitch.tv/videos/2970555268?t=6h21m52s
[55] https://www.twitch.tv/videos/2972581237
[56] https://www.youtube.com/watch?v=yiHar3Kg62E
[57] https://www.youtube.com/watch?v=AMZeCSBy-DM
[58] https://www.twitch.tv/videos/2972581237?t=1h57m57s
[59] https://www.youtube.com/watch?v=PO9Vn2GaZ2c&t=832s
[64] https://www.twitch.tv/videos/2972581237?t=10h22m35s
[65] https://www.youtube.com/watch?v=PO9Vn2GaZ2c&t=17549s
[66] https://www.twitch.tv/videos/2974282403
[67] https://www.youtube.com/watch?v=gT-8Pbhpj9s
[70] https://www.twitch.tv/videos/2974282403?t=5h11m13s
[71] https://www.youtube.com/watch?v=gT-8Pbhpj9s&t=9730s
[72] https://www.twitch.tv/videos/2974282403?t=7h24m11s
