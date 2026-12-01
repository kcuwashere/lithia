<!-- SPDX-FileCopyrightText: 2026 lithia Authors -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Profile of 1.0.0-rc.2

Where rc.2 spends its instructions, measured on 2026-12-01 before round 1 of this hub, as the
scheduling research's [survey](https://github.com/lilybw/lithia/blob/research/scheduling/main/research/scheduling/survey/profile.md)
did for rc.1. It is the evidence behind [HYPOTHESES.md](../HYPOTHESES.md).

## Method

- **Code.** `verify/rc2` at `83e7ad9`, whose engine is 1.0.0-rc.2's (`7d9be9a`): `crates/compare` in
  release with line tables (`CARGO_PROFILE_RELEASE_DEBUG=line-tables-only`).
- **Machine.** A 2-vCPU KVM guest ("Intel(R) Xeon(R) Processor"); rustc 1.97.0, glibc 2.39's
  allocator, valgrind 3.22.0.
- **Instructions.** [`profile_run.py`](profile_run.py) runs each case under callgrind with
  `--only lithia --cpus 1 --case C`, at `--fixed 10` and `--fixed 110` (`create`: 5 and 25).
  [`callgrind_cost.py`](callgrind_cost.py) takes the difference per iteration, so set-up and
  tear-down cancel out, and attributes it to phases by the call graph. Its phase table is the
  scheduling survey's with rc.2's new function names added (`end_first_poll`, `begin_run`,
  `deliver_framed`, `wave_under_way`, `entry_carry`, `ArcCell` and others).
- **Node size.** `size_of` of `Node<u64>`, `Header` and `Sched` in a release test build, not committed.
- Not remeasured: locked instructions, hand-offs between threads, system calls.

## Per write

| case | instructions per write | runs | per run |
|---|---:|---:|---:|
| deep (chain of 100) | 420 050 | 100 | 4 200 |
| broad (1 000 readers) | 4 113 936 | 1 000 | 4 113 |
| diamonds (10 in a row) | 152 378 | about 31 | about 4 900 |
| tree (one of 256 sources) | 44 080 | about 9 | about 4 900 |
| avoidable (cut short by `equals`) | 9 893 | 1 | 9 893 |
| create (1 000 nodes) | 47 033 328 | 1 000 | 47 033 per node |

rc.1 took 802 321 instructions per `deep` write, about 8 000 per run. On minas-tirith (16-core
desktop, mimalloc) rc.2's `deep` takes 31.5 µs per write, 315 ns per run for 4 200 instructions:
the engine runs close to the core's rate, so instructions saved should be time saved.

## Where a run's instructions go

Share of each case's instructions by phase, attributed through the call graph:

| phase | deep | broad | diamonds | tree | avoidable |
|---|---:|---:|---:|---:|---:|
| fast path and run tasks | 33.5% | 31.2% | 29.2% | 27.7% | 23.5% |
| releases and decide | 17.0% | 16.1% | 14.1% | 11.4% | 8.7% |
| run start | 11.7% | 11.9% | 9.7% | 8.9% | 5.0% |
| gathered work (`Work`) | 11.4% | 12.3% | 10.4% | 9.6% | 7.4% |
| run poll scaffolding | 8.4% | 8.4% | 7.1% | 7.3% | 8.1% |
| epoch tokens | 6.6% | 6.6% | 6.3% | 6.6% | 3.9% |
| value storage and equality | 6.4% | 7.6% | 5.1% | 6.0% | 3.8% |
| write: delivery and framing walk | 0.6% | 1.4% | 13.5% | 16.8% | 26.6% |
| lifetime and support | 2.7% | 2.7% | 2.3% | 2.4% | 2.6% |

The same instructions by the kind of source code they came from:

| kind | deep | broad | diamonds | tree | avoidable |
|---|---:|---:|---:|---:|---:|
| collections and moves (`SmallVec`, `Vec`, `VecDeque`, `ptr`, `mem`, `Option`) | 36.0% | 34.4% | 36.6% | 36.2% | 37.6% |
| memcpy | 4.7% | 5.0% | 4.2% | 4.2% | 4.4% |
| atomics and `Arc` counts | 6.5% | 7.2% | 6.6% | 6.1% | 5.8% |
| allocator | 1.0% | 0.6% | 4.5% | 6.8% | 10.9% |

