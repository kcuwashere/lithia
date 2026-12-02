<!-- SPDX-FileCopyrightText: 2026 lithia Authors -->
<!-- SPDX-License-Identifier: MPL-2.0 -->

# Comparison results

Written by `.github/scripts/compare_plot.py` from the JSON files beside it, which `crates/compare` writes on GitHub-hosted runners. Times are per iteration: one write, then reading every leaf. Each sample times enough iterations to take about 10 ms, and each library's values are checked after every sample.

## Linux

GitHub-hosted ubuntu26 (20261122.9.1); AMD EPYC 9V45 96-Core Processor, 2 cores, 4 threads, 16 GiB; rustc 1.97.0 (2d8144b78 2026-07-07), release build, system allocator; tokio 1.54.1; commit `edd525958382`, run 46847046442, 2026-12-02.

- **lithia** (`lithia-core` 1.0.0-rc.2): SourceNode and DerivedNode from node!; as #[lithia::main] runs it: a lithia scope in block_on on a multi-threaded tokio runtime with a worker per logical core; flush() after each write, then every leaf is read.
- **leptos** (`reactive_graph` 0.2.16): ArcRwSignal and ArcMemo, Leptos's thread-safe reference-counted signals and memos; on one thread; after each write every leaf is read, and memos recompute when read.
- **dioxus** (`dioxus-signals` 0.7.10): Signal and Memo in a VirtualDom with an empty app; on one thread; process_events() after each write, then every leaf is read.
- **sycamore** (`sycamore-reactive` 0.9.4): create_signal and create_selector in a root; on one thread; memos recompute as a write propagates, then every leaf is read.

| case | lithia | leptos | dioxus | sycamore |
|---|---:|---:|---:|---:|
| parallel | 556 µs (547 µs–593 µs) | 1.89 ms (1.87 ms–1.91 ms) | 1.82 ms (1.81 ms–1.84 ms) | 1.80 ms (1.79 ms–1.86 ms) |
| deep | 45.0 µs (44.5 µs–46.2 µs) | 404 µs (397 µs–418 µs) | 38.4 µs (38.1 µs–39.3 µs) | 4.93 µs (4.88 µs–4.98 µs) |
| broad | 289 µs (287 µs–294 µs) | 1.41 ms (1.39 ms–1.46 ms) | 543 µs (539 µs–550 µs) | 298 µs (294 µs–300 µs) |
| diamonds | 16.1 µs (15.9 µs–16.4 µs) | 659 µs (646 µs–696 µs) | 13.3 µs (13.1 µs–13.4 µs) | 1.64 µs (1.63 µs–1.66 µs) |
| tree | 4.68 µs (4.61 µs–4.82 µs) | 7.01 µs (6.93 µs–7.50 µs) | 4.17 µs (4.11 µs–4.24 µs) | 530 ns (518 ns–1.26 µs) |
| avoidable | 1.09 µs (1.06 µs–1.21 µs) | 20.1 µs (19.9 µs–20.7 µs) | 423 ns (420 ns–435 ns) | 871 ns (859 ns–1.46 µs) |
| create | 6.11 ms (6.01 ms–6.42 ms) | 632 µs (623 µs–914 µs) | 1.26 ms (1.24 ms–1.53 ms) | 162 µs (157 µs–166 µs) |

