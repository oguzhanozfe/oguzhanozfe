<p align="center">
  <img src="./assets/hero-banner.jpg" width="100%" alt="Oğuzhan Özdemir — Game Systems, Applied AI & Distributed Engineering" />
</p>

# Oğuzhan Özdemir

**I ship games, and I build AI systems whose failures you can measure.**

Technical Product Owner & AI Engineer in Istanbul. I led a five-person team through **Ball Match**'s soft launch (**~44% D1 retention**, PH/ID) at Woofy Games, built C++/Unreal autonomous-vehicle simulations at ADASTEC, and co-founded **Limina Games** — where two VR titles I worked on (*Grill on Wheels* and *Viral Descent*) generated **~$300K in player spending** on the Meta Quest Store.

[Portfolio](https://oguzhan-ozdemir.vercel.app/) · [Résumé](https://oguzhan-ozdemir.vercel.app/resume.html) · [LinkedIn](https://www.linkedin.com/in/oguzhanozfe/) · [Ball Match (iOS)](https://apps.apple.com/app/id6760407545) · [Ball Match (Android)](https://play.google.com/store/apps/details?id=com.woofygames.ballmatch)

---

## Flagship Systems & Applied AI

| Project | Stack | What it solves | Verifiable evidence |
| --- | --- | --- | --- |
| [**`agent-evals`**](https://github.com/oguzhanozfe/agent-evals) | Python · CI | Repeated-trial harness for tool-calling LLM agents; exposes flaky behavior and fails CI on regressions | [Live report](https://oguzhanozfe.github.io/agent-evals/) · 93% `pass^3` across 15 recorded scenarios (1 flaky) |
| [**`mcp-firewall`**](https://github.com/oguzhanozfe/mcp-firewall) | Python · Security | Stdio policy proxy for MCP: tool/arg allowlists, rate limits, secret redaction, audit logs & prompt-injection guard | [Proxy demo](https://oguzhanozfe.github.io/mcp-firewall/) · regex lane `0.90` precision / `0.66` recall on 160 held-out items |
| [**`forge-ecs-sim`**](https://github.com/oguzhanozfe/forge-ecs-sim) | **Rust** · Canvas | Zero-dependency archetype ECS (`#![forbid(unsafe_code)]`), flat CSR spatial hash, bit-exact determinism & rollback netcode | [Live demo](https://oguzhanozfe.github.io/forge-ecs-sim/) · **25,000 entities in 5.08 ms** (3.3× 60 FPS headroom, single-thread release) |
| [**`aegis-llm-gateway`**](https://github.com/oguzhanozfe/aegis-llm-gateway) | **Go** · Prometheus | Zero-dependency LLM router: weighted/hedged routing, circuit breakers, token-bucket limiter, Luhn PII redaction & SSE proxy | `go test -race` 0 races · **41.9 ns** breaker, **67.0 ns** limiter, **114.6 ns** cache hit · `P=1.00 / R=0.85` injection block (40 fixtures: 20 attack, 20 benign) |
| [**`multi-engine-showcase`**](https://github.com/oguzhanozfe/multi-engine-showcase) | **TS / Three.js** · Unity C# · UE5 C++20 · Godot 4 | Identical deterministic tactical squad steering + 5-state FSM + telemetry replay implemented across 4 engines | [Live 3D sandbox](https://oguzhanozfe.github.io/multi-engine-showcase/) · Unity `dotnet test` 8/8 · clean Vite/TS build |
| [**`fm-career-mcp`**](https://github.com/oguzhanozfe/fm-career-mcp) | **Go** · MCP | Local Football Manager MCP server for scouting, tactics, staff & opt-in FM27 edits | **132 binary downloads** (`v0.8.0` GitHub release) |

<p align="center">
  <a href="https://oguzhanozfe.github.io/multi-engine-showcase/">
    <img src="https://raw.githubusercontent.com/oguzhanozfe/multi-engine-showcase/main/assets/banner.jpg" width="49%" alt="Multi-Engine 3D Tactical Arena Showcase" />
  </a>
  <a href="https://oguzhanozfe.github.io/replay-delta-lab/">
    <img src="https://raw.githubusercontent.com/oguzhanozfe/replay-delta-lab/HEAD/docs/workspace.jpg" width="49%" alt="Replay Delta Lab — Synchronized Gameplay Run Comparison" />
  </a>
</p>

---

## Open-Source Contributions

| Repository | Ecosystem | Pull Request | Impact |
| --- | --- | --- | --- |
| **`gin-gonic/gin`** (89.9K★) | Go · Web Framework | [PR #5125](https://github.com/gin-gonic/gin/pull/5125) (Open) | Defers unused `Allow` slice on 404s with `HandleMethodNotAllowed` (`96.3 ns / 48 B / 1 alloc` → **`82.8 ns / 0 B / 0 alloc`**; Fixes #5123) |
| **`iced-rs/iced`** (32.4K★) | Rust · WGPU Graphics | [PR #3608](https://github.com/iced-rs/iced/pull/3608) (Open) | Snaps quad edges before shadow expansion in `solid.wgsl` & `gradient.wgsl` with GPU-rendered regression test (Fixes #3555) |
| **`rs/zerolog`** (12.6K★) | Go · Structured Logging | [PR #909](https://github.com/rs/zerolog/pull/909) (Open) | Fast-paths plain ASCII runs after JSON escapes (**−69%** `EncodingFirst`, **−32%** `EncodingMiddle`, `0 alloc`; Fixes #907) |
| **`rehan-remade/universal-modder`** (10.4K★) | Python · Game Dev / AI | [PR #596](https://github.com/rehan-remade/universal-modder/pull/596) (Open) | Routes `um fal sprite` on `openai/gpt-image-2` through `rmbg` cutout to avoid HTTP 422 (Fixes #593; 268 tests passing) |
| **`rust-windowing/winit`** (6.4K★) | Rust · Windowing / Win32 | [PR #4983](https://github.com/rust-windowing/winit/pull/4983) (Open) | Handles `CoInitializeEx` failures and wraps taskbar COM pointers in RAII guards with drop-order guarantee (Fixes #4936) |
| **`awslabs/cli-agent-orchestrator`** (2.1K★) | Python · AI Agents | [PR #2243](https://github.com/awslabs/cli-agent-orchestrator/pull/2243) (Open) | Adds strict session & post-close verification in `HerdrBackend`; all 4 review findings addressed (part of #2241; 17/17 tests passing) |
| **`ekristen/aws-nuke`** (1.4K★) | Go · DevOps CLI | [PR #1105](https://github.com/ekristen/aws-nuke/pull/1105) (Open) | Preserves user-facing run output under `--log-level warn/error` across standard/kv/json formats (Fixes #623; tests & vet passing) |

---

## CV Mapping · Game Intelligence, Agents & Systems

| Domain | Repositories & Evidence |
| --- | --- |
| **LLM Evaluation & Safety** | [`cheapest-lane-bench`](https://github.com/oguzhanozfe/cheapest-lane-bench) (cost/quality frontier) · [`claude-code-guardrails`](https://github.com/oguzhanozfe/claude-code-guardrails) (safety hooks) · [`voice-latency-lab`](https://github.com/oguzhanozfe/voice-latency-lab) (STT→LLM→TTS breakdown) · [`llm-offload`](https://github.com/oguzhanozfe/llm-offload) (quota-aware routing) · [`tr-extract-bench`](https://github.com/oguzhanozfe/tr-extract-bench) |
| **Agents & Applied NLP** | [`voice-support-agent`](https://github.com/oguzhanozfe/voice-support-agent) ([Holdout 7](https://github.com/oguzhanozfe/voice-support-agent/blob/HEAD/eval/HOLDOUT-7.md): 26/30 unseen tasks, 6.2 s p50) · [`customer-360-payments-lab`](https://github.com/oguzhanozfe/customer-360-payments-lab) · [`evidence-rag`](https://github.com/oguzhanozfe/evidence-rag) · [`tr-duzelt`](https://github.com/oguzhanozfe/tr-duzelt) (offline Turkish NLP: 77.5% fixed, 2.2% miscorrected vs 11.6% Zemberek) |
| **Player Data & Video AI** | [`replay-delta-lab`](https://github.com/oguzhanozfe/replay-delta-lab) ([Harbor Relay](https://oguzhanozfe.github.io/replay-delta-lab/): calibrated clocks + DINOv2) · [`interview-proofcut`](https://github.com/oguzhanozfe/interview-proofcut) ([Editing desk](https://oguzhanozfe.github.io/interview-proofcut/): on-device Whisper) · [`review-miner`](https://github.com/oguzhanozfe/review-miner) ([Patch reports](https://oguzhanozfe.github.io/review-miner/)) · [`store-listing-watch`](https://github.com/oguzhanozfe/store-listing-watch) · [`community-pulse`](https://github.com/oguzhanozfe/community-pulse) · [`ad-creative-lens`](https://github.com/oguzhanozfe/ad-creative-lens) · [`gdd-copilot`](https://github.com/oguzhanozfe/gdd-copilot) |
| **Distributed & Engine Systems** | [`paxos-arena`](https://github.com/oguzhanozfe/paxos-arena) (Go Multi-Paxos settlement sim; seeded chaos run: 67 crashes, 104 partitions, 0 invariant violations) · [`unity-blast-puzzle-demo`](https://github.com/oguzhanozfe/unity-blast-puzzle-demo) · [`unity-progression-systems-demo`](https://github.com/oguzhanozfe/unity-progression-systems-demo) · [`hr-crossroads-unity`](https://github.com/oguzhanozfe/hr-crossroads-unity) |

---

## Core Stack

`Rust` · `Go` · `Python` · `TypeScript` · `C# (Unity)` · `C++20 (Unreal Engine 5)` · `GDScript (Godot 4)` · `Three.js` · `MCP & Agent Security` · `LLM Evaluation` · `FFmpeg / Whisper / Local AI` · `Firebase / BigQuery SQL`

## How I Work

Every metric above includes its scope, sample size, and known failure cases — benchmarks are re-runnable on local hardware without paid API keys. I work extensively with coding agents; the tests, deterministic hashes, and held-out evaluations are there so you never have to take claims on trust.

<details>
<summary>50 interactive browser experiments · 25 demo workbenches &amp; 25 project studios</summary>

- [Browse all 25 interactive demo workbenches](https://github.com/oguzhanozfe?tab=repositories&q=topic%3Aai-demo-workbench) — highlights: [Sprite Atlas Audit](https://oguzhanozfe.github.io/sprite-atlas-audit/), [Funnel Friction Map](https://oguzhanozfe.github.io/funnel-friction-map/), [Jam Scope Solver](https://oguzhanozfe.github.io/jam-scope-solver/)
- [25 AI Project Studios catalog](AI-STUDIOS.md) — highlights: [Quest Continuity Studio](https://github.com/oguzhanozfe/quest-continuity-studio), [Caption Reflow Studio](https://oguzhanozfe.github.io/caption-reflow-studio/), [Tilemap Route Studio](https://oguzhanozfe.github.io/tilemap-route-studio/)

</details>
