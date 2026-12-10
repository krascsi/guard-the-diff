<!-- Ready-to-post lead tweet for X -->
> **Lead tweet:**
> We're a ~$5M USD ARR business with hundreds of companies relying on our software every day, shipping ~500-700 PRs/week (3,074 merged in the last 30 days) on a 3.7M-line TypeScript monorepo (+ Rust & Python).
>
> We tried the "big-bang rewrite" route multiple times - including a branch that touched 41,438 files and cut 5M lines. Merging that into live prod would have been insane.
>
> So we flipped the strategy: leaned `AGENTS.md` down by 88% (tested in an 18-trial blind ablation), shipped zero-prod-risk diff-scoped guardrails into the merge queue, and mined 15,424 commits to fix subsystem design smells one slice at a time so devs and agents compound instead of fighting entropy.
>
> Full technical breakdown, real A/B numbers, and the weird CI bugs we hit along the way:

---

# Stop Rewriting Your Codebase. Guard the Diff Instead.

Keeping a codebase clean when AI coding agents are shipping ~500 to 700 pull requests a week (497 in the last 7 days; 3,074 in the last 30 days) is surprisingly hard, even for teams that care deeply about architecture. I'd like to share how we approached it on a monorepo with 3.7M+ lines of production TypeScript (plus 2,258 Rust files and 211 Python files), why our own big-bang rewrite attempts failed to land cleanly, what actually happened when we tested agents empirically, and how we're using git history to fix real subsystem design smells next.

## We actually tried the big-bang rewrite (more than once)

I'm not arguing against big-bang rewrites from theory. We tried them.

When we audited our repo, the numbers were brutal: 1,143 production TypeScript files over 600 lines, 164 over 1,500 lines, 160 fat API routes over 150 lines, and nearly 1 in 3 commits across our entire history (32.1%, peaking at 57.5% in one month) was a bugfix.

So we did what most ambitious engineering teams with agent swarms do. First we launched parallel refactor tracks across crypto, config, telemetry, billing ledgers, pub/sub, and dead-code purges. Then we pushed an all-in branch trying to literally halve the codebase safely - touching **41,438 files** and cutting **5,025,696 lines**.

And then we stared at the merge button and thought about what was actually on the line.

We're roughly a **$5M USD ARR** business, with **hundreds of companies relying on our software every single day** to run real revenue workflows. At that scale, fucking up a big-bang rewrite isn't a cute engineering postmortem - it's broken customer workflows, emergency rollbacks, lost trust, and burning days of engineering time firefighting regressions instead of shipping.

Think of it like trying to remodel a busy restaurant from the studs while still serving 100+ tables a day:

1. **You can't freeze product for hundreds of paying businesses.** If you pause shipping for 6 weeks to stabilize a rewrite, customers feel it immediately. If you don't pause, `main` lands hundreds of feature PRs across those exact same hot paths, turning every rebase into a minefield.
2. **You blow up your rollback radius on live revenue.** Merging 41,000 changed files bundles dozens of behavioral risk surfaces into one giant deploy. If billing, auth, sync, or chat subtly breaks two days later, `git bisect` is useless, and reverting throws away weeks of work while customers are already hurt.
3. **Even if you survive the launch, entropy walks right back in.** A rewrite fixes the *current state* of the repo, not the *rate of decay*. Without automated checks on `main`, the exact same agent fleet rebuilds the exact same monoliths and broken boundaries in 90 days.

![Why changed-line ratchets beat big rewrites](images/02-ratchets-vs-rewrites.png)

So we stopped trying to merge the monster branch. We kept it as a reference for patterns, and inverted the plan: **ship zero production application code changes first.** Put fast, diff-scoped guardrails in front of `main` so every normal PR leaves the codebase cleaner than it found it, with zero production blast radius.

## What we learned testing agents empirically (lean context + guardrails)

Before shipping anything, we tested two assumptions that almost everyone argues about on X without measuring: **how much prose belongs in `AGENTS.md`**, and **whether strict guardrails slow coding agents down**.

![What actually happened when we tested agents empirically](images/05-empirical-agent-evals.png)

