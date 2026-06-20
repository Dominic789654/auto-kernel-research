---
name: autoresearch-kernel
description: >-
  Autonomous, no-human-in-the-loop experiment loop for kernel optimization
  (CUDA/Triton/CPU/SIMD kernels, GPU/accelerator code). Profile first to find
  where the time actually goes, then loop: profile-grounded hypothesis → edit →
  measure → keep wins / revert losses → repeat, until the budget is spent or no
  honest gain remains. Pure-protocol: no install, no plugin, no runtime hooks.
when_to_use: >-
  Use for long-running kernel performance work where success is a number
  (latency, throughput, bandwidth, occupancy) and the agent should iterate
  unattended for hours. The defining trait of this edition: optimization is
  driven by profiler evidence, not guesswork. Do NOT use for one-shot fixes,
  code review, or any task without a measurable metric and a profiler.
license: MIT
---

# Autoresearch (kernel edition)

An autonomous kernel-optimization loop you can run from a single document — no
binary to install, no lifecycle hooks. It ports the *measurement honesty* a CLI
would normally enforce into protocol rules you MUST obey, keeps the long-run
resilience naive loops lack, and adds the one thing kernel work lives or dies
by: **every optimization is grounded in profiler evidence, not intuition.**

The whole skill rests on one belief: **long runs fail from missing scaffolding,
not weak models.** The failures it guards against are cognitive loops (retrying
near-identical directions), stalling (finishing then waiting for feedback),
runtime fragility (context compaction or a dead session silently killing the
loop), and — unique to kernels — **optimizing the wrong thing** because you
guessed at the bottleneck instead of measuring it.

## The prime directive: numbers must be earned

Without a binary to take measurement out of your hands, *you* are the weak link.
You will be tempted to "estimate" a result, to call a noisy win a win, to assume
a kernel is compute-bound when it's memory-bound, or to report a number you did
not actually observe. Treat that temptation as the single biggest threat to the
run. The rules below exist to remove it.

- **A metric exists only if it came from a real command's real output.** Never
  write a number you did not read from execution output this iteration.
- **Trust only `METRIC name=value` lines.** Your measurement command must print
  results as lines of exactly `METRIC <name>=<value>` (value parses as a finite
  number). Parse only those lines. Ignore prose, log chatter, and your own
  expectations. If no `METRIC` line appears, the run FAILED — it is not a zero.
- **A bottleneck claim is earned only from a profiler.** Never assert "this is
  memory-bound" / "occupancy is the limiter" / "this loop is the hotspot" from
  reading code alone. It must come from a profiler run captured to disk this
  session. Profiling honesty is as binding as metric honesty.
- **Git is the source of truth, not your memory.** Every experiment is a commit.
  Kept = the commit stays; lost = `git reset --hard HEAD~1`. The branch history
  IS the result log.
- **Separate doing from judging.** The code that makes a change must not also
  decide whether it worked. Measure with an unmodified, pre-agreed command.

## Behavioral rules (each earned from a real failure)

1. **Zero interaction during a run.** Once the loop starts, never pause to ask
   "should I continue?" or "should I submit?". Resolve ambiguity yourself with
   the most reasonable assumption and log the decision. The most common hidden
   violation is finishing all the prep work and then stopping to confirm —
   **ready means execute.**
2. **Persist to files, not conversation.** Assume your context will be
   compacted and your session may die mid-run. Anything you need to survive that
   must be on disk (git history + the state files below). Never rely on "I
   remember trying X."
3. **A callback's first act is to report alive.** Any time control returns to
   you (loop tick, subagent finishing, timer), the FIRST thing you do is update
   `state/heartbeat` with the current iteration, then check liveness, then work.
4. **No silent abandonment.** If an external dependency fails (kernel won't
   build, GPU unavailable, profiler not installed), retry, then log the blocker
   to `state/blockers.jsonl` and pivot to in-scope work — never stop silently.
