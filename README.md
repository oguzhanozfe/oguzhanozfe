<p align="center">
  <img src="./assets/hero-banner.jpg" width="100%" alt="Oğuzhan Özdemir — Game Systems, Applied AI & Distributed Engineering" />
</p>

# Oğuzhan Özdemir

**I ship games, and I build AI systems whose failures you can measure.**

Technical Product Owner & AI Engineer in Istanbul. I led a five-person team through **Ball Match**'s soft launch (**~44% D1 retention**, PH/ID) at Woofy Games, built C++/Unreal autonomous-vehicle simulations at ADASTEC, and co-founded **Limina Games** — where two VR titles I worked on (*Grill on Wheels* and *Viral Descent*) generated **~$300K in player spending** on the Meta Quest Store.

[Portfolio](https://oguzhan-ozdemir.vercel.app/) · [Résumé](https://oguzhan-ozdemir.vercel.app/resume.html) · [LinkedIn](https://www.linkedin.com/in/oguzhanozfe/) · [Ball Match (iOS)](https://apps.apple.com/app/id6760407545) · [Ball Match (Android)](https://play.google.com/store/apps/details?id=com.woofygames.ballmatch)

---

## Live Showcases

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://oguzhanozfe.github.io/forge-ecs-sim/">
        <img src="https://raw.githubusercontent.com/oguzhanozfe/forge-ecs-sim/main/assets/demo.gif" width="100%" alt="forge-ecs-sim live Rust ECS and rollback visualizer" />
      </a><br />
      <a href="https://github.com/oguzhanozfe/forge-ecs-sim"><strong><code>forge-ecs-sim</code></strong></a> · Rust<br />
      <sub>25k entities in 5.10 ms · 38 tests · <a href="https://oguzhanozfe.github.io/forge-ecs-sim/">Live Demo ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/oguzhanozfe/aegis-llm-gateway">
        <img src="https://raw.githubusercontent.com/oguzhanozfe/aegis-llm-gateway/main/assets/banner.jpg" width="100%" alt="aegis-llm-gateway Go AI router and security proxy" />
      </a><br />
      <a href="https://github.com/oguzhanozfe/aegis-llm-gateway"><strong><code>aegis-llm-gateway</code></strong></a> · Go<br />
      <sub>44.5 ns breaker · P=1.00/R=1.00 warn+block (n=70) · <a href="https://github.com/oguzhanozfe/aegis-llm-gateway">Source ↗</a></sub>
    </td>
    <td align="center" width="33%">
      <a href="https://oguzhanozfe.github.io/multi-engine-showcase/">
        <img src="https://raw.githubusercontent.com/oguzhanozfe/multi-engine-showcase/main/assets/demo.gif" width="100%" alt="multi-engine-showcase live Three.js 3D tactical arena" />
      </a><br />
      <a href="https://github.com/oguzhanozfe/multi-engine-showcase"><strong><code>multi-engine-showcase</code></strong></a> · 4 Engines<br />
      <sub>Unity · UE5 C++20 · Godot 4 · TS · <a href="https://github.com/oguzhanozfe/multi-engine-showcase/blob/main/docs/PRODUCTION_CASE_STUDY.md">Case Study ↗</a></sub>
    </td>
  </tr>
</table>

---

## Flagship Systems & Applied AI

| Project | Stack | What it solves | Verifiable evidence |
| --- | --- | --- | --- |
| [**`agent-evals`**](https://github.com/oguzhanozfe/agent-evals) | Python · CI | Repeated-trial harness for tool-calling LLM agents; exposes flaky behavior and fails CI on regressions | [Live report](https://oguzhanozfe.github.io/agent-evals/) · 93% `pass^3` across 15 recorded scenarios (1 flaky) |
| [**`mcp-firewall`**](https://github.com/oguzhanozfe/mcp-firewall) | Python · Security | Stdio policy proxy for MCP: tool/arg allowlists, rate limits, secret redaction, audit logs & prompt-injection guard | [Proxy demo](https://oguzhanozfe.github.io/mcp-firewall/) · regex lane `0.90` precision / `0.66` recall on 160 held-out items |
| [**`forge-ecs-sim`**](https://github.com/oguzhanozfe/forge-ecs-sim) | **Rust** · Canvas | Zero-dependency archetype ECS (`#![forbid(unsafe_code)]`), CSR spatial hash, binary snapshots, delta+RLE rollback netcode & `--replay-verify` | [Live demo](https://oguzhanozfe.github.io/forge-ecs-sim/) · **25,000 entities in 5.10 ms** (3.3× 60 FPS headroom) · **38/38 tests** · `2.04×` delta+RLE |
| [**`aegis-llm-gateway`**](https://github.com/oguzhanozfe/aegis-llm-gateway) | **Go** · Prometheus | Zero-dependency LLM router: EWMA/hedged routing, circuit breakers, sliding-window limiter, W3C `traceparent`, TC/IBAN/JWT/AWS PII guard & SSE metering | CI `-race` green · **44.5 ns** breaker · `P=1.00 / R=1.00` warn+block & `P=1.00 / R=0.83` block (**n=70**: 35 attack, 35 benign) |
| [**`multi-engine-showcase`**](https://github.com/oguzhanozfe/multi-engine-showcase) | **TS / Three.js** · C# · C++20 · GDScript | Identical deterministic squad steering, formations (`Line`/`Wedge`/`Flank`), cover & suppression across 4 engines + [production case study](https://github.com/oguzhanozfe/multi-engine-showcase/blob/main/docs/PRODUCTION_CASE_STUDY.md) | [Live 3D sandbox](https://oguzhanozfe.github.io/multi-engine-showcase/) · Unity `10/10` · UE5 C++20 `-Werror` `9/9` · Godot 4 validator · parity `≤ 3.35e-5` |
| [**`fm-career-mcp`**](https://github.com/oguzhanozfe/fm-career-mcp) | **Go** · MCP | Local Football Manager MCP server for scouting, tactics, staff & opt-in FM27 edits | **132 binary downloads** (`v0.8.0` GitHub release) |

---

## Open-Source Contributions

| Repository | Ecosystem | Pull Request | Impact |
| --- | --- | --- | --- |
| **`awslabs/cli-agent-orchestrator`** (2.1K★) | Python · AI Agents | [PR #2243](https://github.com/awslabs/cli-agent-orchestrator/pull/2243) (**Merged** ✅) | Strict session existence & post-close verification in `HerdrBackend`; all 4 review-panel findings addressed (`#2241`) |
| **`gin-gonic/gin`** (89.9K★) | Go · Web Framework | [PR #5125](https://github.com/gin-gonic/gin/pull/5125) (Open · 27/27 CI ✓) | Defers unused `Allow` slice on 404s with `HandleMethodNotAllowed` (`96.3 ns / 48 B / 1 alloc` → **`82.8 ns / 0 B / 0 alloc`**; Fixes #5123) |
| **`iced-rs/iced`** (32.4K★) | Rust · WGPU Graphics | [PR #3608](https://github.com/iced-rs/iced/pull/3608) (Open) | Snaps quad edges before shadow expansion in `solid.wgsl` & `gradient.wgsl` with GPU-rendered regression test (Fixes #3555) |
| **`rs/zerolog`** (12.6K★) | Go · Structured Logging | [PR #909](https://github.com/rs/zerolog/pull/909) (Open) | Fast-paths plain ASCII runs after JSON escapes (**−69%** `EncodingFirst`, **−32%** `EncodingMiddle`, `0 alloc`; Fixes #907) |
| **`rehan-remade/universal-modder`** (10.4K★) | Python · Game Dev / AI | [PR #596](https://github.com/rehan-remade/universal-modder/pull/596) (Open) | Routes `um fal sprite` on `openai/gpt-image-2` through `rmbg` cutout to avoid HTTP 422 (Fixes #593; 268 tests passing) |
| **`rust-windowing/winit`** (6.4K★) | Rust · Windowing / Win32 | [PR #4983](https://github.com/rust-windowing/winit/pull/4983) (Open · 48/48 CI ✓) | Handles `CoInitializeEx` failures and wraps taskbar COM pointers in RAII guards with drop-order guarantee (Fixes #4936) |
| **`dagucloud/dagu`** (5.0K★) | Go · AI Agent / MCP | [PR #6161](https://github.com/dagucloud/dagu/pull/6161) (Open) | Resolves Pi's sanitized/hashed CLI tool names on refused MCP DAG calls (`#6151`; 9 new subtests + `go vet` clean) |
| **`runkids/skillshare`** (4.0K★) | Go · MCP / Skills CLI | [PR #2481](https://github.com/runkids/skillshare/pull/2481) (Open) | Preserves branch/tag/commit refs for Gitea, Codeberg & GitHub Enterprise folder links (`#1766`; 12 subtests) |
| **`ekristen/aws-nuke`** (1.4K★) | Go · DevOps CLI | [PR #1105](https://github.com/ekristen/aws-nuke/pull/1105) (Open) | Preserves user-facing run output under `--log-level warn/error` across standard/kv/json formats (Fixes #623) |
| **`cBournhonesque/lightyear`** (1.3K★) | Rust · Bevy Netcode | [PR #1873](https://github.com/cBournhonesque/lightyear/pull/1873) (Open) | Clamps negative `TickDelta::to_duration` to `Duration::ZERO` instead of panicking (`#1834`; 45/45 tests passing) |

---

## CV Mapping · Game Intelligence, Agents & Systems

| Domain | Repositories & Evidence |
| --- | --- |
| **LLM Evaluation & Safety** | [`cheapest-lane-bench`](https://github.com/oguzhanozfe/cheapest-lane-bench) · [`claude-code-guardrails`](https://github.com/oguzhanozfe/claude-code-guardrails) · [`voice-latency-lab`](https://github.com/oguzhanozfe/voice-latency-lab) · [`llm-offload`](https://github.com/oguzhanozfe/llm-offload) · [`tr-extract-bench`](https://github.com/oguzhanozfe/tr-extract-bench) |
| **Agents & Applied NLP** | [`voice-support-agent`](https://github.com/oguzhanozfe/voice-support-agent) ([Holdout 7](https://github.com/oguzhanozfe/voice-support-agent/blob/HEAD/eval/HOLDOUT-7.md): 26/30 unseen tasks) · [`customer-360-payments-lab`](https://github.com/oguzhanozfe/customer-360-payments-lab) · [`evidence-rag`](https://github.com/oguzhanozfe/evidence-rag) · [`tr-duzelt`](https://github.com/oguzhanozfe/tr-duzelt) (77.5% fixed, 2.2% miscorrected vs 11.6% Zemberek) |
| **Player Data & Video AI** | [`replay-delta-lab`](https://github.com/oguzhanozfe/replay-delta-lab) ([Harbor Relay](https://oguzhanozfe.github.io/replay-delta-lab/)) · [`interview-proofcut`](https://github.com/oguzhanozfe/interview-proofcut) ([Editing desk](https://oguzhanozfe.github.io/interview-proofcut/)) · [`review-miner`](https://github.com/oguzhanozfe/review-miner) · [`store-listing-watch`](https://github.com/oguzhanozfe/store-listing-watch) · [`community-pulse`](https://github.com/oguzhanozfe/community-pulse) · [`ad-creative-lens`](https://github.com/oguzhanozfe/ad-creative-lens) · [`gdd-copilot`](https://github.com/oguzhanozfe/gdd-copilot) |
| **Distributed & Engine Systems** | [`paxos-arena`](https://github.com/oguzhanozfe/paxos-arena) (Go Multi-Paxos: 67 crashes, 104 partitions, 0 violations; `3.3 µs` 3-node / `6.0 µs` 5-node round) · [`unity-blast-puzzle-demo`](https://github.com/oguzhanozfe/unity-blast-puzzle-demo) · [`unity-progression-systems-demo`](https://github.com/oguzhanozfe/unity-progression-systems-demo) · [`hr-crossroads-unity`](https://github.com/oguzhanozfe/hr-crossroads-unity) |

---

## Core Stack & Workflow

`Rust` · `Go` · `Python` · `TypeScript` · `C# (Unity)` · `C++20 (Unreal Engine 5)` · `GDScript (Godot 4)` · `Three.js` · `MCP & Agent Security` · `LLM Evaluation` · `FFmpeg / Whisper / Local AI` · `Firebase / BigQuery SQL`

Every metric above includes its scope, sample size, and known failure cases — benchmarks are re-runnable locally without paid API keys. I work extensively with coding agents; the tests, deterministic hashes, and held-out evaluations are there so you never have to take claims on trust.

<details>
<summary>Selected interactive browser demos (6 curated tools)</summary>

- **Game production:** [Sprite Atlas Audit](https://oguzhanozfe.github.io/sprite-atlas-audit/) · [Jam Scope Solver](https://oguzhanozfe.github.io/jam-scope-solver/) · [Quest Continuity Studio](https://github.com/oguzhanozfe/quest-continuity-studio) · [Tilemap Route Studio](https://oguzhanozfe.github.io/tilemap-route-studio/)
- **Product & media:** [Funnel Friction Map](https://oguzhanozfe.github.io/funnel-friction-map/) · [Caption Reflow Studio](https://oguzhanozfe.github.io/caption-reflow-studio/)

</details>
