### Bare-metal AI, weird silicon & machine-verified maths — Somerset, UK

I run trading businesses by day and push local AI kernels, exotic hardware (RTX 5090, M3 Ultra 512 GB, Graphcore C2 IPU, AMD Kria KV260 FPGA), and Lean 4 proofs by night. Every number below is measured on real hardware or kernel-verified.

---

### Bare-Metal Silicon & Ternary AI

| Repo | What it does | Headline result |
| :--- | :--- | :--- |
| [**blackwell-ternary-sm120a**](https://github.com/Samuel-Tucker/blackwell-ternary-sm120a) | Native Blackwell `sm_120a` ternary CUDA kernels (`2.00` & `1.60 bpw`) for BitNet-b1.58-2B-4T | **3.00× tok/J** at B=1, **38.44 tok/J** at B=64 |
| [**ternary-125bpw-lop3-z31**](https://github.com/Samuel-Tucker/ternary-125bpw-lop3-z31) | 1.25-bpw `lop3` ternary unpackers + 13-`lop3` `SUM_8` across GPU, IPU & FPGA | **5.11 T-TMAC/s** on RTX 3090 + Graphcore C2 IPU + KV260 + **21 Lean 4 theorems** |
| [**kv260-vs-gpu-joules-showdown**](https://github.com/Samuel-Tucker/kv260-vs-gpu-joules-showdown) | Live 3-way silicon Joules/solve energy benchmark | AMD Kria KV260 (`3.56–3.61 W` INA260) vs RTX 5090 vs RTX 3090 |
| [**m3-ultra-512gb-physics**](https://github.com/Samuel-Tucker/m3-ultra-512gb-physics) | First-principles Metal 4 kernels, MLX/MoE speculative & KV architectures | Raw JSON measurements on **Apple M3 Ultra 512 GB** |
| [**m5-max-128gb-physics**](https://github.com/Samuel-Tucker/m5-max-128gb-physics) | Metal 4 NAX kernels, ARMv9 SME2/ANE/DRAM physics & verified synthesis | Raw measurements on **Apple M5 Max 128 GB** |
| [**rtx3090-24gb-physics**](https://github.com/Samuel-Tucker/rtx3090-24gb-physics) | Bare-metal CUDA (`sm_86`) kernels, real-model benchmarks & honest kills | **24 GB RTX 3090** LLM inference |
| [**rtx3070-8gb-physics**](https://github.com/Samuel-Tucker/rtx3070-8gb-physics) | First-principles CUDA kernels & `llama.cpp` M=8 valley benchmarks | **8 GB RTX 3070 Laptop** LLM inference |

---

### Lean 4 Proofs, Combinatorics & Cryptanalysis

| Repo | What it does | Headline result |
| :--- | :--- | :--- |
| [**zpoly-sub1m**](https://github.com/Samuel-Tucker/zpoly-sub1m) | Sub-1M rank-7 matroid Z-polynomial non-log-concavity counterexamples | `\|E\| = 782,270` (**38.15× smaller**) + pure-kernel Lean 4 certificate |
| [**pg2q-arc-records-lean4**](https://github.com/Samuel-Tucker/pg2q-arc-records-lean4) | New `(n,r)`-arc lower-bound improvements in `PG(2,17)` over Simeon Ball's UPC table | `(115,8)`, `(185,12)`, `(222,14)` + **15 zero-axiom Lean 4 certificates** |
| [**lrs-multiblock-sharp-conductor**](https://github.com/Samuel-Tucker/lrs-multiblock-sharp-conductor) | One-shot 2D-conductor multi-block Linearized Reed-Solomon cryptanalysis | Up to `l=8` blocks (`n=88`, `GF(2^44)`) + **11 Lean 4 theorems** |
| [**frankl-biregular-high-girth**](https://github.com/Samuel-Tucker/frankl-biregular-high-girth) | Machine-verified proofs for Frankl's union-closed conjecture | `(d,3)`-biregular high-girth hypergraphs (all `d ≥ 3`) + zero-LLL girth `≥ 6` tail |
| [**b2g-squares**](https://github.com/Samuel-Tucker/b2g-squares) | Dual-verified exact global optima `F_1, F_2, F_3(square_N)` (`N=1..50`) | OEIS format + 13 machine-verified large-N `B_2[g]` subsets |
| [**z-ransac-plus**](https://github.com/Samuel-Tucker/z-ransac-plus) | Exact recovery of low-cover Boolean polynomials (ANF) over `GF(2)` under noise | CPU/OpenMP & CUDA, EPFL/HWMCC census & paper (MIT) |

---

### Developer & Local-AI Tools

- [**tab-agent**](https://github.com/Samuel-Tucker/tab-agent) — Chrome MV3 side-panel extension + Bun daemon pinning persistent Claude Code & Antigravity CLI sessions to individual browser tabs.
- [**tentbag**](https://github.com/Samuel-Tucker/tentbag) — Lossless packer for cold AI model folders (`safetensors` / GGUF) — get every byte back with one command.
- [**Inference-Ledger**](https://github.com/Samuel-Tucker/Inference-Ledger) — Append-only log of local-model tuning experiments + CLI/skill for what to try next on your hardware.

---

X: [@scanningwithsam](https://x.com/scanningwithsam)
