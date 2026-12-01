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

## Status

Waiting for rc.2. Round 1 starts once 1.0.0-rc.2 is on `nightly` and published:

1. Cull HYPOTHESES.md with the maintainer.
2. Add tail latency and allocations per iteration to `crates/compare` on this hub, if culled *go*.
3. Set `BASE` to rc.2's `nightly` commit and merge that commit into this hub.
4. Dry-run `run_all.py`, `instructions.py` and `ab_time.py` here (copied from the scheduling hub,
   untested at this path), and measure `baseline`.
5. Start wave 1.
