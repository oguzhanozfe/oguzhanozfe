<p align="center">
  <img src="./assets/hero-banner.jpg" width="100%" alt="Oğuzhan Özdemir — Game Systems, Applied AI & Distributed Engineering" />
</p>

# Oğuzhan Özdemir

**I ship games, and I build AI systems whose failures you can measure.**

Technical Product Owner & AI Engineer in Istanbul. I led a five-person team through **Ball Match**'s soft launch (**~44% D1 retention**, PH/ID) at Woofy Games, built C++/Unreal autonomous-vehicle simulations at ADASTEC, and co-founded **Limina Games** — where two VR titles I worked on (*Grill on Wheels* and *Viral Descent*) generated **~$300K in player spending** on the Meta Quest Store.

[Portfolio](https://oguzhan-ozdemir.vercel.app/) · [Résumé](https://oguzhan-ozdemir.vercel.app/resume.html) · [Ball Match Case Study](./docs/ball-match-case-study.md) · [LinkedIn](https://www.linkedin.com/in/oguzhanozfe/) · [Ball Match (iOS)](https://apps.apple.com/app/id6760407545) · [Ball Match (Android)](https://play.google.com/store/apps/details?id=com.woofygames.ballmatch)

---

## Live Showcases

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://oguzhanozfe.github.io/forge-ecs-sim/">
        <img src="https://raw.githubusercontent.com/oguzhanozfe/forge-ecs-sim/main/assets/demo.gif" width="100%" alt="forge-ecs-sim live Rust ECS and rollback visualizer" />
      </a><br />
      <a href="https://github.com/oguzhanozfe/forge-ecs-sim"><strong><code>forge-ecs-sim</code></strong></a> · Rust · <a href="https://github.com/oguzhanozfe/forge-ecs-sim/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
      <sub>25k entities in 5.10 ms · 38 tests · <a href="https://oguzhanozfe.github.io/forge-ecs-sim/">Live Demo ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/oguzhanozfe/aegis-llm-gateway">
        <img src="https://raw.githubusercontent.com/oguzhanozfe/aegis-llm-gateway/main/assets/banner.jpg" width="100%" alt="aegis-llm-gateway Go AI router and security proxy" />
      </a><br />
      <a href="https://github.com/oguzhanozfe/aegis-llm-gateway"><strong><code>aegis-llm-gateway</code></strong></a> · Go · <a href="https://github.com/oguzhanozfe/aegis-llm-gateway/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
      <sub>44.5 ns breaker · held-out n=100 eval · <a href="https://github.com/oguzhanozfe/aegis-llm-gateway/blob/main/docs/EVALUATION.md">Eval Report ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://oguzhanozfe.github.io/multi-engine-showcase/">
        <img src="https://raw.githubusercontent.com/oguzhanozfe/multi-engine-showcase/main/assets/demo.gif" width="100%" alt="multi-engine-showcase live Three.js 3D tactical arena" />
      </a><br />
      <a href="https://github.com/oguzhanozfe/multi-engine-showcase"><strong><code>multi-engine-showcase</code></strong></a> · 4 Engines · <a href="https://github.com/oguzhanozfe/multi-engine-showcase/releases/tag/v1.0.0"><code>v1.0.0</code></a><br />
      <sub>Unity · UE5 C++20 · Godot 4.3 · TS · <a href="https://github.com/oguzhanozfe/multi-engine-showcase/blob/main/docs/PRODUCTION_CASE_STUDY.md">Case Study ↗</a></sub>
    </td>
  </tr>
</table>

---

## Flagship Systems & Applied AI

| Project | Stack | What it solves | Verifiable evidence |
| --- | --- | --- | --- |
| [**`agent-evals`**](https://github.com/oguzhanozfe/agent-evals) | Python · CI | Repeated-trial harness for tool-calling LLM agents; exposes flaky behavior and fails CI on regressions | [Live report](https://oguzhanozfe.github.io/agent-evals/) · `93%` `pass^3` across 15 recorded scenarios (1 flaky) · 49/49 tests |
| [**`mcp-firewall`**](https://github.com/oguzhanozfe/mcp-firewall) | Python · Security | Stdio policy proxy for MCP: tool/arg allowlists, rate limits, secret redaction & prompt-injection guard | [Proxy demo](https://oguzhanozfe.github.io/mcp-firewall/) · held-out `n=160` regex `0.90` P / `0.66` R (`6/80` FP) · 60/60 tests |
| [**`fm-career-mcp`**](https://github.com/oguzhanozfe/fm-career-mcp) | **Go** · MCP | Local Football Manager MCP server for scouting, tactics, staff & opt-in FM27 edits | **138 binary downloads** (`v0.8.0`, +39 checksums) · CI `-race` green (`19/19` tests) |
| [**`forge-ecs-sim`**](https://github.com/oguzhanozfe/forge-ecs-sim) | **Rust** · Canvas | Zero-dependency archetype ECS (`#![forbid(unsafe_code)]`), CSR spatial hash, delta+RLE rollback & `--replay-verify` | [`v1.0.0` release](https://github.com/oguzhanozfe/forge-ecs-sim/releases/tag/v1.0.0) · **25k entities in 5.10 ms** · `38/38` tests · `2.04×` delta+RLE |
| [**`aegis-llm-gateway`**](https://github.com/oguzhanozfe/aegis-llm-gateway) | **Go** · Prometheus | Zero-dep LLM router: EWMA/hedged routing, circuit breakers, sliding-window limiter, W3C `traceparent`, PII & SSE metering | [`v1.0.0` release](https://github.com/oguzhanozfe/aegis-llm-gateway/releases/tag/v1.0.0) · CI `-race` · **held-out `n=100`** Warn+Block `P=0.941 / R=0.320`, `FPR=0.020` (1/50) |
| [**`multi-engine-showcase`**](https://github.com/oguzhanozfe/multi-engine-showcase) | **TS** · C# · C++20 · GDScript | Deterministic-seed squad steering, formations (`Line`/`Wedge`/`Flank`), cover & suppression across 4 engines + [case study](https://github.com/oguzhanozfe/multi-engine-showcase/blob/main/docs/PRODUCTION_CASE_STUDY.md) | [`v1.0.0` release](https://github.com/oguzhanozfe/multi-engine-showcase/releases/tag/v1.0.0) · Real **Godot 4.3 headless** + UE5 C++20 + Unity C# + TS CI · 10-tick stride (`ε=1e-4`): `Δ ≤ 5.74e-6` Godot, `≤ 1.01e-5` UE5, `≤ 3.35e-5` TS |

> **Why Aegis reports `R=0.320` on held-out `n=100`:** That untouched regex run (vs `1.00/1.00` on dev `n=70`) shows empirically why deterministic heuristics belong in Lane 1 (~46 µs pre-filter) and semantic attacks need a Lane 2 LLM judge — see [`docs/EVALUATION.md`](https://github.com/oguzhanozfe/aegis-llm-gateway/blob/main/docs/EVALUATION.md). Note on `multi-engine-showcase`: discrete states match 100% across all 4 engines within `ε=1e-4`; in `seed4042`, Unity's final float32 checksum differs (`8006af2a` vs `b17d5941`).

---

## Open-Source Contributions

| Repository | Ecosystem | Pull Request | Impact |
| --- | --- | --- | --- |
| **`awslabs/cli-agent-orchestrator`** (2.1K★) | Python · AI Agents | [PR #2243](https://github.com/awslabs/cli-agent-orchestrator/pull/2243) (**Merged** ✅) | Strict session existence & post-close checks in `HerdrBackend`; all 4 review findings resolved (`#2241`; 34 pass / 14 skip / 1 neutral) |
| **`gin-gonic/gin`** (89.9K★) | Go · Web Framework | [PR #5125](https://github.com/gin-gonic/gin/pull/5125) (Open · 27/27 CI ✓) | Defers unused `Allow` slice on 404s (`96.3 ns / 48 B / 1 alloc` → **`82.8 ns / 0 B / 0 alloc`**; Codecov 100%; Fixes #5123) |
| **`rust-windowing/winit`** (6.4K★) | Rust · Win32 | [PR #4983](https://github.com/rust-windowing/winit/pull/4983) (Open · 48/48 CI ✓) | Handles `CoInitializeEx` errors & wraps taskbar COM pointers in RAII guards with drop-order guarantee (Fixes #4936) |
| **`dagucloud/dagu`** (5.0K★) | Go · AI Agent / MCP | [PR #6161](https://github.com/dagucloud/dagu/pull/6161) (Open · 3 pass / 1 neutral) | Resolves Pi's sanitized/hashed CLI tool names on refused MCP DAG calls (`#6151`; bot review Greptile **5/5**, 9 new subtests) |
| **`runkids/skillshare`** (4.0K★) | Go · MCP / Skills CLI | [PR #2481](https://github.com/runkids/skillshare/pull/2481) (Open · 7 pass / 4 skip) | Preserves branch/tag/commit refs for Gitea, Codeberg & GitHub Enterprise folder links (`#1766`; 12 subtests) |

<details>
<summary>5 additional open PRs (Rust · Go · Python — awaiting maintainer CI/review)</summary>

- **`iced-rs/iced`** (32.4K★) — [PR #3608](https://github.com/iced-rs/iced/pull/3608): WGSL pixel-grid snapping before shadow expansion (`#3555`) with GPU regression test.
- **`rs/zerolog`** (12.6K★) — [PR #909](https://github.com/rs/zerolog/pull/909): ASCII scan fast-path after JSON escapes (**−69%** `EncodingFirst`, **−32%** `EncodingMiddle`, `0 alloc`; `#907`).
- **`rehan-remade/universal-modder`** (10.4K★) — [PR #596](https://github.com/rehan-remade/universal-modder/pull/596): Routes `um fal sprite` on `openai/gpt-image-2` through `rmbg` cutout (`#593`; 268 tests passing).
- **`ekristen/aws-nuke`** (1.4K★) — [PR #1105](https://github.com/ekristen/aws-nuke/pull/1105): Preserves user-facing output under `--log-level warn/error` (`#623`; positive maintainer reply).
- **`cBournhonesque/lightyear`** (1.3K★) — [PR #1873](https://github.com/cBournhonesque/lightyear/pull/1873): Clamps negative `TickDelta::to_duration` to `Duration::ZERO` (`#1834`; 45/45 tests passing).

</details>

---

## Core Stack & Verification Philosophy

`Rust` · `Go` · `Python` · `TypeScript` · `C# (Unity)` · `C++20 (Unreal Engine 5)` · `GDScript (Godot 4)` · `Three.js` · `MCP & Agent Security` · `LLM Evaluation` · `FFmpeg / Whisper / Local AI` · `Firebase / BigQuery SQL`

Every open-source benchmark above includes its scope, sample size, and known failure cases (re-runnable locally without paid keys); commercial studio outcomes (`~44% D1` PH/ID soft launch, `~$300K` Quest Store) reflect public scope with exact cohort and internal company figures withheld under NDA.

<details>
<summary>Full CV repository map (applied AI, player data, distributed & Unity systems)</summary>

| Domain | Repositories & Evidence |
| --- | --- |
| **LLM Evaluation & Safety** | [`cheapest-lane-bench`](https://github.com/oguzhanozfe/cheapest-lane-bench) · [`claude-code-guardrails`](https://github.com/oguzhanozfe/claude-code-guardrails) · [`voice-latency-lab`](https://github.com/oguzhanozfe/voice-latency-lab) · [`llm-offload`](https://github.com/oguzhanozfe/llm-offload) · [`tr-extract-bench`](https://github.com/oguzhanozfe/tr-extract-bench) |
| **Agents & Applied NLP** | [`voice-support-agent`](https://github.com/oguzhanozfe/voice-support-agent) ([Holdout 7](https://github.com/oguzhanozfe/voice-support-agent/blob/HEAD/eval/HOLDOUT-7.md): 26/30 unseen tasks, 72/72 tests) · [`customer-360-payments-lab`](https://github.com/oguzhanozfe/customer-360-payments-lab) · [`evidence-rag`](https://github.com/oguzhanozfe/evidence-rag) · [`tr-duzelt`](https://github.com/oguzhanozfe/tr-duzelt) (MIT · 77.5% fixed, 2.2% miscorrected vs 11.6% Zemberek · 41/41 pytest) |
| **Player Data & Video AI** | [`replay-delta-lab`](https://github.com/oguzhanozfe/replay-delta-lab) ([Demo](https://oguzhanozfe.github.io/replay-delta-lab/)) · [`interview-proofcut`](https://github.com/oguzhanozfe/interview-proofcut) ([Demo](https://oguzhanozfe.github.io/interview-proofcut/)) · [`review-miner`](https://github.com/oguzhanozfe/review-miner) (86/86 verified quotes) · [`store-listing-watch`](https://github.com/oguzhanozfe/store-listing-watch) · [`community-pulse`](https://github.com/oguzhanozfe/community-pulse) · [`ad-creative-lens`](https://github.com/oguzhanozfe/ad-creative-lens) · [`gdd-copilot`](https://github.com/oguzhanozfe/gdd-copilot) |
| **Distributed & Engine Systems** | [`paxos-arena`](https://github.com/oguzhanozfe/paxos-arena) (Go Multi-Paxos: 67 crashes, 104 partitions, 0 violations; `3.3 µs` 3-node / `6.0 µs` 5-node round) · [`unity-blast-puzzle-demo`](https://github.com/oguzhanozfe/unity-blast-puzzle-demo) · [`unity-progression-systems-demo`](https://github.com/oguzhanozfe/unity-progression-systems-demo) · [`hr-crossroads-unity`](https://github.com/oguzhanozfe/hr-crossroads-unity) |

</details>

<details>
<summary>Selected interactive browser demos (6 curated tools)</summary>

- **Game production:** [Sprite Atlas Audit](https://oguzhanozfe.github.io/sprite-atlas-audit/) · [Jam Scope Solver](https://oguzhanozfe.github.io/jam-scope-solver/) · [Quest Continuity Studio](https://github.com/oguzhanozfe/quest-continuity-studio) · [Tilemap Route Studio](https://oguzhanozfe.github.io/tilemap-route-studio/)
- **Product & media:** [Funnel Friction Map](https://oguzhanozfe.github.io/funnel-friction-map/) · [Caption Reflow Studio](https://oguzhanozfe.github.io/caption-reflow-studio/)

</details>