| nodes | lithia | leptos | dioxus | sycamore |
|---:|---:|---:|---:|---:|
| 10 | 124 µs (122 µs–132 µs) | 289 µs (285 µs–311 µs) | 285 µs (283 µs–286 µs) | 284 µs (281 µs–288 µs) |
| 30 | 292 µs (287 µs–299 µs) | 873 µs (863 µs–968 µs) | 870 µs (857 µs–890 µs) | 854 µs (846 µs–861 µs) |
| 100 | 808 µs (799 µs–907 µs) | 2.85 ms (2.84 ms–2.97 ms) | 2.89 ms (2.84 ms–2.99 ms) | 2.81 ms (2.78 ms–2.83 ms) |
| 300 | 2.31 ms (2.26 ms–2.50 ms) | 8.61 ms (8.26 ms–8.71 ms) | 8.66 ms (8.53 ms–8.93 ms) | 8.45 ms (8.35 ms–8.69 ms) |
| 1 000 | 7.78 ms (7.57 ms–7.95 ms) | 29.6 ms (29.0 ms–30.6 ms) | 29.3 ms (28.9 ms–30.0 ms) | 28.7 ms (28.5 ms–33.0 ms) |
| 3 000 | 23.2 ms (22.5 ms–24.3 ms) | 94.9 ms (93.3 ms–114 ms) | 91.3 ms (88.8 ms–94.1 ms) | 89.2 ms (87.4 ms–90.5 ms) |
| 10 000 | 77.8 ms (76.2 ms–82.9 ms) | 385 ms (378 ms–418 ms) | 319 ms (307 ms–332 ms) | 315 ms (311 ms–370 ms) |

| rounds of work per node | lithia | leptos | dioxus | sycamore |
|---:|---:|---:|---:|---:|
| 0 | 30.0 µs (29.8 µs–30.3 µs) | 30.5 µs (30.1 µs–32.9 µs) | 24.5 µs (24.0 µs–25.4 µs) | 3.97 µs (3.96 µs–4.46 µs) |
| 2 500 | 117 µs (114 µs–119 µs) | 252 µs (250 µs–255 µs) | 253 µs (250 µs–265 µs) | 232 µs (229 µs–233 µs) |
| 5 000 | 181 µs (179 µs–189 µs) | 485 µs (481 µs–499 µs) | 478 µs (475 µs–483 µs) | 456 µs (454 µs–459 µs) |
| 7 500 | 239 µs (236 µs–242 µs) | 703 µs (697 µs–714 µs) | 720 µs (707 µs–731 µs) | 687 µs (681 µs–695 µs) |
| 10 000 | 306 µs (303 µs–309 µs) | 928 µs (923 µs–933 µs) | 939 µs (935 µs–1.67 ms) | 913 µs (906 µs–919 µs) |
| 12 500 | 372 µs (366 µs–378 µs) | 1.16 ms (1.15 ms–1.19 ms) | 1.17 ms (1.15 ms–1.19 ms) | 1.15 ms (1.12 ms–1.19 ms) |
| 15 000 | 439 µs (423 µs–493 µs) | 1.38 ms (1.36 ms–1.42 ms) | 1.38 ms (1.38 ms–1.40 ms) | 1.40 ms (1.38 ms–1.59 ms) |
| 17 500 | 501 µs (486 µs–764 µs) | 1.61 ms (1.60 ms–1.74 ms) | 1.62 ms (1.61 ms–1.63 ms) | 1.61 ms (1.59 ms–1.63 ms) |
| 20 000 | 559 µs (549 µs–685 µs) | 1.82 ms (1.80 ms–1.85 ms) | 1.84 ms (1.83 ms–1.86 ms) | 1.88 ms (1.87 ms–1.90 ms) |

Each cell: median (fastest–slowest sample).

## macOS

GitHub-hosted macos26 (20261123.0526.1); Apple M1 (Virtual), 3 cores, 7 GiB; rustc 1.97.0 (2d8144b78 2026-07-07), release build, system allocator; tokio 1.54.1; commit `edd525958382`, run 46847046442, 2026-12-02.

- **lithia** (`lithia-core` 1.0.0-rc.2): SourceNode and DerivedNode from node!; as #[lithia::main] runs it: a lithia scope in block_on on a multi-threaded tokio runtime with a worker per logical core; flush() after each write, then every leaf is read.
- **leptos** (`reactive_graph` 0.2.16): ArcRwSignal and ArcMemo, Leptos's thread-safe reference-counted signals and memos; on one thread; after each write every leaf is read, and memos recompute when read.
- **dioxus** (`dioxus-signals` 0.7.10): Signal and Memo in a VirtualDom with an empty app; on one thread; process_events() after each write, then every leaf is read.
- **sycamore** (`sycamore-reactive` 0.9.4): create_signal and create_selector in a root; on one thread; memos recompute as a write propagates, then every leaf is read.