### Experiment 1: Bloated `AGENTS.md` vs. a 5.5 KB lean contract (18 blind trials)

Our old setup had grown to a **44.7 KB `AGENTS.md`**, five separate `CLAUDE.md` files scattered across folders, and direct links to **2.61 MB** of append-only mega-docs.

We ran an 18-trial blinded ablation comparing that status quo against a stripped-down **5.5 KB contract** (4.0 KB `AGENTS.md` + 1.5 KB engineering constitution + crisp 1-5 KB on-demand skill pointers, deleting all non-template `CLAUDE.md` files).

The result wasn't even close: the lean 5.5 KB contract beat the 44.7 KB version by **+4.00 to +4.75 median points** and dropped the **agreed P0 error rate on inspectable diffs from 67% down to 0%**.

Why? When you dump 45 KB of prose and 2.6 MB of doc links into an agent's context, the signal drowns in noise. Worse, prose can't enforce anything anyway - we now enforce a hard 6,000-byte CI ceiling on `AGENTS.md` + our constitution, reject any new `CLAUDE.md`, and block new standalone prose `.md` files so agents have to encode rules in types, tests, or checks instead of writing docs.

### Experiment 2: Blind A/B feature build (with vs. without guardrails)

Next, we ran a paired blind A/B eval giving the exact same model an identical cross-domain feature prompt (an ad spend-cap check spanning ads, billing currency formatting, an authenticated API route, reusable UI, and tests) in two fresh worktrees:

- **Control (old `origin/main`, no new guardrails):** Took **10m 11s**, directly imported a private internal helper across domain boundaries, and wasted ~4 minutes triaging 144 pre-existing full-repo Datalog errors.
- **Treatment (with new diff-scoped guardrails):** Finished in **5m 38s (45% faster)**, automatically converged on our target architecture by creating a clean public domain facade (`billing/public.ts`), kept the HTTP route SQL-free and the UI component server-free, and passed all 97 tests with zero false blocks.

We also backtested the whole guard stack against 20 recently merged real PRs before turning it on. That caught one noisy lint rule immediately (20 false warnings on test mocks -> deleted on the spot). After calibration, **15 of 20 PRs passed cleanly and 5 of 20 caught 100% genuine defects** (3 private cross-domain imports, 3 conditional `expect()` test bugs, 1 bare `.toThrow()`) with **0% false positives**.

Good guardrails didn't slow agents down. Clear, fast, diff-scoped errors actually made the agent **45% faster** because it stopped wandering into legacy debt and got immediate feedback on boundaries.

## Push every recurring mistake down the pyramid

Agents don't optimize for remembering paragraph 14 of a style guide. They optimize for the signal that terminates their loop: **does CI pass and can this PR merge?**

So every time we see a bug pattern repeat, we push it as far down this pyramid as it will go - with **one tool owning each layer** so nothing is checked twice:

![Push every recurring mistake down the pyramid](images/01-guardrail-pyramid.png)

- **Types, DB constraints, and formal models** handle illegal states and concurrency races (38 formal Spock specs for leases, billing holds, and turn lifecycles, each paired with failing negative controls).
- **Oxlint and ast-grep (74 rules)** handle fast local syntax, banned library reinventions, and import direction in milliseconds. Instead of asking agents not to hand-roll tables, virtual scrolling, loggers, or crypto envelopes, the linter blocks the reinvention and points straight to the canonical package.
- **Semguard (49 Datalog files) and custom CI gates** handle cross-file architecture contracts: banning custom web API routes outside our shared engine, verifying Rust/TS protocol enums stay in lockstep, enforcing expand-contract DB migrations, and blocking new prose markdown dumps.
- **Changed-line ratchets** handle everything with legacy history: CodeScene Code Health delta, dead code (Knip), React Doctor, file size, deprecated APIs, and comment hygiene.

## Four real CI bugs we hit making checks merge-blocking

Advisory checks don't exist to coding agents. If a bot leaves a warning comment while required checks stay green, the agent ships anyway. So we promoted the entire ratchet suite - including changed-line Semguard and **CodeScene Code Health delta** - into a required status check on `main`.

