<!-- SPDX-FileCopyrightText: 2026 lithia Authors -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Hypotheses

Candidates for round 1 of this hub (see [PROTOCOL.md](PROTOCOL.md)), from [the profile of
rc.2](survey/profile.md) and the hypotheses the scheduling research left for later (H9–H13, H15 in
its [HYPOTHESES.md](https://github.com/lilybw/lithia/blob/research/scheduling/main/research/scheduling/HYPOTHESES.md)).
Each carries a proposed decision for the culling in phase 2; none is decided yet.

The aim is what lita needs from lithia through lithion: a cheaper run, cheaper creation and
teardown, and no allocations or long stalls on the paths a control plane takes every frame.

## What the profile found

- **A run costs 4 100–4 900 instructions whatever the graph's shape**, half of rc.1's, and lithia now
  runs close to the core's rate (315 ns per run on minas-tirith), so instructions saved are time saved.
- **About 1 300 instructions per run are the fast path's machinery** around a synchronous body:
  a future's poll, the fast path's pause and resume, the queue of runs kept.
- **About two fifths of a run moves data:** `SmallVec`, `ptr`, `mem` and memcpy, as records travel
  by value through `Work`.
- **Creating a node costs 47 000 instructions, 79% of them support sweeps** at every dropped handle;
  Sycamore creates 37× faster.
- **Framing remains only where joins are** (13–17% of `diamonds` and `tree`), and a write from
  outside lithia makes 7 allocations.
- **The node record is 976 bytes.**

## Summary

| id | hypothesis | sources | expected effect | risk | cost | proposed |
|---|---|---|---|---|---|---|
| O1 | No support sweep per handle dropped while a chain is built | profile 6, H13 | `create` −50–75% instructions | §10.1, Lifetimes TLA+ | medium | **go** |
| O2 | Bounded teardown: sweeps that never stall the dropping thread for long | BENCHMARKS, `docs/design/freeing.md` | the hub sweep's 15–55 ms spread narrowed; no drop over a set bound on the caller | §10.1, §10.3 | medium–large | *later*: after O1 |
| O3 | A synchronous body runs as a plain call, not a polled future | profile 2 | −20–30% instructions per run | §7.3, §11.4 step 4 | medium | **go** |
| O4 | Records by reference: fewer moves, copies and spills per run | profile 3 | −15–25% instructions per run | none intended | small–medium | **go** |
| O5 | Hot and cold halves of the node record | profile 7, H10 | fewer cache lines per run; time at many cores | none | small–medium | *later*: after O3 and O4 |
| O6 | A write from outside lithia allocates nothing | profile 5 | the outside write's 7 allocations to 0; `avoidable` −10% | none intended | small–medium | **go** |
| O7 | Batches for writes from tasks lithia did not start | BENCHMARKS, H15 | such writes up to 7× cheaper | §6.2 (behaviour change) | small | *later*: an API decision for the maintainer |
| O8 | A node remembers that its runs are heavy | the core sweep | heavy fan-outs at 4–16 CPUs back to rc.1's times or better | none (placement only) | small | **go** |
| O9 | A height-ordered frontier where joins remain | profile 4, H11 | `diamonds` and `tree` −10–15%; more with deep joins | high: §7.2's framing, Cases T, BV, N | large | *later* |
| O10 | No writes to lines every run shares; token changes batched | H9, H12 | at many cores only | §11.4 steps 1 and 6 | medium + TLA+ | *later*: measure on many cores first |

Proposed order:

1. **Before the round:** add tail latency (the 99th percentile and the slowest sample) and
   allocations per iteration to `crates/compare`, then freeze it at `BASE`. lita feels the slow
   iterations and the allocations, which medians hide.
2. **Wave 1, independent:** O1 (lifetimes, with TLA+), O3, O4, O6 and O8.
3. **Wave 2, on what wave 1 shows:** O5, O2, then O9 if framing has become the larger share.

## Entries

### O1: No support sweep per handle dropped while a chain is built

- **Idea:** when a node's last anchor falls and it has no anchored parent, support sweeps to decide
  whether anything still reaches it. Building a chain with `fold` drops the previous handle at every
  step, so every step sweeps up to 64 predecessors before giving up. Defer the decision (a sweep at
  the end of the operation or the batch, once for all handles that fell), or keep a cheaper sufficient
  test (a node whose creator's run or a newer node in the same operation still holds it).
- **Where the time goes:** 37.4 M of 47.0 M instructions per 1 000 nodes; `Search::supported` alone
  17.2 M. rc.1 spent 33.6 M of 50.4 M on the same sweeps.
- **Expected effect:** `create` −50–75% instructions; Sycamore is 37× faster today, Leptos 9×.
  Disproved if `create` falls by less than 30%.
- **Guarantees at risk:** §10.1 (support is exact: a node is let go exactly when no anchor reaches
  it), and the Lifetimes models' `LetGoSound` and `NoLeak`.
- **Cost:** medium, plus a Lifetimes.tla constant and models.
- **Why lita:** every graph edit and every planner rebuild creates nodes; lithion's nested cells
  avoid it, its top-level cells do not.

### O2: Bounded teardown

- **Idea:** a sweep that frees many nodes holds the dropping thread, and its length varies widely.
  Split long sweeps into bounded slices that continue on lithia's drop threads, or hand the whole
  sweep over once it passes a bound.
- **Where the time goes:** letting go of 10 000 watchers of a hub takes 15–55 ms, varying between
  runs; `docs/design/freeing.md` lists the approaches measured so far.
- **Expected effect:** no drop holds its caller longer than a bound; the total stays about the same.
- **Guarantees at risk:** §10.1 (when a let-go node is freed), §10.3 (where drops run).
- **Cost:** medium to large. **Proposed:** later, after O1, which changes the sweeps first.

### O3: A synchronous body runs as a plain call

- **Idea:** a synchronous body cannot suspend, yet its run goes through `RunFuture::poll_with`,
  `end_poll`, the fast path's `run_as`, `pause` and `keep`, `context::entered` and a queue of
  `Weak<dyn AnyNode>`. Give runs of synchronous bodies a direct path: start, call, end, in the
  writer's loop, with the future kept for async bodies and generators.
- **Where the time goes:** the fast path and run tasks phase is 28–34% of every case, poll
  scaffolding another 7–8%: about 1 300–1 700 instructions per run.
- **Expected effect:** −20–30% instructions per run on `deep`, `broad`, `diamonds` and `tree`.
  Disproved if `deep` falls by less than 10% per run.
- **Guarantees at risk:** §7.3 (a run's steps and supersession: a run superseded while its body runs
  still publishes nothing), §9.1 (a panicking body fails its node), §11.4 step 4 (which task polls a
  body). The protocol's steps stay as they are.
- **Cost:** medium.

### O4: Records by reference

- **Idea:** pass releases, served entries and `Work`'s items by reference or index instead of
  moving them; size inline buffers so the common case neither spills nor copies; look at
  `drain_deferred` (325 instructions per run on `deep`) first.
- **Where the time goes:** collections and moves 34–38% of every case, memcpy 4–5%: on `deep`, per
  run, `smallvec` 440 instructions, `ptr` 278, `mem` 152, memcpy 197.
- **Expected effect:** −15–25% instructions per run. Disproved if `deep` falls by less than 8%.
- **Guarantees at risk:** none intended; the loom models and kept mutations check it.
- **Cost:** small to medium, in many places.

### O5: Hot and cold halves of the node record

- **Idea:** a `u64` node is 976 bytes, 16 cache lines. Put what a run touches together and box the
  rare state (keyed, generators, `WHOLE` waits, diagnostics).
- **Expected effect:** small at 1 CPU; time at many cores and in graphs larger than the cache.
- **Guarantees at risk:** none. **Cost:** small to medium. **Proposed:** later, after O3 and O4,
  which change what a run touches.

### O6: A write from outside lithia allocates nothing

- **Idea:** find the 7 allocations of a detached write (not yet identified; a heap profile of
  `--bench allocs` names them) and keep them in reusable or inline storage.
- **Where the time goes:** 10.9% of `avoidable` is the allocator, about 1 080 instructions per write.
- **Expected effect:** 0 allocations per outside write; `avoidable` −10%; no allocator stalls on a
  control thread.
- **Guarantees at risk:** none intended. **Cost:** small to medium.

### O7: Batches for writes from tasks lithia did not start

- **Idea:** writes from such tasks get one batch each; batch them at poll boundaries (H15, needs
  `tokio_unstable`), or offer an explicit batch scope that lithion can use for a control thread.
- **Where the time goes:** 100 writes cost 99 µs as separate batches against 14 µs in one.
- **Guarantees at risk:** §6.2 (where batches end) for the first; none for an explicit scope.
- **Proposed:** later: an API decision for the maintainer (spec §17 asks it already).

### O8: A node remembers that its runs are heavy

- **Idea:** the writer runs a step's runs itself until it has measured one as heavy, then spreads the
  rest; it forgets by the next write. Keep a per-node mark, set when a run is measured heavy and aged
  out, so the next write spreads at once.
- **Where the time goes:** on minas-tirith, fan-outs of heavy nodes are 4–18% slower than rc.1 at 4 to
  16 CPUs, and `parallel` 15% at 8.
- **Expected effect:** those cases at or below rc.1's times; synchronous cases unchanged.
- **Guarantees at risk:** none: placement only (§11.4 step 4). No time constant beyond the existing
  heavy threshold. **Cost:** small.

### O9: A height-ordered frontier where joins remain

- **Idea:** H11 of the scheduling research, now only for regions H16 still frames: heights at
  creation, a frontier ordered by height, join counters instead of framing walks.
- **Where the time goes:** framing is 13.5% of `diamonds`, 16.8% of `tree` and 26.6% of a write cut
  short by `equals`.
- **Expected effect:** those shares roughly halved. **Guarantees at risk:** high: §7.2's framing,
  Cases T, BV and N. **Cost:** large, with TLA+. **Proposed:** later, once O3 and O4 have shrunk the
  run and framing is a larger share.

### O10: Shared lines and token batches at many cores

- **Idea:** H9 (no writes to lines every run of a write shares) and H12 (token changes batched per
  thread or walk).
- **Evidence:** rc.2's synchronous cases no longer grow with cores on minas-tirith, so there is no
  measured problem yet. **Proposed:** later: measure on a many-core machine, or once lita writes from
  many threads at once.

## Also relevant

- **Ports.** Port fundamentals reach lithia with rc.2 or after it. A release filtered by port can skip
  children that read nothing that changed, which may make wide nodes with many ports cheaper. Measure
  it in round 1's baseline once ports are in `BASE`.