| case | lithia | leptos | dioxus | sycamore |
|---|---:|---:|---:|---:|
| parallel | 1.65 ms (1.11 ms–2.63 ms) | 3.20 ms (2.83 ms–4.79 ms) | 3.89 ms (3.08 ms–6.11 ms) | 2.97 ms (2.67 ms–3.78 ms) |
| deep | 55.7 µs (42.2 µs–96.4 µs) | 496 µs (419 µs–940 µs) | 70.7 µs (46.0 µs–127 µs) | 5.68 µs (5.02 µs–9.27 µs) |
| broad | 646 µs (300 µs–1.69 ms) | 2.65 ms (2.06 ms–4.24 ms) | 1.29 ms (736 µs–2.54 ms) | 578 µs (523 µs–700 µs) |
| diamonds | 25.0 µs (13.6 µs–45.0 µs) | 926 µs (771 µs–1.76 ms) | 23.1 µs (15.9 µs–46.2 µs) | 2.04 µs (1.79 µs–2.96 µs) |
| tree | 6.86 µs (5.01 µs–9.91 µs) | 8.30 µs (6.34 µs–15.8 µs) | 6.07 µs (4.70 µs–12.4 µs) | 693 ns (627 ns–850 ns) |
| avoidable | 1.97 µs (942 ns–2.77 µs) | 39.4 µs (16.9 µs–70.5 µs) | 771 ns (566 ns–1.26 µs) | 1.45 µs (1.37 µs–2.24 µs) |
| create | 6.52 ms (4.94 ms–10.3 ms) | 567 µs (464 µs–1.11 ms) | 2.41 ms (1.59 ms–3.87 ms) | 128 µs (108 µs–279 µs) |

| nodes | lithia | leptos | dioxus | sycamore |
|---:|---:|---:|---:|---:|
| 10 | 346 µs (244 µs–533 µs) | 565 µs (479 µs–664 µs) | 534 µs (419 µs–1.09 ms) | 555 µs (444 µs–901 µs) |
| 30 | 852 µs (740 µs–1.49 ms) | 1.55 ms (1.37 ms–1.81 ms) | 1.79 ms (1.58 ms–3.27 ms) | 1.53 ms (1.27 ms–2.04 ms) |
| 100 | 2.12 ms (1.80 ms–3.90 ms) | 5.20 ms (4.36 ms–6.44 ms) | 5.76 ms (4.12 ms–7.94 ms) | 4.91 ms (4.24 ms–6.61 ms) |
| 300 | 8.51 ms (5.22 ms–28.7 ms) | 15.6 ms (13.9 ms–17.0 ms) | 16.9 ms (14.5 ms–45.6 ms) | 15.9 ms (13.0 ms–19.6 ms) |
| 1 000 | 18.5 ms (15.2 ms–22.9 ms) | 55.9 ms (47.2 ms–69.2 ms) | 54.7 ms (47.8 ms–72.0 ms) | 48.1 ms (44.1 ms–57.0 ms) |
| 3 000 | 59.0 ms (49.7 ms–75.3 ms) | 190 ms (177 ms–229 ms) | 188 ms (169 ms–242 ms) | 157 ms (143 ms–194 ms) |
| 10 000 | 188 ms (163 ms–314 ms) | 895 ms (647 ms–1.09 s) | 666 ms (565 ms–817 ms) | 599 ms (503 ms–869 ms) |