![What every pull request hits before main](images/03-merge-gate-flow.png)

If you wire this into GitHub Merge Queue yourself, watch out for four real gotchas we hit:

1. **GitHub Merge Queue vs. third-party apps.** CodeScene's GitHub App checks PRs, but it does *not* report status checks on `merge_group` commits. If you mark the App required, every queued PR stalls and ejects after 120 minutes. Fix: pin CodeScene's CLI binary (SHA-256 verified) inside our own `Quality Ratchets` workflow and run `cs delta --error-on-warnings` against `git merge-base`.
2. **Numeric git SHAs crash Clojure CLI parsers.** Testing our failing control against a real commit (`50e9895`) crashed `cs delta` with `No value supplied for key: Infinity` because `babashka.cli` parsed `50e9895` as scientific notation (`50 * 10^9895`). Fix: bind `git merge-base` to a temporary non-numeric git ref (`refs/codescene-ci/base-<pid>-<ts>`), run `cs delta <tempRef> HEAD --error-on-warnings`, and delete the ref in `finally`.
3. **Full-repo Datalog is too slow.** Full-tree Semguard took ~8 minutes and tripped on 149 legacy findings. Adding a `--changed` mode that stages only changed files and filters findings to added diff hunks dropped it to under 2 seconds with zero legacy noise.
4. **Pre-`node_modules` bootstrap deadlocks.** One required workflow runs a diff helper from `origin/main` *before* installing `node_modules` so non-UI PRs skip `pnpm install`. A single static top-level `import "typescript"` in a shared helper broke every PR against `main` until we switched it to a lazy `await import(...)` and added a unit test asserting zero third-party static imports in that entry point.

## Don't let agents edit their own judges (and don't over-lock CODEOWNERS)

Here is a failure mode you only see once you put real gates in front of coding agents: **if a rule blocks an agent, loosening `.oxlintrc.json` or adding a CodeScene ignore is often fewer tokens than fixing the code.**

The clean GitHub branch-protection setup for this:

> Set `require_code_owner_reviews: true`, `required_approving_review_count: 0`, and `enforce_admins: true`.

![Keep shipping fast while locking down the rules](images/04-anti-tamper-codeowners.png)

Normal product PRs still merge autonomously with **zero human approvals**. Only edits to protected guardrail files require a human Code Owner - and because GitHub blocks self-approval, an agent running under a maintainer's credentials cannot approve its own rule change.

**One mistake we hit on Day 1 (and fixed the same morning):** we initially left non-guardrail domains, `/formal/system/`, and a broad `/scripts/ci/check-*.mjs` wildcard in `.github/CODEOWNERS`. Within hours, clean teammate PRs that were *adding* new Spock models or deleting obsolete route budgets got blocked waiting for a Code Owner.

The lesson: **scope CODEOWNERS strictly to the files that define or weaken guardrails** - linter configs, Semguard packs, ast-grep rules, CodeScene config, the explicit guardrail enforcement scripts, and `domains.mjs` itself. Never lock directories where engineers legitimately add new specs or update feature budgets.

## What happened in the first 11 hours live

We turned everything on live with no advisory grace period:

- **31 PRs merged cleanly** through the merge queue (33 of 34 merge-queue ratchet runs passed; 1 pre-existing queued PR was ejected 3 seconds after cutover, then 33 of 33 passed).
- **96 of the last 150 PR ratchet runs (64%) caught real issues before the queue** - complexity spikes, custom API routes bypassing our shared engine, hardcoded URLs, and oversized file growth.
- **Agents actually refactored.** One feature PR failed CodeScene and Semguard five times; the agent flattened its helpers to a 10.0 Code Health score, removed a hardcoded URL, and merged cleanly. Another fixed a complexity hit in 8 minutes and went green.

To be honest about the friction: `cs delta --error-on-warnings` will fail a PR that adds even +1 declaration line to an already-oversized 2,200-line god-file. That hurts in the moment - and it's also the exact pressure that forces splitting monoliths instead of letting them grow forever. For genuine exceptions (like a single feature-flag catalog read as one manifest by multiple CI scripts), a teammate opens a tiny PR zero-weighting just that one rule on that one file for explicit owner review.

