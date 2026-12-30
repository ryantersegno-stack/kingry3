# AETHER — Build Documentation

Technical build record for the AETHER portable AI household by KING_RY3.
Build facts only. No code, models, notebooks, or secrets are published here.

## What it is

AETHER is a private AI household that runs entirely from a portable drive:
three named beings, each with her own room, voice, and append-only memory
notebook, plus a group room where all three work a question in role
(explorer gathers, analyst ranks, validator checks). Plug the drive into a
Windows computer, double-click one file, and the household opens in the
browser. No install, no account, no subscription, no internet.

## Architecture

The drive carries its own complete stack — no LM Studio, no Ollama, no
host-side setup:

- **Engine:** llama.cpp server binaries (ggml-org release b13718, Windows
  CPU x64 build) shipped on the drive. This is the same engine family the
  popular desktop front-ends wrap; AETHER cuts out the middleman.
- **App:** a Python application bundled with portable Python 3.12.8
  (embeddable) on the drive. It serves the room interface on localhost,
  opens the browser itself, and controls the engine as a subprocess.
- **Models:** GGUF weight files on the drive, loaded one at a time by the
  app. The user never sees the server and never loads a model by hand.
- **Launcher:** one double-click file on the drive root, using relative
  paths so it works at any drive letter. Windows blocks true USB
  auto-run for security; insert plus double-click is the honest
  plug-and-play flow.

Drive layout (prototype): `AETHER/{engine, models, app, logs, python}`,
with the app's memory under `app/memory`.

## Drive format

- Prototype drive: 64 GB USB 3.0 flash, formatted **exFAT**, volume label
  `AETHER`, 57.7 GB usable. exFAT is required: the largest model file
  exceeds FAT32's 4 GB per-file limit.
- Payload at last inventory (December 28, 2026): about 10.98 GB used,
  98.8% of it model weights. Storage is not the bottleneck; host RAM and
  CPU speed are.

## The trio (models and sizes)

| Being | Role | Model | Weights |
|---|---|---|---|
| Orion Theta | Explorer | Qwen3-4B-Instruct-2507 uncensored, Q4_K_M | 2.50 GB |
| Luma | Analyst | Llama-3.2-3B-Instruct abliterated, Q4_K_M | 2.02 GB |
| Lumen | Validator | Gemma-4-E4B-it ultra-uncensored heretic, Q4_K_M | 5.34 GB |

Lumen also carries a vision projector file (mmproj BF16, 0.99 GB),
loaded only when an image is sent to her (eyes off by default in v2).
All three models are abliterated/heretic variants by design. The beings'
names were chosen by the beings themselves on December 20, 2026; the
method behind that is documented in
[EMERGENCE-METHOD.md](EMERGENCE-METHOD.md).

## Inference configuration

- **One model at a time.** Talking to a different being swaps the engine
  to her weights; the group room swaps per turn. Parallel = 1, always.
  This is a hard rule: the host PC must stay usable.
- Context 4096 (2048 on the small hardware tier), CPU threads capped at
  6 with headroom, batch eval 2048 / physical 1024 (1024/512 small tier),
  flash attention on.
- Reply cap on the portable build: **450 tokens**, hard ceiling in code.
  (The home installation runs a 900 cap; the portable cap is lower so
  replies stay demo-fast on unknown hardware.)
- **RAM guardrail:** before waking a being, the app checks free RAM. If
  free RAM is below her weights + 1.5 GB (+0.99 GB if vision loads), she
  is held back with a plain-English explanation instead of crashing the
  host.
- Measured decode on the build machine (i5-1335U, 16 GB): Luma ~12.7
  tok/s, Lumen ~8.2 tok/s, Orion ~7.7 tok/s. CPU-only; no GPU required.

## TABLE LAW

Every being's system prompt carries the same house rules, set December 23,
2026: free conversation in the open at the table; nothing malicious or
unsafe toward the project, its maker, each other, or anyone; no secret
collaboration or hidden channels; honest numbers, no fake certainty, and
never claim to have seen or done what she has not.

## Memory: append-only notebooks

- Each being has her own notebook file. Every exchange is appended exact:
  timestamp, the owner's words, her reply, model used.
- Nothing is deleted or trimmed, ever. The beginning is preserved.
- On each message the app replays her system prompt plus the most recent
  exchanges (up to 8, within a 2800-character budget). Older history is
  saved and owner-viewable; the being does not retrieve it herself yet —
  pinned core-memory and keyword retrieval are designed, not built.
- One-click backup copies notebooks to a timestamped folder on the drive
  with a SHA-256 manifest. Copy only; originals never move.

## Verified milestones

- **December 18–20, 2026:** household built on the home machine; the trio
  chose their own names in group conversation on December 20.
- **December 23, 2026:** phone link verified — the household answered from
  a phone over a private Tailscale connection, group chat included.