| rounds of work per node | lithia | leptos | dioxus | sycamore |
|---:|---:|---:|---:|---:|
| 0 | 36.7 µs (25.3 µs–306 µs) | 39.1 µs (27.2 µs–62.2 µs) | 39.7 µs (26.1 µs–82.6 µs) | 8.25 µs (5.72 µs–11.6 µs) |
| 2 500 | 272 µs (225 µs–371 µs) | 484 µs (354 µs–685 µs) | 512 µs (382 µs–956 µs) | 391 µs (347 µs–648 µs) |
| 5 000 | 471 µs (408 µs–2.13 ms) | 904 µs (694 µs–1.67 ms) | 887 µs (682 µs–1.27 ms) | 887 µs (694 µs–1.09 ms) |
| 7 500 | 587 µs (503 µs–837 µs) | 1.28 ms (1.01 ms–1.94 ms) | 1.40 ms (1.04 ms–2.00 ms) | 1.09 ms (1.00 ms–1.69 ms) |
| 10 000 | 600 µs (543 µs–795 µs) | 1.80 ms (1.43 ms–2.24 ms) | 1.63 ms (1.42 ms–2.17 ms) | 1.64 ms (1.34 ms–2.39 ms) |
| 12 500 | 1.00 ms (764 µs–1.16 ms) | 2.02 ms (1.73 ms–2.57 ms) | 2.26 ms (1.72 ms–6.67 ms) | 2.05 ms (1.65 ms–4.05 ms) |
| 15 000 | 1.15 ms (879 µs–2.13 ms) | 2.67 ms (2.00 ms–4.76 ms) | 2.23 ms (1.96 ms–2.71 ms) | 2.75 ms (2.28 ms–3.70 ms) |
| 17 500 | 1.70 ms (995 µs–2.26 ms) | 3.14 ms (2.42 ms–4.72 ms) | 2.54 ms (2.29 ms–3.55 ms) | 2.63 ms (2.41 ms–3.48 ms) |
| 20 000 | 1.09 ms (980 µs–1.58 ms) | 3.28 ms (3.07 ms–4.60 ms) | 2.91 ms (2.72 ms–4.96 ms) | 3.29 ms (2.67 ms–5.61 ms) |

Each cell: median (fastest–slowest sample).

## Windows

GitHub-hosted win25-vs2026 (20261123.321.1); AMD EPYC 7763 64-Core Processor, 2 cores, 4 threads, 16 GiB; rustc 1.97.0 (2d8144b78 2026-07-07), release build, system allocator; tokio 1.54.1; commit `edd525958382`, run 46847046442, 2026-12-02.

- **lithia** (`lithia-core` 1.0.0-rc.2): SourceNode and DerivedNode from node!; as #[lithia::main] runs it: a lithia scope in block_on on a multi-threaded tokio runtime with a worker per logical core; flush() after each write, then every leaf is read.
- **leptos** (`reactive_graph` 0.2.16): ArcRwSignal and ArcMemo, Leptos's thread-safe reference-counted signals and memos; on one thread; after each write every leaf is read, and memos recompute when read.
- **dioxus** (`dioxus-signals` 0.7.10): Signal and Memo in a VirtualDom with an empty app; on one thread; process_events() after each write, then every leaf is read.
- **sycamore** (`sycamore-reactive` 0.9.4): create_signal and create_selector in a root; on one thread; memos recompute as a write propagates, then every leaf is read.

| case | lithia | leptos | dioxus | sycamore |
|---|---:|---:|---:|---:|
| parallel | 785 µs (765 µs–1.04 ms) | 2.44 ms (2.43 ms–2.53 ms) | 2.45 ms (2.43 ms–2.47 ms) | 2.40 ms (2.39 ms–2.46 ms) |
| deep | 64.3 µs (63.7 µs–66.5 µs) | 770 µs (768 µs–778 µs) | 73.6 µs (73.1 µs–79.2 µs) | 8.96 µs (8.91 µs–9.18 µs) |
| broad | 502 µs (486 µs–598 µs) | 2.93 ms (2.89 ms–4.79 ms) | 1.08 ms (1.05 ms–1.43 ms) | 522 µs (515 µs–768 µs) |
| diamonds | 24.2 µs (24.1 µs–24.9 µs) | 1.51 ms (1.48 ms–2.66 ms) | 22.7 µs (22.5 µs–22.9 µs) | 3.47 µs (3.45 µs–3.57 µs) |
| tree | 7.00 µs (6.95 µs–7.12 µs) | 12.8 µs (12.7 µs–13.1 µs) | 7.97 µs (7.90 µs–11.3 µs) | 1.28 µs (1.27 µs–1.36 µs) |
| avoidable | 1.72 µs (1.72 µs–1.73 µs) | 30.2 µs (30.1 µs–48.2 µs) | 789 ns (779 ns–793 ns) | 1.35 µs (1.35 µs–1.39 µs) |
| create | 7.16 ms (6.91 ms–8.03 ms) | 1.24 ms (1.10 ms–1.31 ms) | 2.01 ms (1.92 ms–2.79 ms) | 244 µs (243 µs–409 µs) |

