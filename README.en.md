[Español](README.md) · **English**

> **Experiment over** (Dec 9, 2026). After ~100 h of model time, I'm calling it here: read the [conclusions](entradas/conclusiones.en.md).

# A local AI trying to port a PS1 classic to Godot

<p align="center">
  <img src="capturas/dia-1/wtf_01_cuellos-rotos.png" alt="Characters with broken necks in one of the first tests" width="720">
  <br>
  <em>Day 1. The 3D models finally load. The necks, not so much.</em>
</p>

How far can a small language model get, heavily quantized and running on an ordinary PC, if you ask it to port **Metal Gear Solid** (PlayStation, 1998) to Godot? On Day 1 it gave it a go at about 2 bits per weight (yes, two); from Day 2 on it runs at about 4 bits on a faster inference engine. Same model, same GPU. This repo is the diary of that experiment. A local agent reverse-engineers the original formats from my own copy of the game, writes tools to extract them, builds viewers in Godot, runs tests and takes screenshots to see what it broke. It does nearly all of it on its own; the human gives high-level directions and watches. No cloud, no paid APIs, no profit motive: just to see what happens and write it up.

## Final status · Day 4 (Dec 9, 2026)

**Working:**

- Disc extraction and asset conversion: models, textures, audio and video (all local, nothing gets published).
- Debug viewers: stages, the opening in 3D, a model gallery.
- Animated models without deformations (goodbye broken necks and floating head).
- Title screen, difficulty select and a complete main menu (options, briefing, load game, button config).
- Codec with calls.
- Video player and cutscenes with their audio and effects (night vision, infrared, bubbles, breath vapor).
- Textures with transparency.
- The dock, which you can walk, crouch and crawl through, with HUD and ducts.

**Left undone:**

- Lighting, which is still a long way from the original.
- Some audio that still doesn't sound right.
- Everything that would make it a game: guards, AI, weapons, radar and stage transitions.

**Totals after 4 days:** ~100 h of model work · 18.5M tokens generated · 17,639 tool calls · Godot launched 1,373 times · ~41,000 lines of code · smoke test: 149 pass, 0 fail.

More in [Day 4](entradas/2026-12-09_dia-4.en.md), and the full wrap-up in the [conclusions](entradas/conclusiones.en.md).

## The setup

The setup has gone through two stages: Day 1 ran on Strata and, from Day 2 on, it runs on Radiance. The model, the GPU, the agent and Godot stay the same; the inference engine and the quantization change.

### Day 1 · Strata

