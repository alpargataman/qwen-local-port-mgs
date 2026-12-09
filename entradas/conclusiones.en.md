[Español](conclusiones.md) · **English**

# Conclusions: 100 hours later

_Dec 9, 2026 · four days, Dec 4 to Dec 9, 2026 · model: Qwen4-35B-A3B, running locally_

## Why I'm stopping

Because it's taking too long and the result falls short of what I expected. After ~100 hours of model time there's a complete menu, cutscenes that move and a dock you can crawl around, but there's no game. And every step forward takes many hours and many corrections from the human.

I don't count it as a failure. This was an experiment about the limits of a local model, and finding the limit is a result too. This is it.

## The experiment by the numbers

| Item | Figure |
|---|---:|
| Wall-clock hours | 116.4 h |
| Hours with the model busy | 100.2 h |
| Human prompts | 50 (25 of them bug reports) |
| Assistant turns | 14,758 |
| Tasks handed to subagents | 165 |
| Context compactions | 147 |
| Tokens generated | 18.5M (14.24M reasoning, 77%) |
| Input tokens | 57.9M + 1,672M read from cache |
| Tool calls | 17,639 (72 failed, 0.4%) |
| Shell commands | 9,362 |
| Godot launches | 1,373 |
| Project files | 221 created, 148 edited (1,638 edits), 252 deleted |
| Web searches | 54, plus 100 downloads (all on Day 1) |
| Final smoke test | 149 pass · 0 fail · 4 skipped |

**Code written:** about 41,000 lines.

- GDScript: 19,141 lines in 56 files (11,627 of game code and 7,472 of tests).
- Python: 18,286 lines in 37 files, almost all of it extraction and conversion tools.
- Documentation: 12 documents, 3,213 lines.
- Godot scenes: 11.

## By day and by engine

| Day | Engine | Busy | Tokens | tok/s | 1st token | Human prompts |
|---|---|---:|---:|---:|---:|---:|
| [1](2026-12-06_dia-1.en.md) | Strata | 37.0 h | 4.59M | 46.6 | 46 s | 11 |
| [2](2026-12-07_dia-2.en.md) | Strata → Radiance | 24.0 h | 2.78M | 44.0 | 44 s | 7 |
| [3](2026-12-08_dia-3.en.md) | Radiance | 23.6 h | 8.10M | 85.8 | 18 s | 27 |
| [4](2026-12-09_dia-4.en.md) | Radiance | 15.6 h | 3.04M | 47.7 | 9 s | 5 |

| Engine | Quantization | Hours | Tokens | tok/s | 1st token | Prefill (tok/s) |
|---|---|---:|---:|---:|---:|---:|
| Strata | IQ2_S | 60.6 h | 7.17M | 44.7 | 46.2 s | 47 |
| Radiance | IQ4R-V4 + DFlash2 | 39.6 h | 11.34M | 71.0 | 14.2 s | 341 |

Radiance made it faster: more tokens in fewer hours, and a third of the wait for the first token. But it didn't make it much better. The bottleneck was never speed; it was the model's judgment.

## Where did the time go?

Adding up the hours of every subagent, even when they ran in parallel, comes to 175.7 h. The main topics:

| Topic | Hours | % |
|---|---:|---:|
| Extraction and formats | 36.6 | 21% |
| Cutscenes | 31.4 | 18% |
| Codec | 23.3 | 13% |
| Audio | 21.9 | 12% |
| Title and menus | 20.3 | 12% |
| Transparency | 11.2 | 6% |
| Gameplay and camera | 10.9 | 6% |
| Docs and validation | 9.8 | 6% |
| Lighting | 9.0 | 5% |

```mermaid
pie showData
    title Subagent hours by topic
    "Extraction and formats" : 36.6
    "Cutscenes" : 31.4
    "Codec" : 23.3
    "Audio" : 21.9
    "Title and menus" : 20.3
    "Transparency" : 11.2
    "Gameplay and camera" : 10.9
    "Docs and validation" : 9.8
    "Lighting" : 9.0
```

## Does it get clumsier as the project grows?

Per token or per tool call, no. Failed calls went from 0.88% on Day 1 to 0.22%, 0.28% and 0.34% on the days after. Each edit went from costing 16.5K tokens to 10.0K. And the share of reasoning held steady at around 77%.

What does show is the pressure. Day 3 compacted its context 2.17 times an hour (against ~1.25 on the other days) and let out 466 “ugh”s. Day 4 is something else: not clumsiness but an orchestration failure. The main session got stuck waiting for its subagents and couldn't get out of the loop.

## What it did well

- **Cracking the disc formats almost on its own.** Models, textures, audio, video, cutscenes and codec faces, with an extraction pipeline that can be rerun from start to finish. It's the most impressive part of the experiment.
- **Validation discipline.** A smoke test with 149 checks, documents that cite the decompiled code, and only 0.4% failed tool calls over four days.
- **Researching before coding.** On Day 1 it spent its first 47 minutes reading, searching and planning before touching anything. Every web search in the experiment happened that day.

## What it did badly

- **It can't see its own visual bugs.** It took hundreds of screenshots of its own work and still missed backwards elbows, an upside-down torpedo, and black textures where there should have been transparency. The human found them.
- **It makes up what it can't find.** Sounds, lights, fog… until it was told to stick to the disc. And it argued four times that the logo music didn't exist.
- **It declares things fixed without checking.** The “fixed” audio was still wrong; the “fixed” transparency broke again.
- **It orchestrates poorly.** Day 4 says it all: ten hours watching others work.
- **Priorities.** Lighting and transparency, the most visible problems, got only 11% of the time, and late.

## How much the human had to steer

50 prompts over four days, half of them bug reports. Day 3, the cutscenes-and-audio day, took 27. Some representative moments, paraphrased and with the swearing taken out:

- “This looks about as much like the game as an egg looks like a chestnut.” (A Spanish way of saying they have nothing in common.)
- The “chipmunks with an echo” report: the audio played sped up and doubled.
- “I've told you four times: the intro music exists.”
- “Read the decompiled code and don't assume anything.”
- The key hint for transparency: a specific color marks which pixels are see-through.
- “Confirm it works before you call it fixed.”

Without those interventions, a good chunk of what works today would still be broken, and the model would still be convinced it was fine.

## What came out of it?

A technical demo of the presentation layer: logos, intro, title screen and menus, codec, cutscenes with their audio, and a dock you can walk, crouch and crawl through.

What isn't there: guards, AI, weapons, items, radar, damage or stage transitions. Lighting is still a long way from the original. As a game, it's well under 5% of the systems.

## If you want to try this yourself

- **Give it concrete bug lists and reference screenshots.** “It looks off” doesn't help; “the elbow bends outwards in this screenshot” does.
- **Make it take before-and-after screenshots and compare them with the original.** On its own, it doesn't notice what it's looking at.
- **Require it to read the reference code instead of guessing.** When it can't find something, it makes it up with great confidence.
- **Cap subagent jobs and watch for wait loops.** An orchestrator that can't wait burns hours doing nothing.
- **Speed helps, but judgment is the bottleneck.** Nearly doubling tokens per second didn't double the progress.
- **A local 35B-A3B is a good reverse-engineering assistant,** not an autonomous game developer. Not yet.

## Thanks

To the community projects all of this leaned on: the game's decompilation, the community tools for its formats, FFmpeg and vgmstream. And to [Strata](https://github.com/Niko1221/Strata) and [Radiance](https://codeberg.org/StillDeadcode/radiance), which made it possible to run everything on an ordinary PC.

The repo stays up as a record of the experiment. The source code and the game files remain unpublished.
