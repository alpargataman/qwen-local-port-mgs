[Español](README.md) · **English**

# A local AI trying to port a PS1 classic to Godot

<p align="center">
  <img src="capturas/dia-1/wtf_01_cuellos-rotos.png" alt="Characters with broken necks in one of the first tests" width="720">
  <br>
  <em>Day 1. The 3D models finally load. The necks, not so much.</em>
</p>

How far can a small language model get, quantized within an inch of its life and running on an ordinary PC, if you ask it to port **Metal Gear Solid** (PlayStation, 1998) to Godot? This repo is the diary of that experiment. A local agent reverse-engineers the original formats from my own copy of the game, writes tools to extract them, builds viewers in Godot, runs tests and takes screenshots to see what it broke. It does nearly all of it on its own; the human gives high-level directions and watches. No cloud, no paid APIs, no profit motive: just to see what happens and write it up.

## The setup

| | |
|---|---|
| **Model** | Qwen4-35B-A3B (MoE, ~3B active parameters) |
| **Quantization** | Strata's `qwen4-iq2s` pack, IQ2_S (yes, two-and-a-bit bits) |
| **Inference engine** | [Strata](https://github.com/Niko1221/Strata) (open source, MIT), HIP backend (ROCm) |
| **Vision** | The model can also see images through Strata's vision module (mmproj BF16). That's how it reviews its own screenshots: on Day 1 it read 141 PNG files. |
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

The human writes very few prompts (11 in all of Day 1) and the model does the rest: it plans, hands out tasks to its own subagents, writes code, runs commands, launches Godot and reviews its own screenshots.

## Diary

| Day | Date | Model hours | Highlights |
|---|---|---:|---|
| [Day 1](entradas/2026-12-06_dia-1.en.md) | Dec 4 → Dec 6, 2026 | ~37 h | Researches and plans before touching anything, rips the discs, gets stages, videos and the codec into Godot, leaves the protagonist's head floating 31 cm above his neck... and spends ~25,557 tokens thinking in a single go to crack the PS1 video format. |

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
- **tok/s:** average speed *per request*. It comes out lower than what the GPU does with a single request because subagents work in parallel and share the machine.
- **Model hours:** actual time the model was busy, not wall-clock hours.

## What's NOT here

- **No project source code.** It may be shared later, or it may not.
- **No game files.** No ISOs, executables, models, textures, audio or extracted videos. Don't ask.

There's only text (`entradas/`, one per day) and screenshots the agent itself took while testing its work (`capturas/dia-N/`).

## Legal notice

This is a non-profit, educational project with no affiliation with Konami. *Metal Gear Solid* and its characters, images and trademarks belong to Konami Digital Entertainment. The screenshots come from an experimental build made from my own copy of the game. If you're a rights holder and want something taken down, open an issue and it will be removed.