| | |
|---|---|
| **Model** | Qwen4-35B-A3B (MoE, ~3B active parameters) |
| **Quantization** | Strata's `qwen4-iq2s` pack, IQ2_S (yes, two-and-a-bit bits) |
| **Inference engine** | [Strata](https://github.com/Niko1221/Strata) (open source, MIT), HIP backend (ROCm) |
| **Vision** | The model can also see images through Strata's vision module (mmproj BF16). That's how it reviews its own screenshots: on Day 1 it read 141 PNG files. |
| **Speed** | ~46.6 tok/s per request (Day 1 average) |
| **Hardware** | AMD Radeon RX 9070 XT (16 GB of VRAM) |
| **Agent** | [OpenCode](https://opencode.ai) |
| **Engine** | Godot 4.7 |

<details>
<summary>Strata parameters</summary>

```
strata --pack packs/qwen4-iq2s \
  --native qwen4-trunk40.gguf --native-dense-gguf qwen4-trunk40.gguf \
  --ple-gguf qwen4-trunk40-dense.gguf \
  --mmap-experts --expert-profile expert-profile-40x256.bin --expert-cache auto \
  --prefill 512 --max-context 196608 --kv q4_0 \
  --pool-workers 15 --spec 2 --adapt-every 0 --pcie-frac 0 --vram-reserve-mib 3072
```

Backend `hip`, architecture `qwen4exp`. Vision: `strata-vision` with `mmproj-BF16.gguf`, 8 threads and at most 300 tokens per image description.

- `--pack packs/qwen4-iq2s`: the model's IQ2_S pack.
- `--native`, `--native-dense-gguf`, `--ple-gguf`: the model files. The first two point to the trunk view (the 40 layers); the third points to the file holding the PLE table.
- `--mmap-experts`: the MoE experts are memory-mapped straight from the model files instead of being copied into RAM a second time.
- `--expert-profile` and `--expert-cache auto`: the VRAM holds a cache of experts. The profile ranks which ones get used most, and `auto` sizes the cache to whatever fits on the card.
- `--prefill 512`: the prompt is processed in 512-token chunks.
- `--max-context 196608`: a maximum context of 196,608 tokens.
- `--kv q4_0`: the KV cache (the conversation's memory) quantized to 4 bits. It takes half the memory of the 8-bit one, at some cost in precision on long documents.
- `--pool-workers 15`: 15 CPU threads computing the experts that aren't on the GPU.
- `--spec 2`: speculative decoding with depth 2. Tokens are guessed ahead and the model checks every one of them.
- `--adapt-every 0`: the VRAM expert cache doesn't change as the conversation goes on; it stays fixed.
- `--pcie-frac 0`: experts missing from VRAM are computed by the CPU instead of being copied to the GPU over PCIe.
- `--vram-reserve-mib 3072`: 3 GB of VRAM are kept free before the expert cache is sized.

</details>

### From Day 2 on · Radiance

| | |
|---|---|
| **Model** | The same Qwen4-35B-A3B (MoE, ~3B active parameters) |
| **Quantization** | IQ4R-V4, ~4 bits, with the DFlash2 draft model bundled. Twice the bits of Day 1. |
| **Speculative decoding** | A **DFlash2** draft model bundled in the same file, proposing 3 tokens per step |
| **Inference engine** | [Radiance](https://codeberg.org/StillDeadcode/radiance), an inference server for AMD GPUs written in C++20 and HIP |
| **Vision** | It still sees images; the vision tower is loaded into RAM |
| **Speed** | 71.0 tok/s average over 39.6 h (85.8 on its best day; peaks around 150). With nothing queued, the first token arrives in ~1 s. |
| **Hardware** | AMD Radeon RX 9070 XT (16 GB of VRAM) |
| **Agent** | [OpenCode](https://opencode.ai) |
| **Engine** | Godot 4.7 |

<details>
<summary>Radiance parameters</summary>

```yaml
models:
  qwen4-radiance:
    model: qwen4-35b-a3b-iq4r-v4-df2.rad
    tp: 1
    placement: expert_tiered
    max-model-len: 262144
    max-num-seqs: 1
    kv-cache-dtype: i8
    state-cache-dtype: f32
    checkpoint-dtype: f32
    max-num-batched-tokens: 4096
    reasoning-effort: high
    num-speculative-tokens: 3
    draft-window: fixed
    embedding-placement: ram
    ngram-placement: disk
    host-pool-mib: 16000
    prefix-cache-mib: 8192
    checkpoint-slots: 32
    temp: 1.0
    top-p: 0.95
    top-k: 20
    min-p: 0.0
    vision-tower-placement: ram
memory:
  gpu-headroom-mib: 768
scheduler:
  max-in-flight: 1
```

- `max-model-len: 262144`: a maximum context of 262,144 tokens.
- `kv-cache-dtype: i8`: the KV cache (the conversation's memory) stored as 8-bit integers. It takes half the memory of bf16, the default, with negligible quality loss.
- `placement: expert_tiered` and `host-pool-mib: 16000`: the MoE experts are spread in tiers across VRAM and RAM. The busiest ones move up to the GPU on the fly; the rest wait in a ~16 GB pool of RAM.
- `num-speculative-tokens: 3` and `draft-window: fixed`: the DFlash2 drafter always proposes 3 tokens per step and the model checks them. Only the ones that match what the model would have produced on its own are kept.
- `embedding-placement: ram` and `ngram-placement: disk`: the embedding table lives in RAM, and the n-gram table (the PLE) is read straight from the model file on disk. Neither takes up VRAM.
- `vision-tower-placement: ram`: the vision tower goes to RAM too, leaving more VRAM for the KV cache.
- `prefix-cache-mib: 8192`: up to 8 GB of RAM to keep the start of conversations it has already processed, so it doesn't have to read them again from scratch.
- `max-num-seqs: 1` and `max-in-flight: 1`: one request at a time.
- `temp`, `top-p`, `top-k`, `min-p`: sampling with temperature 1.0, top-p 0.95, top-k 20 and min-p 0.

</details>

### Strata vs Radiance

| Engine | Quantization | Bits | Speculation | Context | KV | tok/s |
|---|---|---:|---|---:|---|---:|
| Strata | IQ2_S | ~2 | Lookup drafter, 2 tokens | 196,608 | q4_0 | ~46.6 (Day 1, measured) |
| Radiance | IQ4R-V4 | ~4 | DFlash2, 3 tokens | 262,144 | int8 | 71.0 average over 39.6 h (85.8 on its best day; peaks around 150) |

The human writes very few prompts (11 in all of Day 1) and the model does the rest: it plans, hands out tasks to its own subagents, writes code, runs commands, launches Godot and reviews its own screenshots.

## Diary

| Day | Date | Model hours | Highlights |
|---|---|---:|---|
| [Day 1](entradas/2026-12-06_dia-1.en.md) | Dec 4 → Dec 6, 2026 | ~37 h | Researches and plans before touching anything, rips the discs, gets stages, videos and the codec into Godot, leaves the protagonist's head floating 31 cm above his neck... and spends ~25,557 tokens thinking in a single go to crack the PS1 video format. |
| [Day 2](entradas/2026-12-07_dia-2.en.md) | Dec 6 → Dec 7, 2026 | ~24 h | Title screen, difficulty select and codec up and running; kanji on a Spanish disc; and the switch to Radiance: ×3 the speed. |
| [Day 3](entradas/2026-12-08_dia-3.en.md) | Dec 7 → Dec 8, 2026 | ~24 h (23 h 32 min busy) | Cutscenes with effects and the hunt for the echoing chipmunk audio; the first full day on Radiance: twice as fast. |
| [Day 4](entradas/2026-12-09_dia-4.en.md) | Dec 8 → Dec 9, 2026 | ~15.6 h | A complete menu and transparency… and 10 h stuck waiting for its subagents. |
| [Conclusions](entradas/conclusiones.en.md) | Dec 9, 2026 | ~100 h in total | Why I'm stopping, the experiment by the numbers, what it did well and badly, and tips if you want to try this yourself. |

<p align="center">
  <img src="capturas/dia-1/06_muelle-iluminacion.png" alt="Dock stage with lighting" width="240">
  <img src="capturas/dia-1/09_reproductor-video.png" alt="Video player in Godot" width="240">
  <img src="capturas/dia-1/wtf_05_esqueleto-en-el-muelle.png" alt="Skeleton on the dock" width="240">
</p>

**Day 1 by the numbers:** 47 min of research and planning before touching anything; 2 h 46 min to the first compile · 4.59M tokens generated (3.54M of them reasoning) · 3,636 tool calls · 1,756 shell commands · Godot launched 279 times · 36 tasks handed to subagents · 45 compactions · 60 files created and 44 edited. And as a bonus: broken necks, a head floating 31 cm above its neck and a skeleton on the dock.

## How to read the entries

Each entry is generated from the agent's session logs by a (private) script and then touched up by hand. Here's what you'll see:

- **Tokens generated:** everything the model writes. Split into **reasoning** (what it thinks before acting, which is most of it) and **output** (text and tool calls).
- **Compactions:** when the context window fills up, the agent summarizes the conversation and carries on. Each one is a little "wait, where was I?".
- **Tools:** reading, editing or writing files, running commands, searching the web, delegating to subagents...
- **Failed:** tool errors (for example, an edit that can't find the text it's supposed to replace) plus shell commands that exit with a non-zero code.
- **tok/s:** average speed *per request*. On Strata (Days 1 and 2), subagents ran in parallel and shared the GPU, so each request was slower. On Radiance, requests are served one at a time and subagents queue up.
- **Model hours:** actual time the model was busy, not wall-clock hours.

## What's NOT here

- **No project source code.** It may be shared later, or it may not.
- **No game files.** No ISOs, executables, models, textures, audio or extracted videos. Don't ask.

There's only text (`entradas/`, one per day) and screenshots the agent itself took while testing its work (`capturas/dia-N/`).

## Legal notice

This is a non-profit, educational project with no affiliation with Konami. *Metal Gear Solid* and its characters, images and trademarks belong to Konami Digital Entertainment. The screenshots come from an experimental build made from my own copy of the game. If you're a rights holder and want something taken down, open an issue and it will be removed.