| nodes | lithia | leptos | dioxus | sycamore |
|---:|---:|---:|---:|---:|
| 10 | 185 µs (175 µs–226 µs) | 380 µs (378 µs–389 µs) | 381 µs (379 µs–392 µs) | 375 µs (374 µs–381 µs) |
| 30 | 431 µs (423 µs–460 µs) | 1.15 ms (1.14 ms–1.16 ms) | 1.14 ms (1.14 ms–1.16 ms) | 1.12 ms (1.12 ms–1.15 ms) |
| 100 | 1.15 ms (1.12 ms–1.19 ms) | 3.82 ms (3.80 ms–3.93 ms) | 3.83 ms (3.81 ms–4.04 ms) | 3.76 ms (3.74 ms–3.77 ms) |
| 300 | 3.22 ms (3.16 ms–3.34 ms) | 11.6 ms (11.6 ms–12.2 ms) | 11.6 ms (11.5 ms–11.7 ms) | 11.3 ms (11.3 ms–11.6 ms) |
| 1 000 | 10.5 ms (10.4 ms–13.9 ms) | 40.3 ms (40.1 ms–40.7 ms) | 39.4 ms (38.9 ms–40.7 ms) | 38.0 ms (37.9 ms–38.9 ms) |
| 3 000 | 31.4 ms (31.2 ms–40.7 ms) | 135 ms (134 ms–137 ms) | 122 ms (121 ms–123 ms) | 117 ms (116 ms–118 ms) |
| 10 000 | 105 ms (105 ms–116 ms) | 607 ms (604 ms–613 ms) | 421 ms (420 ms–427 ms) | 423 ms (418 ms–435 ms) |

| rounds of work per node | lithia | leptos | dioxus | sycamore |
|---:|---:|---:|---:|---:|
| 0 | 111 µs (106 µs–116 µs) | 43.5 µs (43.3 µs–44.7 µs) | 39.6 µs (39.4 µs–40.0 µs) | 7.85 µs (7.77 µs–8.13 µs) |
| 2 500 | 211 µs (204 µs–243 µs) | 344 µs (342 µs–389 µs) | 340 µs (339 µs–365 µs) | 311 µs (307 µs–325 µs) |
| 5 000 | 290 µs (285 µs–304 µs) | 642 µs (641 µs–664 µs) | 640 µs (638 µs–669 µs) | 608 µs (606 µs–616 µs) |
| 7 500 | 374 µs (366 µs–385 µs) | 943 µs (939 µs–954 µs) | 941 µs (936 µs–955 µs) | 907 µs (904 µs–934 µs) |
| 10 000 | 462 µs (453 µs–571 µs) | 1.24 ms (1.24 ms–1.25 ms) | 1.24 ms (1.24 ms–1.30 ms) | 1.21 ms (1.20 ms–1.22 ms) |
| 12 500 | 542 µs (530 µs–572 µs) | 1.54 ms (1.54 ms–1.57 ms) | 1.54 ms (1.54 ms–1.55 ms) | 1.50 ms (1.50 ms–1.58 ms) |
| 15 000 | 617 µs (607 µs–653 µs) | 1.84 ms (1.83 ms–1.85 ms) | 1.85 ms (1.83 ms–1.93 ms) | 1.81 ms (1.80 ms–1.85 ms) |
| 17 500 | 707 µs (688 µs–763 µs) | 2.14 ms (2.14 ms–2.15 ms) | 2.14 ms (2.14 ms–2.15 ms) | 2.12 ms (2.10 ms–2.16 ms) |
| 20 000 | 783 µs (765 µs–830 µs) | 2.44 ms (2.43 ms–2.54 ms) | 2.45 ms (2.43 ms–2.47 ms) | 2.42 ms (2.40 ms–2.47 ms) |

Each cell: median (fastest–slowest sample).
