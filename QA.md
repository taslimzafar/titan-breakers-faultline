# Titan Breakers — Faultline · Release review

[Play the game](https://taslimzafar.github.io/titan-breakers-faultline/) · [Pilot guide](https://github.com/taslimzafar/titan-breakers-faultline#readme)

**Verdict.** The strongest feature is the hangar. It makes every loadout tangible before a shot is fired. The weakest parts of the previous build were lost inputs and the lack of a reason to play a second match. The update improves both. The biggest remaining risk is performance on devices without a capable GPU.

## Design assessment

These ratings are developer judgments on a ten-point scale. They do not measure player sentiment or retention.

| Category | Original | Updated | Reason |
| --- | ---: | ---: | --- |
| Gameplay | 6 | 8 | A buffered tap now works between frames. Timed shields reward reading an attack. Some boss fights still end quickly under concentrated fire. |
| Visual design and usability | 7 | 8 | The chassis art was already distinctive. Hit values, strike countdowns, pilot tips and a close camera improve feedback. Small touch screens still crowd the HUD. |
| Performance | 4 | 6 | The download and render workload fell substantially. The software renderer was still too slow for comfortable play. Hardware frame pacing needs a separate pass. |
| Creativity | 8 | 8 | Visible repairs and the industrial setting are the signature. The new guard turns incoming fire into a cooling opportunity. Arena layouts still share too much geometry. |
| Engagement | 5 | 7 | Daily contracts, medals and an on-device leaderboard give repeat runs a purpose. The campaign is short, and the long-term progression curve has not been validated with players. |

## Priority fixes

| Priority | Finding | Change and check |
| --- | --- | --- |
| High | A press and release between simulation ticks could vanish. | Buffered combat actions for 150 ms. A Q tap between ticks failed on the original and fired on the update. |
| High | A scripted campaign run failed to finish the first sector within 184 simulated seconds. | Added obstacle routing, invalidated routes after destruction and added off-screen enemy guidance. A later Recruit run finished all three sectors. This does not rule out every possible stall. |
| High | Loading created six preview renders. Reflections duplicated much of the scene. | Packaged compressed portraits and WebP artwork, reduced distant geometry and terrain density, and scheduled reflection and shadow updates. |
| High | Invalid saved chassis and equipment indices could reach the model builder. | Validated each setting and gear slot. Reload checks covered valid data, malformed JSON and out-of-range choices. |
| Medium | The last player death could be omitted from the killer's total. Respawn immunity could overlap an attack. | Credit the kill before resolving the defeat. Firing and ramming end spawn protection. |
| Medium | Wall proximity hid the player model without explaining the camera change. | Added an automatic close view, a HUD cue and a repair camera. Verified camera contraction, recovery and cockpit switching. |
| Medium | An early scripted Colossus kill took 17 seconds with no player deaths. | Added targeted strikes with a countdown, escalating pressure and a dodge window. A later clear took 19 seconds and one life. These are individual runs, not balance averages. |
| Medium | Shooting lacked readable feedback and there was no persistent match record. | Added damage numbers, kill confirmation, streaks, heat cues, local scoring, ranks, seven medals and a UTC daily contract. |

## Before and after

Baseline was the published single-file game from commit `14f79cd`. Both runs used the same seeded offline benchmark in headless Chrome at 1280 × 720, Vesper Keep, High, Red Maw. The renderer was ANGLE with Vulkan SwiftShader on the CPU. Counts include reflection passes. Each view measured nine rendered frames after five warm-up frames with a fixed simulation step. This short sample measures the opening view, not sustained combat. Adaptive resolution was outside the benchmark loop.

| Measurement | Original | Updated |
| --- | ---: | ---: |
| Standalone HTML, bytes | 8,633,143 | 2,977,138 |
| Navigation to fonts and atlas ready | 7.95 s | 3.75 s |
| Free For All median draw calls | 708 | 289 |
| Free For All median triangles | 192,812 | 73,112 |
| Frontline median draw calls | 932 | 385 |
| Frontline median triangles | 222,508 | 87,164 |
| Free For All median frame time | 1,260 ms | 860 ms |
| Frontline median frame time | 1,271 ms | 820 ms |
| Free For All 500 simulation ticks, rendering excluded | 633 ms | 358 ms |
| Frontline 500 simulation ticks, rendering excluded | 559 ms | 443 ms |
| Frontline geometries tracked by Three.js | 490 | 318 |

The file is **65.5% smaller** including the new music. Draw calls fell by **59.2%** in Free For All and **58.7%** in Frontline. Timing values come from one run per build and vary with machine load. Software rendering averaged about 0.8 FPS before and 1.1–1.2 FPS after. A 60 FPS frame budget is 16.7 ms. Neither software run approached it. Geometry counts are not measurements of total memory.

## Test coverage

- **42 arena and mode combinations.** Ran 150 simulation ticks per combination in Chrome, varying chassis and difficulty. The 414 checks covered pilot counts, spawn clearance, pickup and zone locations, finite state, short inputs and camera switching. These were smoke tests, not 42 full matches.
- **End conditions.** Ran unattended simulations through end screens in all seven modes, including a full 150-second Free For All and a four-minute Foundry timeout. Separate state-controlled tests forced overtime, boss phases, subsystem destruction, capture gates, score limits, campaign carryover, victory and restart paths.
- **Scripted pilots.** The final Recruit campaign cleared its sectors in roughly 6, 13 and 24 simulation seconds with 51 hull remaining. Veteran lost in the second sector. A Recruit Foundry pilot took A, B, the core to half health, C and the core to zero in about 29 seconds. Pilots used game inputs and simulation state for navigation and aiming. These runs do not represent human play times.
- **Combat.** Each of 14 attack types dealt positive damage against a controlled target. Checked simultaneous limb damage, repair pickup continuity, normal 4.6-second recovery, arm interlock, three-stage tower destruction, restored line of sight, timed guard and single bonus per day.
- **Interface and saves.** Tested keyboard, pointer lock, fullscreen, pause, settings, restart, return to hangar, touch-button interaction, pilot records, medals, difficulty and contract selection. Inspected desktop, portrait and landscape layouts. Reload checks preserved different heavy weapons per chassis and the local scoreboard.
- **Audio.** Verified that the 40-second MP3 decodes, playback time advances, the level control changes gain and mute pauses the track. Encoded peak was −5.5 dB. No half-second interval fell below −42 dB in the silence check. These measurements do not establish subjective mix quality or a seamless audible loop.

## Remaining release risks

No physical mobile, Safari, Firefox, hardware-GPU, long-session battery or memory-soak testing was performed. No human playtest panel was used. The pilot leaderboard is local and editable through browser storage. It is suitable for personal scores only. Start on Low if graphics are slow. Verify sustained frame times on representative target hardware before advertising 60 FPS.
