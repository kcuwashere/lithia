<!-- SPDX-FileCopyrightText: 2026 lithia Authors -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# rc.3 optimizations

Research into lithia's performance after 1.0.0-rc.2, by the scheduling research's method: profile,
hypotheses, culling, pre-registered experiments on branches, measured verdicts, one adoption pull
request. lita is performance sensitive and reaches lithia through lithion, so the aim is what a
control plane feels: the cost of a run, of creating and freeing nodes, and allocations and stalls on
paths taken every frame.

- [PROTOCOL.md](PROTOCOL.md): the procedure, the branch and folder rules, the measurement rules.
- [HYPOTHESES.md](HYPOTHESES.md): the candidates O1–O10, with proposed decisions to cull.
- [survey/profile.md](survey/profile.md): where rc.2 spends its instructions, and the tools that
  measured it.

## Direction for rc.3 (maintainer, 2026-12-02)

1. **Faster TLA+ models**, so development iterates quickly (`research/tla-performance/main`, under
   way); this hub merges its adopted models before round 1 starts.
2. **Cells through `node!`, if it fits.** If `node!` gains what lithion's cells have and nodes lack,
   multiple outputs and `emit`, cells merge back into lithia and `node!` provides both.
   `node!` takes none of the cells' constraints (scopes, restricted bodies, keyless identity), now or
   as a separate macro: lithia is for flexibility and ease of use, and constraining an established
   API is a bad idea. Optimizing constraints belong to lita's `process!` (the maintainer, 2026-12-03).
3. **Ports in place of stores.** Ports so easy to use that a dedicated store is never wanted: a
   "store" is any node with many ports, within the ports' limits (at most 62 today, no reactive
   nested fields).
4. **Performance** of all of it profiled and tested, beside O1–O10.

Items 2 and 3 need design evaluation and research before implementation: a design track of its own
in this round (survey of how other libraries do stores and multi-output nodes, then hypotheses with
the API and the cost of each), measured with the same method.

## Status

Waiting for rc.2. Round 1 starts once 1.0.0-rc.2 is on `nightly` and published:

1. Cull HYPOTHESES.md with the maintainer.
2. Add tail latency and allocations per iteration to `crates/compare` on this hub, if culled *go*.
3. Set `BASE` to rc.2's `nightly` commit and merge that commit into this hub.
4. Dry-run `run_all.py`, `instructions.py` and `ab_time.py` here (copied from the scheduling hub,
   untested at this path), and measure `baseline`.
5. Start wave 1.
