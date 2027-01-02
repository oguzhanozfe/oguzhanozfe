# Ball Match — Shipped Product & Engineering Case Study

> **Public Disclosure Boundary:** This case study contains **only publicly disclosed information** about my role, scope, stack, and soft-launch headline retention (~44% D1). Exact cohort sizes, install counts, ad spend, ARPDAU, conversion rates, internal A/B test uplift figures, event schemas, BigQuery SQL, Firestore structures, and proprietary Woofy Games code or architecture details are withheld under NDA.

---

## 1. Context, Role & Public Disclosure Boundary

**Ball Match** is a sliding-ball mobile puzzle game for iOS and Android developed at **Woofy Games**. I joined as **Product Owner & Lead Developer** (Aug 2025 – Aug 2026), leading a five-person team through soft launch in the Philippines and Indonesia while remaining hands-on in both the Unity client and TypeScript/Firebase backend.

| Dimension | Publicly disclosed scope |
| --- | --- |
| **Product** | Ball Match — sliding-ball puzzle game (iOS & Android) |
| **Studio** | Woofy Games |
| **Role** | Product Owner & Lead Developer |
| **Timeline** | Aug 2025 – Aug 2026 |
| **Soft-Launch Markets** | Philippines & Indonesia |
| **Team** | 5 direct reports (sprint planning, release ownership, hands-on IC delivery) |
| **Headline Signal** | ~44% D1 retention in soft launch |
| **Client Stack** | Unity / C# (modular, event-driven runtime) |
| **Backend Stack** | TypeScript, Firebase Functions, Firestore transactions |
| **Analytics Stack** | 40+ events across Firebase, GameAnalytics, and BigQuery SQL |
| **Store Links** | [App Store (`id6760407545`)](https://apps.apple.com/app/id6760407545) · [Google Play (`com.woofygames.ballmatch`)](https://play.google.com/store/apps/details?id=com.woofygames.ballmatch) |

Exact sample sizes, paid-acquisition budgets, monetization metrics, and unshipped roadmap experiments are intentionally omitted. The focus below is on how product decisions, analytics hygiene, and backend reliability worked together in a shipped soft-launch loop.

---

## 2. Dual-Hat Operating Model (Product Owner × Lead Dev)

At a small soft-launch team size, separating product ownership from technical leadership introduces handoff latency you can rarely afford. Running both roles simultaneously—owning sprint planning, release priorities, and five direct reports alongside hands-on Unity and Firebase engineering—created sharp advantages and equally real failure modes.

### Where the dual hat accelerated delivery

- **Shorter spec-to-build loops:** Feature framing, edge-case scoping, and implementation tradeoffs happened in the same room instead of bouncing between tickets. When a tuning or UI change needed a small client refactor to stay clean, we could make that call immediately.
- **Telemetry designed alongside code:** Because I wrote analytics investigations *and* reviewed client/backend changes, event definitions were treated as part of a feature's definition of done rather than a post-hoc request tacked on before submission.
- **Faster release triage:** When an issue surfaced in soft launch, I could move straight from cohort anomaly to code-level reproduction, fix validation, and release sequencing without waiting for an external translation layer.
- **Honest sprint commitments:** Balancing product urgency against actual runtime and backend debt prevented the classic pattern of stacking monetization experiments on top of unstable client builds.

### Where it created bottlenecks

- **Context switching tax:** Alternating between product prioritization, 1:1/sprint coordination, and deep debugging fractured focus blocks. Unplanned live-build investigations routinely displaced strategic planning.
- **Review and decision concentration:** Holding both product acceptance and lead-dev review authority made it too easy to become the single queue through which both PRs and tuning calls had to pass.
- **Delegation friction:** On tight release cycles, the fastest short-term move is often to fix a bug personally—which solves today's build while slowing the team's long-term familiarity with core runtime and backend paths.

The mitigation that mattered most was forcing explicit boundaries inside each sprint: keeping core runtime flows modular and event-driven so contributors could work in isolated areas, writing down acceptance criteria before implementation started, and reserving hands-on coding primarily for high-leverage backend, telemetry, and release-blocking paths.

| Ritual / Seam | Owner & Focus | Guardrail against bottlenecking |
| --- | --- | --- |
| **Sprint scoping** | Align product goals against runtime, backend, and analytics debt | Cap WIP per release so stabilization and telemetry never get crowded out by experiments |
| **PR & design review** | Check modularity, event emission, and error-handling edges | Separate product-acceptance sign-off from line-level code style feedback |
| **Soft-launch triage** | Move from cohort anomaly to root-cause diagnosis and validation | Require reproducible steps and version slicing before changing live gameplay tuning |
| **Release validation** | Verify gameplay, economy, purchase flow, and telemetry together | Treat missing or duplicated events as release-blocking bugs alongside crashes |

---

## 3. 40+ Event Analytics & Funnel Triage Loop

Soft-launch telemetry covered **40+ events** spanning onboarding, core loop actions, progression, hints, rewarded ads, and purchases, analyzed across **Firebase**, **GameAnalytics**, and **BigQuery SQL**.

The single most expensive mistake in soft-launch analytics is reacting to a chart before proving the chart is trustworthy. A sudden step-down in a funnel or a spike in retries can mean a difficulty wall—or it can mean a build renamed a parameter, double-fired an event on reconnect, dropped a batch on a flaky network, or mixed two app versions in one cohort view.

```mermaid
flowchart TD
  A["Client & Backend Events (40+ events)"] --> B["Ingest: Firebase & GameAnalytics"]
  B --> C["BigQuery SQL: Funnel & Cohort Slice"]
  C --> D{"Data-quality check passed?"}
  D -- "No: duplicate, missing, or version skew" --> E["Isolate Instrumentation Drift"]
  E --> F["Patch Event Contract & Re-validate Build"]
  F --> A
  D -- "Yes: clean signal across sources" --> G["Localize Drop: Onboarding, Level, Hint, or Monetization"]
  G --> H["Hypothesis: Gameplay, UX, Economy, or Bug Fix"]
  H --> I["Bounded Release / A/B Experiment"]
  I --> C
```

### Architecture boundary (high-level, NDA-safe)

```mermaid
flowchart LR
  subgraph Client["Unity / C# Client"]
    UI["Gameplay, Hints & Store UI"]
    RT["Modular Event-Driven Runtime"]
    UI <--> RT
  end
  subgraph Backend["TypeScript / Firebase"]
    FN["Firebase Functions (Auth + Verification)"]
    FS["Firestore Transactions"]
    CRON["Scheduled Work"]
    FN --> FS
    CRON --> FS
  end
  subgraph Telemetry["Analytics & SQL"]
    FB["Firebase"]
    GA["GameAnalytics"]
    BQ["BigQuery SQL"]
    FB --> BQ
    GA --> BQ
  end
  RT -- "Authenticated calls + bounded retries" --> FN
  RT -- "40+ events" --> FB
  RT -- "40+ events" --> GA
  FN -- "Verified outcome events" --> FB
```

### Separating instrumentation drift from real player behavior

Before treating a funnel dip as a design problem, triage followed a strict order of operations:

1. **Cross-source sanity check:** Compare directional consistency between Firebase, GameAnalytics, and BigQuery slices. Disagreement between tools almost always points to pipeline lag, deduplication differences, or client-side firing order rather than a sudden shift in player psychology.
2. **Version and platform slicing:** Split cohorts by app version and OS so a regression introduced in one binary or store build is never averaged into a baseline cohort.
3. **Anomaly fingerprinting:** Check for impossible sequences (for example, completion without start, repeated identical timestamps, or sudden event-rate cliffs immediately following a release) to catch duplicate firing and missing triggers early.
4. **Only then, product diagnosis:** Once the signal survived data-quality checks, investigate whether the drop stemmed from difficulty pacing, unclear affordance, hint timing, economy friction, or a genuine runtime bug.

This discipline kept the team from burning sprint capacity "rebalancing" levels whose only real problem was a broken telemetry hook—and ensured real friction points received focused, testable fixes.

---

## 4. Progression, Contextual Hints & Economy Trade-Offs

In a mobile puzzle game, **retention and monetization pull on the exact same levers**. Friction encourages players to engage with hints, rewarded ads, or IAP—but slightly too much friction, or friction introduced before the player feels competent, converts directly into early churn.

### Difficulty pacing and readability

- **Earned challenge vs. unfair walls:** Early progression has to build mastery of the sliding-ball mechanic before layering complexity. Funnel analysis helped identify where difficulty escalated faster than player comprehension versus where a board was simply asking for an extra move or cleaner visual signposting.
- **Avoiding blind global tuning:** A drop in a single stage can come from layout clarity, move budget, or input ergonomics—not just raw difficulty. Treating progression as a pacing curve rather than isolated levels helped avoid whiplash fixes that trivialized later boards.

### Contextual hints

- **Timing over volume:** Showing hints too early robs players of the "aha" moment that makes a puzzle game sticky; showing them too late lets frustration turn into a session exit. Contextual hints aim to surface a nudge only when player behavior indicates stall or confusion.
- **Protecting tutorial flow:** Onboarding works better when players solve simple boards themselves and encounter contextual help only as a safety net, keeping the interface legible without walls of text.

### Economy, rewarded ads & IAP sinks

- **Meaningful value, not forced stops:** Rewarded ads and IAP sinks need to feel like fair options that extend momentum when a player chooses to continue or wants help—not as mandatory gates blocking routine play.
- **Keeping sources and sinks coherent:** Every currency grant, hint, or bonus placement interacts with the rest of the economy. When sources run too loose, sinks lose meaning and IAP feels unnecessary; when sinks run too tight, non-paying players stall out and D1 suffers.
- **Bounded experiments:** Rather than bundling difficulty tweaks, hint changes, and economy adjustments into a single soft-launch release, we favored scoped A/B tests and focused release diffs so cause and effect stayed interpretable against our analytics workflow.

### Decision framework for tuning changes

When evaluating a progression or monetization change during soft launch, the team weighed four questions in order:

1. **Is the telemetry clean for this exact app version and platform?** If not, pause tuning and fix instrumentation first.
2. **Does the issue hurt first-session comprehension or late-session momentum?** Confusion on core mechanics calls for readability or contextual-hint adjustments; exhaustion after fair play points toward pacing or economy sinks.
3. **What is the downstream economy blast radius?** Changing one hint cost, ad placement, or reward grant shifts player behavior across multiple subsequent sessions and must be reviewed against both retention and monetization goals.
4. **Can we isolate and revert the change cleanly?** Keeping changes scoped to focused releases or bounded experiments protects the team's ability to explain what moved the needle.

---

## 5. Backend Reliability on Flaky Mobile Networks

Soft launch in markets with variable mobile connectivity quickly exposes any backend that assumes a clean, single-shot HTTP request. Players background apps mid-checkout, switch between Wi-Fi and cellular, lose packets after the server commits but before the client receives `200 OK`, and tap buttons twice when a spinner stalls.

The backend layer used **TypeScript**, **Firebase Functions**, and **Firestore transactions** to keep player-critical state predictable under those conditions.

| Mechanism | Failure mode mitigated | Engineering trade-off |
| --- | --- | --- |
| **Authenticated workflows** | Unauthenticated writes or spoofed client calls touching player state or entitlements | Slightly higher request/onboarding ceremony; worth it to establish a clean trust boundary |
| **Firestore transactions** | Race conditions, partial updates, and lost updates from concurrent or retried requests | Contention retries under hot documents; requires keeping transaction payloads minimal |
| **Server-side purchase verification** | Forged receipts, unverified grants, and duplicate reward fulfillment after client timeouts | Extra verification latency during checkout; demands clear pending/recovery UX on the client |
| **Scheduled work** | Relying on an active client session to trigger periodic or deferred backend operations | Requires monitoring and idempotent handlers so overlapping or delayed runs stay safe |
| **Bounded retries & idempotency** | Duplicate rewards on retry, wedged states, or unbounded retry storms draining quota | Adds state/key tracking and explicit terminal failure handling instead of "retry forever" |

### Design principle: assume every call can happen twice or zero times

The practical rule across client-to-server workflows was straightforward:

- **Verify before mutating:** Never treat a client callback as proof of a completed store purchase. Run verification server-side and commit the resulting state inside a Firestore transaction.
- **Fail visibly, retry safely:** Unbounded retries mask real outages and amplify load during store or network hiccups. Capping retries and keeping mutations idempotent ensures that transient blips recover automatically while genuine failures surface cleanly for investigation.
- **Decouple periodic work:** Anything that does not need to block the player's current tap belongs in scheduled server-side work rather than fragile client timers.

In a live mobile game, boring backend reliability directly protects both player trust (never losing a paid or earned reward) and team velocity (less time untangling corrupted player records).

### Edge cases explicitly designed against

- **Double-tap / duplicate submit:** A player taps a purchase or claim button twice while waiting on a slow mobile connection. Authentication, idempotent handling, and transactional state checks prevent granting the same reward twice.
- **Commit succeeded, response lost:** The server commits a Firestore transaction right before the client loses connectivity. On retry or app restart, the client must converge on the authoritative server state rather than showing a false failure or overwriting progress.
- **Out-of-order or stale client state:** Backgrounded apps waking up after a version bump or extended pause reconcile against authenticated server state instead of assuming cached local data is authoritative.
- **Transient upstream hiccups:** Bounded retries with explicit terminal outcomes ensure temporary store or network errors recover cleanly without trapping devices in infinite request loops.

---

## 6. Retrospective — What I Would Change Next Time

Four honest lessons I would carry into the next shipped mobile product or technical-PO role:

1. **Automate event-schema contract checks before soft launch.** Manual cross-checks between Firebase, GameAnalytics, and BigQuery worked, but caught drift *after* a build reached players. Defining typed event contracts with automated smoke tests in CI would catch missing or malformed parameters before submission.
2. **Pre-register experiment scope and rollback criteria.** Under dual-hat delivery pressure, it is tempting to bundle "one more tweak" into a release. Stricter discipline—one primary hypothesis, explicit guardrails, and a clear rollback trigger—keeps post-release reads sharper and avoids ambiguous outcomes.
3. **Create earlier ownership seams inside a small team.** Even with five direct reports, concentrating too much PR review and release-triage context in one seat creates fragility. Delegating module ownership (specific gameplay subsystems, telemetry validation, or release checklists) earlier builds redundancy without sacrificing quality.
4. **Build flaky-network fault injection into staging before live tests.** Testing purchase verification, Firestore contention, and bounded retries with simulated drops, timeouts, and duplicate submissions before hitting real soft-launch traffic catches recovery UX gaps far more cheaply than diagnosing them from live logs.

---

## Summary of Scope & Verification

Everything in this document reflects publicly disclosed work on **Ball Match** at **Woofy Games** (Aug 2025 – Aug 2026): a five-person team, iOS and Android soft launch in the Philippines and Indonesia, **~44% D1 retention**, a **40+ event** analytics workflow (Firebase, GameAnalytics, BigQuery SQL), a modular event-driven Unity/C# runtime, and TypeScript/Firebase backend workflows built around authenticated calls, Firestore transactions, purchase verification, scheduled work, and bounded retries. No NDA-protected telemetry, budgets, internal experiment results, or proprietary code/schema details are disclosed.

*Built and shipped with the Woofy Games team. Portfolio overview: [oguzhan-ozdemir.vercel.app](https://oguzhan-ozdemir.vercel.app/) · Static web version: [Case study HTML](https://oguzhan-ozdemir.vercel.app/case-studies/ball-match.html).*