### Findings

1. **A run costs 4 100–4 900 instructions whatever the shape,** about half of rc.1's. Nothing is
   framing any more on chains and fan-outs (0.6–1.4%); the cost is the run itself.
2. **The fast path's machinery is the largest phase, about 1 300 instructions per run.** On `deep`:
   `end_poll` 283, `RunFuture::poll_with` 216, `Open::run_as` 142, `Paused`'s drop 67, `pause` 64,
   the `VecDeque<Weak<dyn AnyNode>>` of runs kept 85, `run_here` 63, `keep` 52, `dispatch` 50, and
   `context::entered`, `prepare` and `ended_control` about 140 together. A synchronous body of about
   1 ns goes through the whole of a future's poll, pause and resume around it.
3. **About two fifths of every run moves data rather than deciding anything.** On `deep`, per run:
   `smallvec` 440 instructions, `core::ptr` 278, `core::mem` 152, memcpy 197 (12.5 calls per run in
   rc.1's count). Release, served and work records travel by value through `Work`; `drain_deferred`
   alone is 325 instructions per run.
4. **Framing is left only where joins remain:** 13.5% of `diamonds`, 16.8% of `tree`, and 26.6% of a
   write `equals` cuts short (`deliver_framed` is that case's largest function).
5. **A write from outside lithia allocates.** `avoidable`, one run per write, spends 10.9% in the
   allocator: about 1 080 instructions, matching the 7 allocations per detached write that
   `cargo bench --bench allocs` counts. A run on a chain makes 0.1.
6. **`create` is lifetime support: 37.4 M of 47.0 M instructions per iteration (79.4%).** Building a
   chain handle by handle sweeps at every dropped handle; `Search::supported` alone takes 17.2 M
   (36.6%), `Search::blocked` and `predecessors`' `retain` 1.2 M each, and the allocator about a
   quarter of all instructions, much of it the sweep's lists growing (`finish_grow`, `realloc`).
   rc.1's sweeps took 33.6 M of 50.4 M: the rest of creation got cheaper, the sweeps did not.
7. **The node record is 976 bytes** for a `u64` node: `Header` 888, of which `Sched` 440. The review
   of 2026-11-23 measured 888 and aimed for 400. A run touches several of its 16 cache lines.

## Timings that frame the gaps

minas-tirith, rc.2 on mimalloc, medians per write (`docs/comparative/minas-tirith` on `verify/rc2`):

| case | lithia | fastest other | ratio |
|---|---:|---:|---:|
| parallel | 238 µs | 1.43 ms (Dioxus) | lithia 6.0× faster |
| broad | 276 µs | 309 µs (Sycamore) | lithia 1.1× faster |
| deep | 31.5 µs | 5.49 µs (Sycamore) | 5.7× |
| diamonds | 11.8 µs | 1.82 µs (Sycamore) | 6.5× |
| tree | 3.36 µs | 579 ns (Sycamore) | 5.8× |
| avoidable | 789 ns | 349 ns (Dioxus) | 2.3× |
| create | 2.94 ms | 79.3 µs (Sycamore) | 37× |

From `docs/BENCHMARKS.md` (2-core machine, rc.2): 100 writes from a task lithia did not start cost
99 µs as separate batches against 14 µs batched in a lithia task; the hub sweep over 10 000 watchers
varies from 15 to 55 ms between runs. From the core sweep on minas-tirith: heavy fan-outs are 4–18%
slower than rc.1 at 4 to 16 CPUs, because the writer runs a step's runs until it has measured one as
heavy, and forgets that by the next write.

## Caveats

- Instruction counts on one CPU. Locked instructions and traffic between cores cost more than their
  count, so a change aimed at them is judged by time.
- Under valgrind the fast path's 50 µs slice expires after a few runs, so callgrind sees more task
  spawns than a native run; tokio is 0.2% of `deep` here, so the effect on these shares is small.
- `diamonds` and `tree` run counts per write are approximate; their per-run figures are too.