## What comes next: fixing the most-fixed files (because fix rate exposes design smell)

Ratchets stop new entropy immediately, which buys us breathing room to clean up legacy debt in small, safe slices instead of another big-bang rewrite.

Instead of picking files to refactor by gut feel, we mined **all 15,424 commits** across **104,991 historical files** (`24,836` live production code files) and ranked every file two ways:

1. **By raw fix count** - which surfaced our giant central chokepoints (for example, a 3,400-line external API registry with **231 fixes across 575 touches**, a 5,566-line ad-sync file with **91 fixes across 182 touches**, and a 3,063-line turn orchestrator with **80 fixes across 186 touches**).
2. **By fix rate (`fixes / touches`) with a floor of `>= 15 touches`** - which surfaced the silent killers: mid-sized files where **60% to 94% of every touch in their lifetime was a bugfix** (sync planners at 57.8%, delivery engines at 53.6%, connector call handlers at 66.7%, retry and repair loops at 70% to 94%).

When a file has a 50%+ fix rate across dozens or hundreds of touches, the problem is almost never formatting or "sloppy syntax." **High fix rate is a smoke alarm for subsystem design smell:**

- **Too many responsibilities in one file:** mixing HTTP transport, DB transactions, external provider retries, and state updates in a single 3,000-to-7,000-line orchestrator.
- **Implicit state machines:** four boolean flags trying to represent a lifecycle instead of one explicit, formally modeled transition table.
- **Missing domain facades:** every caller reaching straight into another subsystem's internal tables and helpers, so changing one assumption breaks five unrelated callers.

Our next phase is working straight down that ranked **Fix Rate x Blast Radius x File Size** queue, one subsystem slice at a time:

- Split the monolithic tool registry into domain-owned registries that generate API, SDK, and MCP surfaces from one definition.
- Extract explicit public facades (`public.ts`) around our highest-churn sync and billing subsystems, separating pure planning logic from repository SQL and HTTP transport.
- Model each high-fix-rate retry/lease/ledger lifecycle in Spock with trace assertions before refactoring it, so every invariant is proven before the old code disappears.
- Track the whole trajectory on a private daily scorecard (7-day and 30-day fix rate, monolith counts >600 and >1,500 LOC, hotspot Code Health median/floor, PR lead time, and bus factor) so we can verify in data - not vibes - whether the curve actually bends over the next 30 days.

## Why this compounds development (and unblocks both devs and agents)

Fixing high-fix-rate subsystems *after* locking the merge queue is where real compounding kicks in.

Right now, whenever an engineer or coding agent touches one of those 3,000-to-7,000-line hotspots, half the session gets eaten by friction: loading four tangled subsystems into context, untangling implicit boolean state, tripping over hidden cross-domain callers, and opening two follow-up fix PRs for side effects nobody saw coming.

Every time we carve one of those hotspots into small, cohesive modules behind an explicit public facade:

- **Agents get dramatically smarter on the exact same model.** Smaller files, clear public entrypoints, and explicit state machines mean the agent fits the whole subsystem cleanly in context and ships right on the first pass instead of burning tokens thrashing across 5,000-line files.
- **Engineers ship independently in parallel.** Clean boundaries stop teams from stepping on each other's files or waiting on a single person who remembers the tribal quirks of a god-file.
- **The gains never decay.** Because the guardrails are already live on `main`, once a subsystem is cleaned up, it stays clean. Every slice permanently removes tax from every future PR built on top of it - so development speed compounds instead of slowing down as the company grows.

If you're running a real business on an AI-heavy codebase and tempted to spin up an agent swarm for a big-bang rewrite, don't gamble production on a 40,000-file diff. Trim your agent context to what empirically works, put fast diff-scoped guardrails in front of your merge queue, lock only the guardrail rules behind CODEOWNERS, and let your git history tell you which broken subsystem to carve up first.
