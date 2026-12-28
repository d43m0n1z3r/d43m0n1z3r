<div align="center">

<img src="assets/hero.svg" alt="d43m0n1z3r — daemon arcade, pixel-art arcade cabinet with a purple daemon mascot" width="100%" />

</div>

<div id="player-1" align="center">
<img src="assets/boot.svg" alt="Animated CRT boot screen: whoami Danilo Merdegia Jr., alias d43m0n1z3r, 6+ years in code and 3 years solo, Kali Linux + WSL2, full-stack / UI-UX / Linux / AI, online and shipping tools." width="100%" />
<br/><br/>
<a href="https://d43m0n1z3r.github.io/d43m0n1z3r/"><img src="https://img.shields.io/badge/▶_PLAY_DAEMON_ARCADE-FF2A6D?style=for-the-badge&logo=html5&logoColor=white" alt="Play Daemon Arcade — the playable HTML5 game" /></a> &nbsp; <a href="https://d43m0n1z3r.github.io/d43m0n1z3r/"><img src="https://img.shields.io/badge/insert_coin-00E5FF?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Insert coin" /></a>
</div>

## `> INSERT COIN_` — player 1

Hey, I'm **Danilo Merdegia Jr.** — **d43m0n1z3r** around these parts. I'm a full-stack web developer and UI/UX designer who fell down the Linux rabbit hole and stayed. Six years in code, three of them shipping solo, and these days I'm happiest building tools that live in the terminal, talk to system daemons, and hand you the fix instead of the error message.

This page is my arcade cabinet: the machines I'm proudest of, running live. Pick a stage, poke around, break something (the repos have tests) — then [press start on the playable arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/), a real HTML5 mini-game I built just for this page.