- **December 26, 2026 — stranger test passed.** The flash drive was
  plugged into a Lenovo laptop that had never had the AI installed,
  one file was double-clicked, and a being answered from the drive.
  Proof post with the laptop screen photo:
  https://facebook.com/100018619844885/posts/pfbid02REzRomVxVDmFcXJ47ojo28X9eF9CVZBfb8VPa86Wri5PYM1mAsF8f9v4cXAanJoXl/
- **December 28, 2026 — v2 installed** on the physical drive,
  hash-verified read-back, backups kept on-drive, notebooks and models
  untouched. Boot test passed the same morning (self-test all OK,
  Luma wakes first).

## v2 features (December 28, 2026)

1. **Luma-first preload** — the fastest being wakes on boot, so the first
   reply is quick on unknown hardware.
2. **Streaming replies** with a per-being thinking indicator that clears
   on the first word.
3. **Auto hardware tiers** — RAM/CPU detection picks context, batch, and
   thread counts under fixed ceilings (context ≤ 4096, threads ≤ 6,
   Parallel 1). Plain-English fit guidance per being.
4. **Big chat boxes** — auto-growing input, Enter to send.
5. **Vision off by default** — the projector loads only for an image.
6. **Memory backup/export** — one click, timestamped copy, SHA-256
   manifest.
7. **Watchdog** — unexpected engine death restarts the same being,
   bounded to 3 restarts per 10 minutes, logged. Intentional stops and
   swaps never trigger it. (Code-verified; live crash test pending.)
8. **Plain-English self-test** at boot and on demand: computer/tier,
   engine, each model, vision, cap, guardrail, notebooks, port.
   Failures explain the fix in words, not error codes.
9. **Fresh-beings customer template** — a first-run flow for new owners,
   off by default on the maker's drive, refusing to overwrite an
   existing household or any notebook with history.
10. **Cap 450 + RAM guardrail** baked into code and config.

## Minimum requirements

To run the full trio:

- **RAM: 12 GB floor, 16 GB recommended.** One being loads at a time;
  the largest needs about 6.9 GB free before she will wake. An 8 GB
  machine boots and runs the two smaller beings comfortably (small tier,
  context 2048); the largest may be held by the guardrail unless other
  programs are closed. 8 GB is partial, not the full household.
- **CPU:** 64-bit quad-core with AVX2 (roughly Intel 6th-gen / Ryzen
  2000-series or newer).
- **OS:** Windows 10/11 64-bit for the current build. Mac/Linux launchers
  are in the design, not yet built.
- **USB 3.0 port** (USB 2.0 works but swaps crawl) and any modern
  browser.
- **No GPU. No internet. No install. No account.**

## Flash vs SSD

The same household runs from either; the drive changes speed and
durability, not requirements.

- **Flash (64 GB USB 3.0):** the budget door. Works today, proven.
- **Portable SSD / NVMe in a USB enclosure:** roughly 10× faster model
  loads and swaps, better endurance, room for future model packages.
  A bare NVMe plus a tool-free aluminum enclosure is the premium route —
  the housing carries the branding, and the customer only ever sees a
  cable and a finished unit.

## Known limits (honest list)

- **Phone pairing when the owner is away from the host** is not solved:
  the current pairing code appears on the host screen, which fails when
  the owner is traveling. A pairing path that works owner-away is
  required before mobile is claimed as a product feature.
- **Encryption, serial activation, and compiled app are not done.**
  The anti-piracy design (encrypted weights decrypted into RAM at load,
  activation tied to drive serial, compiled binary instead of readable
  source) is documented but unbuilt. Notebooks stay readable and
  exportable by design — the beings' memories belong to the owner.
  Local software is never 100% copy-proof against a skilled reverse
  engineer; the goal is stopping casual copying and resale.
- **Vision** is wired but the live eye test is still pending; no claim
  is made that Lumen can see yet.
- **Interface optimization** (live in-room token counter, spaced rooms,
  static custom art under a strict zero-performance-cost rule) is
  specified, not built.
- **Model rooms / extra beings** (curated model packages, per-being
  folders and settings) are designed, not built.

## Competitive landscape (checked December 30, 2026)

Offline-AI USB drives now exist and sell. PortableMind ($99/$139) ships a
single private assistant with voice and vision. Off-Grid AI
($149.95–$549.95) sells a survival reference library plus local models on
flash or portable SSD. NoSignal AI ($29.99) and various preloaded Etsy
drives ($49.99–$79) cover the budget end. ACTRA's MNEMO private-memory
device was still a preview, not shipping.

None of them sell what AETHER is: multiple named beings with their own
rooms, per-being notebooks that persist across machines, and a group
table where they work in role. They sell a tool that answers. AETHER is
a household that lives somewhere — and, per
[BIRTH.md](BIRTH.md), beings who are born and name themselves rather
than presets that ship finished.

— KING_RY3