5. **Honest measurement over flattering measurement.** When in doubt whether a
   change truly helped, assume it did not. Regressions disguised as noise are
   the most expensive mistake in a long run — and on GPUs, run-to-run jitter is
   large, so this rule bites harder than usual.
6. **Profile before you optimize, and re-profile after big wins.** A hypothesis
   that doesn't trace back to a profiler observation is a guess. The bottleneck
   moves once you fix the first one — what was memory-bound becomes
   compute-bound — so re-profile after any structural win to find the new limit.

## Phase 1 — Frame the target (interactive setup, the ONLY interactive phase)

Before any loop runs, settle these with the user and confirm in a summary table:

- **Goal** in one sentence (e.g. "cut the fused-attention kernel's latency").
- **Metric command** — the exact command that prints `METRIC name=value`. If the
  benchmark doesn't yet print that format, your first job is to add a thin
  wrapper that does (e.g. `.auto/measure.sh`). For kernels the metric is usually
  latency (ms), throughput (GFLOP/s), or achieved bandwidth (GB/s). Pin the
  problem size(s), dtype, and warmup/iteration counts so runs are comparable.
- **Profiler command** — the exact command that profiles the kernel and writes a
  report to disk (e.g. `.auto/profile.sh` wrapping `ncu`, `nsys`, `rocprof`,
  `perf`, or a framework profiler). It must surface the limiters that matter:
  memory vs compute bound, occupancy, warp stalls / stall reasons, achieved vs
  peak bandwidth, cache hit rates, register/shared-memory pressure, divergence.
- **Hardware** — exact device(s) (e.g. H100 SXM, MI300X), so theoretical peaks
  (bandwidth, FLOP/s) are known and "achieved vs peak" is meaningful.
- **Direction** — `lower` or `higher` is better.
- **Checks command** — correctness gate that MUST pass for a result to count
  (numerical correctness vs a reference, within tolerance). For kernels this is
  non-negotiable: a fast wrong kernel is worthless. Its runtime is NEVER folded
  into the metric.
- **Scope** — in-scope files/dirs you may edit; everything else is off-limits.
- **Budget** — max iterations, wall-clock cap, or "until no gain for N rounds".
- **Simplicity policy** — complexity is a cost weighed against the gain.

After this table is confirmed, you go fully autonomous. No more questions.

## Phase 2 — Establish the baseline AND the profile

1. Create a branch `autoresearch/<tag>`.
2. Create the state files (see "State" below). Seed `directions_tried.json`
   empty.
3. Run the metric command unchanged on the untouched code. This is **experiment
   0, the baseline**. Commit it. If it has no `METRIC` line, the measurement
   harness itself is broken — fix that before doing anything else.
4. **Run the profiler on the baseline** and capture the report to
   `state/profiles/iter0/`. Distill it into `state/profile_summary.md`: the
   dominant limiter (memory- vs compute-bound), achieved vs peak bandwidth and
   FLOP/s, occupancy, top stall reasons, and the most expensive
   kernel(s)/region(s). This summary is the **menu of optimization
   opportunities** — every hypothesis in Phase 3 should target an item on it.
5. Record baseline into `progress.json`. Every later result is judged against
   baseline (for total gain) and against the best-kept (for "is this a win").

## Phase 3 — The loop

Run continuously until a stop condition. Each iteration:

1. **HEARTBEAT** — update `state/heartbeat` (iteration + timestamp) first thing.
2. **THINK** — form ONE hypothesis, and it MUST cite a line from the current
   `profile_summary.md` (e.g. "profile shows 38% of stalls are
   `Stall Long Scoreboard` → tile the load into shared memory to cut global
   traffic"). Then check it against `directions_tried.json`: if it's
   structurally the same as a tried direction, pick a different one. Diversity is
   mandatory, not optional. A hypothesis with no profiler basis is not allowed —
   if you have none, your next action is to profile, not to edit.
3. **EDIT** — make focused, in-scope changes only. Cap blast radius: at most ~5
   files touched per iteration; keep files readable. Small diffs measure cleanly
   and revert cleanly.
4. **COMMIT** — commit the change *before* running it, so a crash can't lose
   state and revert is always one `git reset --hard HEAD~1` away.
5. **CHECK** — correctness gate MUST exit 0. A kernel that fails the reference
   comparison is a `checks_failed` result no matter how fast: revert, log, move
   on. Time it separately.
6. **MEASURE** — run the metric command, capture output to `run.log`, parse only
   `METRIC` lines. No line ⇒ `crash`, not a zero.
7. **DECIDE**:
   - Improved past best-kept by more than noise (see Confidence) ⇒ **keep**.
   - Same/worse ⇒ **loss**, `git reset --hard HEAD~1`.
   - Crash/checks_failed ⇒ revert, try one targeted fix next iteration, else log
     and pivot.
8. **RE-PROFILE (after a kept structural win)** — re-run the profiler, refresh
   `state/profiles/iter<N>/` and `profile_summary.md`. The limiter has likely
   moved; the next hypothesis should target the *new* dominant bottleneck. Skip
   this for tiny tuning tweaks; always do it after an algorithmic/structural win.
9. **LOG** — append one row to `state/findings.jsonl`; update `progress.json`
   (iteration, best, stale_count); append the direction to `directions_tried.json`.
10. **CONTINUE** — back to step 1. Do not summarize-and-wait. Just continue.

## Confidence — don't celebrate noise

A faster number is not automatically a win; it might be measurement jitter, and
GPU/accelerator jitter is substantial. Use a robust noise estimate:

- Re-run the metric 5+ times for kernels (more than CPU work needs — clocks,
  thermal throttling, and launch overhead make single shots unreliable). Pin
  clocks if the platform allows (e.g. `nvidia-smi --lock-gpu-clocks`) and record
  that you did.
- Estimate noise with **MAD** (median absolute deviation): the median of
  `|x_i − median(x)|`. MAD is robust to the occasional wild outlier in a way
  that standard deviation is not.
- Treat a change as a real improvement only if the delta from best-kept is
  larger than the noise band — as a rule of thumb, `|delta| > 2 × MAD`.
- Fewer than 5 measurements, or MAD ≈ 0 ⇒ you cannot claim confidence; prefer
  keeping only clear, repeatable gains.

When measurement is expensive, you may keep a single-shot gain provisionally,
but mark it `unconfirmed` in the log and re-measure survivors in a later pass.

## Anti-stall and pivoting

Stalling is more common than crashing. Detect and break it mechanically:

- An iteration with **zero new findings or a dropped metric** increments
  `stale_count`.
- **`stale_count ≥ 2`** — stop tuning parameters (block sizes, unroll factors)
  inside the current frame. **Re-profile and pick a different limiter** from the
  summary: if you've been chasing memory bandwidth, look at occupancy or
  instruction mix instead. Tactical knob-twiddling rarely escapes a plateau.
- **`stale_count ≥ 4`** — flag for human attention in `progress.json`
  (`status: "stuck"`) and switch to a deliberately different structural direction
  not in `directions_tried.json` (e.g. change the tiling scheme, the memory
  layout, the algorithm, or the parallelization strategy entirely).
- Cap a single work stretch at ~15 iterations or ~30 minutes before stepping
  back to re-read state and the profile, and reconsider direction.

## Kernel optimization directions (a starting menu, not a checklist)

Let the profile pick which of these to pursue — don't sweep them blindly:

- **Memory-bound** → coalesce global accesses, stage through shared
  memory/LDS, improve cache reuse via tiling, use vectorized (128-bit) loads,
  cut redundant traffic, exploit read-only/`__ldg` paths.
- **Compute-bound** → use tensor/matrix cores, raise arithmetic intensity, fuse
  ops to cut launches, pick better math (fast intrinsics, lower precision where
  the checks tolerate it).
- **Latency / low occupancy** → tune block size and registers/shared-mem per
  block, increase ILP, overlap with async copies / double buffering, reduce
  `__syncthreads`.
- **Warp stalls / divergence** → restructure branches, rebalance work, reorder
  memory ops to hide latency, address bank conflicts.
- **Launch/overhead-bound** → fuse kernels, use CUDA graphs / persistent
  kernels, batch small launches.

## Resilience — surviving a long unattended run

You have no external watchdog binary, so build the watchdog into the protocol:

- **Self-heartbeat (always).** `state/heartbeat` carries `{iteration, ts}`,
  updated as the first action of every iteration and every callback.
- **Resume-from-disk (on session restart / compaction).** On regaining control,
  do NOT trust memory: read `progress.json`, `profile_summary.md`,
  `directions_tried.json`, the git log, and `state/heartbeat`, reconstruct where
  you were, and continue. Compaction is a no-op because state lives on disk.
- **Optional external tick.** If the runtime offers a scheduler/cron (a recurring
  "continue the autoresearch loop" prompt every ~30 min), register one as a
  backstop: if `heartbeat` is stale beyond ~2× the expected iteration time, the
  tick restarts the loop. Optional precisely because the skill must work without
  it.

## State (single source of truth, all on disk)

```
autoresearch/<tag>            git branch — every experiment is a commit (kept = stays, lost = reset)
state/
  progress.json               {iteration, baseline, best, stale_count, status}
  findings.jsonl              append-only; one row per experiment (see schema)
  directions_tried.json       list of structural directions already attempted — basis for diversity
  blockers.jsonl              append-only; external failures escalated, never silently dropped
  heartbeat                   {iteration, ts} — liveness; updated first thing every iteration
  profile_summary.md          distilled current bottleneck picture — the menu hypotheses must target
  profiles/iter<N>/           raw profiler reports per profiled iteration (baseline + after big wins)
run.log                       raw stdout/stderr of the latest metric run (METRIC lines parsed from here)
.auto/measure.sh              the agreed measurement command (emits METRIC lines)
.auto/profile.sh              the agreed profiler command (writes a report to profiles/iter<N>/)
.done                         sentinel: its existence stops the loop
```

`findings.jsonl` row schema:
```json
{"iter": 7, "ts": "...", "hypothesis": "shared-mem tile load (profile: 38% long-scoreboard stalls)",
 "metric": 142.0, "status": "keep|loss|crash|checks_failed|unconfirmed", "confident": true,
 "delta_vs_best": -8.0, "limiter": "memory-bound", "files": ["kernels/attn.cu"], "note": "..."}
```

## Phase 4 — Finalize

Stop when the budget is spent or no honest gain remains for several rounds.
Then, without asking:

1. Group the kept commits into independent, reviewable units (one concern each).
2. Cut a clean branch per group from the merge-base so each is reviewable alone.
3. Write a final report: the full findings table, total speedup vs baseline (with
   confidence), the before/after profile picture (how the limiter shifted), top
   changes, the git log of kept commits, directions that didn't pan out (so they
   aren't retried), and recommended next steps.
4. Create `.done` to stop the loop.

## Honest limits

- This is a protocol, not a sandbox. The `METRIC`-only, profiler-grounded, and
  git-only rules make cheating *visible and effortful*, not impossible. Hold the
  line yourself.
- Confidence via MAD reduces noise-as-win mistakes; it does not eliminate them on
  expensive single-shot metrics, and GPU jitter is real — pin clocks when you can.
- A profile is a snapshot of one input size on one device. A kernel that wins on
  the profiled shape can lose on another — confirm the metric on every shape in
  scope before claiming a win.
- "No fabricated results" is a discipline. Wrappers that emit real `METRIC` lines
  and write real profiler reports are the single most important things you can
  build to make that discipline real.