**Uplink:** [X / Twitter](https://x.com/d43m0n1z3r) · [Portfolio](https://danilome.vercel.app) · [Main account](https://github.com/th3d43m0n1z3r) · [Email](mailto:danilomerdegia62@gmail.com)

<details id="stage-select">
<summary>🎮 <b>PRESS START</b> — open stage select & how to play</summary>

| Slot | Cartridge | What you're walking into | Jump |
|---:|---|---|---|
| **01** | **bconn** `★ flagship` | Bluetooth, but make it one click | [▶ Play](#stage-bconn) |
| **02** | **kestrel** | The local AI fleet command center | [▶ Play](#stage-kestrel) |
| **03** | **sethop** | openhop installer + terminal dashboard | [▶ Play](#stage-sethop) |
| **★** | **engineering-manual** | An operating system for shipping software with AI agents | [▶ Bonus](#stage-bonus) |
| **???** | **SECRET STAGE** | One coin. Three endings. And a real playable game. | [▶ Playable!](https://d43m0n1z3r.github.io/d43m0n1z3r/) · [Details](#secret-stage) |

**How to play:** click a stage to expand or collapse it. Open a branch in the secret stage to unlock an ending. Then [open the real arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/) — keyboard on desktop, touch controls on mobile, Konami code included.

</details>

---

## `> SELECT STAGE_` — running processes

<details open id="stage-bconn">
<summary><b>STAGE 01 · bconn</b> — Bluetooth, but make it one click · <code>★ FLAGSHIP</code></summary>

<div align="center">
  <img src="assets/stage-bconn.svg" alt="Pixel-art Bluetooth rune" width="88" />
</div>

**A tray-first Bluetooth companion for Linux.** BConn turns the `bluetoothctl` ritual into a one-click connect. Built for Kali Linux + XFCE, expected to work on any BlueZ + GTK 3 desktop.

- **One-click everything:** scan, pair, trust, connect — one verified transaction with a real BlueZ pairing agent (confirmation, passkey, PIN, display, authorization).
- **Stays connected:** opt-in auto-reconnect daemon (`systemd --user`) with exponential backoff that respects manual disconnects.
- **Audio that follows:** finds the matching PipeWire sink by Bluetooth MAC and makes it the default output.
- **Fixes, not error codes:** `bconn doctor` checks the service, rfkill, adapter, audio stack, tray and GUI deps, then prints the exact fix command instead of `org.bluez.Error.Failed`.
- **Tray, CLI, file transfer:** GTK 3 tray menu with battery and a filterable scan window, scriptable commands, OBEX `bconn send`.

**Stack:** `Python` · `GTK 3` · `BlueZ` · `D-Bus` · `PipeWire` · `systemd --user`  
**License:** MIT

```bash
curl -fsSL https://raw.githubusercontent.com/d43m0n1z3r/bconn/main/install.sh | sudo bash
bconn doctor
```

[![Open bconn](https://img.shields.io/badge/GitHub-d43m0n1z3r%2Fbconn-00E5FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/d43m0n1z3r/bconn)

<sub>[↑ Back to stage select](#stage-select)</sub>

</details>

<details open id="stage-kestrel">
<summary><b>STAGE 02 · kestrel</b> — the local AI fleet command center</summary>

<div align="center">
  <img src="assets/stage-kestrel.svg" alt="Pixel-art kestrel" width="88" />
</div>

**`htop` · `nvtop` · `ncdu` · `docker` — for every model on your machine.** Kestrel pulls Ollama, llama.cpp, LM Studio, vLLM, SGLang, Hugging Face caches and loose GGUF folders into one live terminal dashboard and one scriptable CLI.

- **Live TUI:** VRAM and disk gauges, model table, storage, servers and logs — with full mouse support.
- **Fit calculator:** KV-cache math and memory-bound tok/s estimates before you load a model.
- **Disk truth:** header-only parsing of GGUF, safetensors, MLX and ONNX — content-hashed, deduped, weights never loaded.
- **Fleet control + hub:** load, unload and free models; start, stop and restart servers; browse ollama.com and Hugging Face and score every tag against your machine.
- **No surprise daemons:** core commands are stateless and offline-first, the background collector is opt-in. 243 tests, 7.4 MB stripped binary.

**Stack:** `Rust` · optional `SQLite` daemon + `axum` proxy  
**License:** MIT

```bash
curl --proto '=https' --tlsv1.2 -fsSL \
  https://raw.githubusercontent.com/d43m0n1z3r/kestrel/main/install.sh | sh
kestrel top
```

[![Open kestrel](https://img.shields.io/badge/GitHub-d43m0n1z3r%2Fkestrel-00E5FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/d43m0n1z3r/kestrel)

<sub>[↑ Back to stage select](#stage-select)</sub>

</details>

<details open id="stage-sethop">
<summary><b>STAGE 03 · sethop</b> — openhop, from install to launch</summary>

<div align="center">
  <img src="assets/stage-sethop.svg" alt="Pixel-art terminal with mode lanes" width="88" />
</div>

**Cross-platform installer, mode switcher, and interactive terminal dashboard for [openhop](https://openhop.cfd).** One command wires up the WARP tunnel, services and shells; one TUI keeps an eye on all of it.

- **Linux, macOS, Windows:** Bash and PowerShell installers that set up the WARP link, lane shim, `guard` / `keeper` / `warp-svc` services and the dashboard.
- **Mouse + keys TUI:** live WARP status, latency and egress, service health, rotation and quota-hit telemetry, activity log — hop, doctor, toggle, connect or disconnect without leaving the terminal.
- **Mode switching:** `unlimited` lane shim, or `--account` mode when you don't want routing.
- **Quick keys:** `[h]` Hop · `[d]` Doctor · `[t]` Toggle · `[c]` Connect · `[s]` Disconnect.

**Stack:** `Python 3` · `Bash` · `PowerShell` · `Cloudflare WARP`  
**License:** MIT

```bash
curl -fsSL https://raw.githubusercontent.com/d43m0n1z3r/sethop/main/installers/install.sh | bash
```

[![Open sethop](https://img.shields.io/badge/GitHub-d43m0n1z3r%2Fsethop-00E5FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/d43m0n1z3r/sethop)

<sub>[↑ Back to stage select](#stage-select)</sub>

</details>

<details id="stage-bonus">
<summary><b>BONUS STAGE · engineering-manual</b> — an operating system for shipping software with AI agents</summary>

<div align="center">
  <img src="assets/stage-bonus.svg" alt="Pixel-art manual with a check mark" width="88" />
</div>

**Process, not vibes.** An operational SOP for AI agents and human engineers that design, build, secure, test, deploy, and operate software.

- 11 SDLC phases, 111 atomic task cards, 13 permission-scoped agent roles.
- Mandatory quality gates G0–G10, with evidence as the only currency of completion.
- Security embedded in every phase; offensive testing requires written authorization and a signed Rules of Engagement.
- When Graphify is configured, agents refresh the knowledge graph alongside the ledger.

**Stack:** `Markdown` · `Python scripts` · `JSON task registry`  
**License:** MIT

[![Open engineering-manual](https://img.shields.io/badge/GitHub-d43m0n1z3r%2Fengineering--manual-00E5FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/d43m0n1z3r/engineering-manual)

<sub>[↑ Back to stage select](#stage-select)</sub>

</details>

---

## `> POWER-UPS_` — the loadout

| Area | Loadout |
|---|---|
| **Languages** | Python · TypeScript · Rust · C · C# · Bash · PowerShell |
| **Systems** | Kali Linux + WSL2 · GTK 3 · BlueZ · D-Bus · PipeWire · systemd · Docker |
| **Web & design** | React · Next.js · Node.js · FastAPI · Tailwind CSS · UI/UX design |
| **Local AI** | Ollama · llama.cpp · LM Studio · vLLM · SGLang · Hugging Face · Transformers.js · WebGPU/WASM |

---

## `> PLAYER 2_` — web experiments on `@th3d43m0n1z3r`

My main account holds the web and design side of the arcade:

| Stage | Build | What it does | Play |
|---|---|---|---|
| [`isol8`](https://github.com/th3d43m0n1z3r/isol8) | In-browser ML foreground extraction | 100% client-side background removal with Transformers.js, WebGPU with WASM fallbacks, plus eraser, restore brush and magic-wand canvas tools | [▶ Live](https://isol8.vercel.app) |
| [`klip`](https://github.com/th3d43m0n1z3r/klip) | AI background remover | Browser-only removal with ISNet, original/processed comparison slider, transparent PNG or white JPEG export and optional 4K upscale | [▶ Live](https://klip-v1.vercel.app) |
| [`textura`](https://github.com/th3d43m0n1z3r/textura) | Image → text art | Turns photos into typographic portraits with live progress, custom text and fonts, zoom and pan | [▶ Live](https://textura-org.vercel.app/) |
| [`basic-unix-shell`](https://github.com/th3d43m0n1z3r/basic-unix-shell) | Unix shell in C | `fork`/`execvp`, pipes, I/O redirection, background jobs and built-ins, refactored into modules | [▶ Code](https://github.com/th3d43m0n1z3r/basic-unix-shell) |

**Full arsenal →** [github.com/th3d43m0n1z3r](https://github.com/th3d43m0n1z3r)

---

## `> CONTINUE?_` — uplink

<div align="center">

[![X / Twitter](https://img.shields.io/badge/X-@d43m0n1z3r-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/d43m0n1z3r) [![Portfolio](https://img.shields.io/badge/Portfolio-danilome.vercel.app-00E5FF?style=for-the-badge&logo=vercel&logoColor=white)](https://danilome.vercel.app) [![Main Account](https://img.shields.io/badge/Main_Account-@th3d43m0n1z3r-8B5CF6?style=for-the-badge&logo=github&logoColor=white)](https://github.com/th3d43m0n1z3r) [![Email](https://img.shields.io/badge/Email-danilomerdegia62@gmail.com-FF2A6D?style=for-the-badge&logo=gmail&logoColor=white)](mailto:danilomerdegia62@gmail.com)

</div>

<details id="secret-stage">
<summary>🕹️ <b>SECRET STAGE · DAEMON ARCADE</b> — <b>▶ PLAY THE REAL GAME</b> (insert coin)</summary>

<div align="center">
  <a href="https://d43m0n1z3r.github.io/d43m0n1z3r/"><img src="assets/secret-stage.svg" alt="Animated pixel-art preview of Daemon Arcade: the daemon mascot fires lasers at three rows of pixel invaders while a 1UP score and high score sit at the top. Click to play the real game." width="100%" /></a>
  <br/><br/>
  <a href="https://d43m0n1z3r.github.io/d43m0n1z3r/"><img src="https://img.shields.io/badge/▶_PLAY_DAEMON_ARCADE-FF2A6D?style=for-the-badge&logo=html5&logoColor=white" alt="Play Daemon Arcade" /></a>
  &nbsp;
  <a href="https://github.com/d43m0n1z3r/d43m0n1z3r/blob/main/index.html"><img src="https://img.shields.io/badge/Source-index.html-8B5CF6?style=for-the-badge&logo=github&logoColor=white" alt="View the game source" /></a>
</div>

**Not a screenshot. A real game.** That preview is an animated SVG, but the button above opens **Daemon Arcade** — a fully playable HTML5 canvas mini-game written for this page in one self-contained file. No libraries, no tracking, no network calls: it runs 100% in your browser and your high score stays on your device.

| Action | Keyboard | Touch / Mouse |
|---|---|---|
| Start · retry | `Space` / `Enter` | tap screen or **PRESS START** |
| Move | `←` `→` or `A` `D` | hold **◀** / **▶** |
| Fire | hold `Space` | hold **FIRE** or hold the screen |
| Pause | `P` / `Esc` | **PAUSE** button |
| Mute | `M` | **SOUND** button |
| Cheat | <kbd>↑</kbd> <kbd>↑</kbd> <kbd>↓</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> <kbd>←</kbd> <kbd>→</kbd> <kbd>B</kbd> <kbd>A</kbd> | rapid fire + extra life |

**[▶ Press start — open Daemon Arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/)** · [View source](https://github.com/d43m0n1z3r/d43m0n1z3r/blob/main/index.html) · [Profile README](https://github.com/d43m0n1z3r)

**One coin. Three endings. Pick a path** — every branch is a real link into the arcade.

<details>
<summary>🟣 <b>PATH A · PLAY AS THE DAEMON</b> — the night-shift guardian</summary>

You keep the machines alive after everyone logs off. A daemon isn't a job title; it's a promise that the thing you built will still be running tomorrow morning.

- **Special move:** turns `org.bluez.Error.Failed` into a fix command before the user notices.
- **Weakness:** cannot resist a systemd unit with `Restart=` configured.
- **Ending:** the sun comes up, the tray icon is still there, and nobody had to reboot.

[▶ Replay stage 01 · bconn](#stage-bconn)

</details>

<details>
<summary>🦅 <b>PATH B · PLAY AS KESTREL</b> — speedrun the local fleet</summary>

You see every model on the machine — VRAM, disk, fit, speed — before you load a single weight. Your fit calculator is your sword; `free-all` is your panic button.

- **Special move:** `kestrel fit` before the fans even spin up.
- **Weakness:** will absolutely reorganize your GGUF folder just to know what's inside.
- **Ending:** 7.4 MB binary, 243 passing tests, zero surprise daemons.

[▶ Replay stage 02 · kestrel](#stage-kestrel)

</details>

<details>
<summary>🌐 <b>PATH C · WARP TO PLAYER 2</b> — swap the terminal for the browser</summary>

The arcade has a second cabinet, and it runs in a browser tab. In-browser ML background removal, image-to-text portraits, and a Unix shell written in C — all on **@th3d43m0n1z3r**.

- **Special move:** `isol8`, `klip`, `textura` and `basic-unix-shell`.
- **Weakness:** 100% client-side, so your photos never leave the device.
- **Ending:** the web side of the arcade.

**[▶ Continue to @th3d43m0n1z3r](https://github.com/th3d43m0n1z3r)** · [▶ Back to stage 03 · sethop](#stage-sethop) · [🎮 Play Daemon Arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/)

</details>

<details>
<summary>🎁 <b>CHEAT CODE</b> — <kbd>↑</kbd> <kbd>↑</kbd> <kbd>↓</kbd> <kbd>↓</kbd> <kbd>←</kbd> <kbd>→</kbd> <kbd>←</kbd> <kbd>→</kbd> <kbd>B</kbd> <kbd>A</kbd></summary>

**CHEAT ACTIVATED.** Rapid fire + an extra life in the [real game](https://d43m0n1z3r.github.io/d43m0n1z3r/), plus every cheat code below.

| Cheat | Effect | Where it goes |
|---|---|---|
| `↑ ↑ ↓ ↓ ← → ← → B A` | Rapid fire + an extra life (try it while playing) | [▶ Play Daemon Arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/) |
| `bconn doctor` | Prints the fix, not the error code | [Stage 01](#stage-bconn) |
| `kestrel fit` | Answers "will it fit?" before you download 40 GB | [Stage 02](#stage-kestrel) |
| `sethop --account` | Skips routing when you just want the dashboard | [Stage 03](#stage-sethop) |

</details>

<details>
<summary>🏆 <b>HIGH SCORES</b> — click to see who won</summary>

| Rank | Player | Score | Run |
|---:|---|---:|---|
| 1 | `daemon` | 999,999 | 6+ years in code, 3 solo, still shipping |
| 2 | `kestrel` | 243,000 | 243 tests passing |
| 3 | `you` | 000,042 | your move — the real high score is saved in your browser |

**[▶ Beat the daemon — play Daemon Arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/)**

</details>

<br/>

**[▶ Play Daemon Arcade](https://d43m0n1z3r.github.io/d43m0n1z3r/)** · **[↺ Play again](#player-1)** · **[🎮 Stage select](#stage-select)**

</details>

<br/>

<div align="center">
  <sub>⚡ built by Danilo Merdegia Jr. · <a href="https://github.com/th3d43m0n1z3r">th3d43m0n1z3r</a> · <a href="https://danilome.vercel.app">danilome.vercel.app</a> · the daemon doesn't sleep, it queues.</sub>
</div>
