# MI50 / gfx906 Hub

Community hub for LLM serving on AMD **MI50 (gfx906 — Vega 20)**: what's moving in the
tracked forks, and the standing setup notes.

> Status rows below are **auto-updated nightly**.

## Tracked repos

<!-- HUB-STATUS:BEGIN -->
### vllm

| repo | focus | updated | head | version |
|---|---|---|---|---|
| [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick) | newest vLLM base (v0.31 line) — current release gfx906/v0.31.0-final | 2026-12-24 | `31524528` | gfx906/v0.36.0rc1-final |
| [ttdxq/gfx906-vllm](https://github.com/ttdxq/gfx906-vllm) | open kernel-source fork (GDN decode stack) + RCCL gfx906 builds | 2026-12-22 | `4f49bd19` | [rocm10.2-12/22](https://github.com/ttdxq/gfx906-vllm/releases/tag/rocm10.2-12/22) |
| [bradgharrison/mi50-vllm](https://github.com/bradgharrison/mi50-vllm) | disaggregated serving + W4A8/W8A8 GPTQ GS128 kernels | 2026-12-04 | `c0b7a191` | v2.1.0 |
| [0c33/mi50-vllm-lab](https://github.com/0c33/mi50-vllm-lab) | 27B on 2× MI50 — gfx906_skinny 4-bit kernels (lab / experiments) | 2026-10-26 | `eb3b1728` | — |
| [mixa3607/ML-gfx906](https://github.com/mixa3607/ML-gfx906/blob/master/vllm-v2/README.md) | the base monorepo — vllm, llama.cpp, strata (+ more) for gfx906 | 2026-10-17 | `10d3897f` | [20261217150214](https://github.com/mixa3607/ML-gfx906/releases/tag/20261217150214) |
| [joochung/vllm-gfx906-mobydick](https://github.com/joochung/vllm-gfx906-mobydick) | PLE CPU-offload — big MoE models on 16GB cards (v0.30 line) | 2026-10-17 | `524ac6f2` | v0.30-first-good-boot |
| [ai-infos/vllm-gfx906-mobydick](https://github.com/ai-infos/vllm-gfx906-mobydick) | multi-GPU / TP4 serving (the 4×MI50 P2P guide runs on this image) | 2026-10-08 | `e7b96a5e` | — |
| [phantomic12/ML-gfx906](https://github.com/phantomic12/ML-gfx906) | mixa monorepo fork (dormant) — GitHub-hosted apt-repo build POC | 2026-08-16 | `e816905b` | [20260802001858](https://github.com/phantomic12/ML-gfx906/releases/tag/20260802001858) |
| [joe2gaan/localaiservers](https://github.com/joe2gaan/localaiservers) | vNext vLLM — closed .so runtime overlay, dense + MoE profiles, bench reports | 2026-07-01 | `3502012d` | [vnext-gfx906-rocm72-gguf-hf-repro](https://github.com/joe2gaan/localaiservers/releases/tag/vnext-gfx906-rocm72-gguf-hf-repro) |
| [cassettesgoboom/gfx906-fa-vllm](https://github.com/cassettesgoboom/gfx906-fa-vllm) | flash-attention kernels for gfx906 (feeds the gfx906_fa vLLM backend) | 2026-04-22 | `e0eb52a3` | — |

### llamacpp

| repo | focus | updated | head | version |
|---|---|---|---|---|
| [sixvolts/llamacpp-gfx906-furnace](https://github.com/sixvolts/llamacpp-gfx906-furnace) | retuned llama.cpp — 177B Qwen3.8-Flash-Next MoE (UD-Q4_K_XL) layer-split across 4× MI50, GCN weight repack + DPP warp reductions | 2026-12-22 | `99927f19` | gfx906-perf-b9607-5013b9f |
| [AlwaysLearning-dev/gfx906-llama-cpp](https://github.com/AlwaysLearning-dev/gfx906-llama-cpp/tree/dev_v2) | 2× MI50 tensor-split llama.cpp — Qwen3.8-27B Q8_0 + DFlash2 drafter; dev_v2 = Q8_0 weight repack (~434 pp tok/s) | 2026-12-02 | `19378433` | — |
| [rayakame/llama.cpp-gfx906](https://github.com/rayakame/llama.cpp-gfx906) | single-MI50 llama.cpp for Qwen3.8 27B with MTP drafting — kernels tuned for every quant that fits (Q8_0 down to IQ3) | 2026-12-02 | `6f083363` | [gfx906-v0.8.0](https://github.com/rayakame/llama.cpp-gfx906/releases/tag/gfx906-v0.8.0) |
| [mxxm-t/mx-llama.cpp](https://github.com/mxxm-t/mx-llama.cpp) | llama.cpp mx builds — Qwen3 / 3.5 GGUF quants (Q8 to Q4) on 16GB | 2026-11-18 | `557a6068` | b12717 |
| [mixa3607/ML-gfx906](https://github.com/mixa3607/ML-gfx906/blob/master/llama.cpp/README.md) | the base monorepo — vllm, llama.cpp, strata (+ more) for gfx906 | 2026-10-19 | `c163a5d9` | [20261217150214](https://github.com/mixa3607/ML-gfx906/releases/tag/20261217150214) |
| [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce) | llama.cpp fork built for MI50 — 2–8 cards over PCIe, TP + MTP/DSpark speculative decoding (DeepSeek V4 Flash, GLM-5.3-Flash, Qwen3.8) | 2026-10-07 | `3483d462` | main-b11108-3483d46 |
| [anng-phtk/rocm-vega-llama.cpp](https://github.com/anng-phtk/rocm-vega-llama.cpp) | mixed-GPU llama.cpp (Vega 64 + MI50) on ROCm 7.2 | 2026-08-25 | `602a7b55` | — |

### strata

| repo | focus | updated | head | version |
|---|---|---|---|---|
| [mixa3607/ML-gfx906](https://github.com/mixa3607/ML-gfx906/blob/master/strata/README.md) | the base monorepo — vllm, llama.cpp, strata (+ more) for gfx906 | 2026-12-13 | `66a139a1` | [20261217150214](https://github.com/mixa3607/ML-gfx906/releases/tag/20261217150214) |
| [hboyd2003/Strata](https://github.com/hboyd2003/Strata) | Strata tuned for gfx906 — rocBLAS autotune, prompt-attention env (~+7% prefill) | 2026-12-09 | `0691aeca` | [v0.2.29+0.6-gfx906](https://github.com/hboyd2003/Strata/releases/tag/v0.2.29%2B0.6-gfx906) |

### llaminar

| repo | focus | updated | head | version |
|---|---|---|---|---|
| [Llaminar/llaminar](https://github.com/Llaminar/llaminar) | standalone C++ GGUF engine with first-class MI50 (gfx906) support — Qwen 3/3.5/3.6/3.8 (dense + MoE) | 2026-12-22 | `884655e5` | [2026-12-15.1](https://github.com/Llaminar/llaminar/releases/tag/2026-12-15.1) |

### diffusion

| repo | focus | updated | head | version |
|---|---|---|---|---|
| [Archimedes1618/renaissance](https://github.com/Archimedes1618/renaissance) | diffusion models on MI50/MI60 under Windows (ZLUDA) — image, video, avatars, LoRA training; custom gfx906 kernels, 2.3–4.5× measured | 2026-12-20 | `41077a3d` | — |

<!-- HUB-STATUS:END -->

## Pick by model

The table above answers *which fork is moving*. This section answers the other question: **I want to run
model X — which engines run it on MI50, and how fast?** Every row links to the fork's own published benchmark.

How to read the rows:

- **Decode** is one user unless it says *total* (all users together). **Bold** decode is with the speculative
  decoding each fork ships (MTP, DFlash2, DSpark); *plain* is without it.
- **Prefill** is prompt processing; the prompt length the fork measured at is in brackets.
- **Cards** are MI50s; memory size and power cap are listed where the fork states them.

### Fast picks

| I want to run… | on | go with | why |
|---|---|---|---|
| Qwen3.8-27B | 1 card | [rayakame/llama.cpp-gfx906](https://github.com/rayakame/llama.cpp-gfx906) | **93.3** tok/s with MTP at Q4_1, 144.9 total at 4 users |
| Qwen3.8-27B | 2 cards | [AlwaysLearning-dev/gfx906-llama-cpp](https://github.com/AlwaysLearning-dev/gfx906-llama-cpp/tree/dev_v2) (llama.cpp, full Q8_0) or [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick) (vLLM, AWQ) | ~75–80 tok/s either way; pick by engine |
| Qwen3.8-27B | 2 × 16 GB cards | [0c33/mi50-vllm-lab](https://github.com/0c33/mi50-vllm-lab) | **73.7** tok/s with DFlash2, 200k context profile |
| Qwen3.8-27B, many users | 4 cards | [bradgharrison/mi50-vllm](https://github.com/bradgharrison/mi50-vllm) | 274.6 tok/s total at 16 users, W8A8 |
| Qwen3.8-Flash-Next | 4 cards | [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce) or [Llaminar/llaminar](https://github.com/Llaminar/llaminar) | **117–119** tok/s with MTP |
| Qwen3.8-Flash-Next | 1 card + system RAM | [hboyd2003/Strata](https://github.com/hboyd2003/Strata) | **~94** tok/s with MTP at IQ3_S |
| Qwen4-35B-A3B | 1 card | [sixvolts/llamacpp-gfx906-furnace](https://github.com/sixvolts/llamacpp-gfx906-furnace) (llama.cpp) or [ttdxq/gfx906-vllm](https://github.com/ttdxq/gfx906-vllm) (vLLM) | **102.1** / **93.8** tok/s with MTP |
| DeepSeek V4 Flash / GLM-5.3-Flash | 4–8 cards | [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce) | 79–86 tok/s decode |
| Diffusion (FLUX, Wan 2.2, LongCat avatar) | 1–2 cards, Windows | [Archimedes1618/renaissance](https://github.com/Archimedes1618/renaissance) | 2.3–2.8× on one card, 4.4–4.5× on two |

### Qwen3.8-27B (dense)

| engine | cards | quant | prefill tok/s | decode tok/s |
|---|---|---|---|---|
| [rayakame/llama.cpp-gfx906](https://github.com/rayakame/llama.cpp-gfx906/blob/HEAD/docs/benchmarks/v0.8.0.md) v0.8.0 (llama.cpp) | 1 × 32 GB, 178 W | Q4_1 | 416.9 (512) | **93.3** MTP · 41.4 plain · 144.9 total @ 4 users |
| ↳ same | 1 × 32 GB, 178 W | Q4_K_M | 402.0 (512) | **86.4** MTP · 40.5 plain · 131.0 total @ 4 users |
| ↳ same | 1 × 32 GB, 178 W | UD-Q4_K_XL | 401.7 (512) | **78.6** MTP · 38.2 plain |
| ↳ same | 1 × 32 GB, 178 W | Q8_0 | 432.6 (512) | **67.0** MTP · 27.6 plain · 136.7 total @ 4 users |
| [Llaminar/llaminar](https://github.com/Llaminar/llaminar/blob/HEAD/benchmarks/production/published/results.json) 2026-09-27.1 | 1 × 32 GB | IQ4_XS | 180 (512) | **39.2** MTP |
| ↳ same | 2 × 32 GB, TP | IQ4_XS | 247 (512) | **39.1** MTP |
| [AlwaysLearning-dev/gfx906-llama-cpp](https://github.com/AlwaysLearning-dev/gfx906-llama-cpp/blob/dev_v2/README.md) dev_v2 (llama.cpp) | 2 × 32 GB, tensor split | Q8_0 | 482 (20k) · 460 (2.5k) | **75.1** DFlash2 (suite avg) · **61.8** @ 20k ctx · 110–120 total @ 2 users |
| [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce/blob/HEAD/docs/BENCHMARKS.md) (llama.cpp) | 2 × 32 GB, TP2 | UD-Q4_K_XL | 702.1 (2048) | **69.5** MTP · 43.9 plain |
| ↳ same | 4 × 32 GB, two TP2 pairs | UD-Q4_K_XL | 943.2 (2048) | — |
| [mxxm-t/mx-llama.cpp](https://github.com/mxxm-t/mx-llama.cpp/blob/HEAD/FEATURES.md) (llama.cpp) | 2 ×, tensor split | Q8_0 | 457 (620) · 544 (16k) | **52.1** DFlash2 · **39.4** @ 16k |
| [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick/blob/HEAD/README.md) (vLLM) | 2 × 32 GB, TP2 | AWQ-INT4 | 354 (64k) · 271 (120k) | **79.1** MTP @ 2k · **42.0** @ 64k · **40.7** @ 120k |
| ↳ same, vision on, 256k, 4 slots | 2 × 32 GB, TP2 | AWQ-INT4 | ~350 | **46.0–49.3** MTP · 73.4 total @ 4 users |
| [0c33/mi50-vllm-lab](https://github.com/0c33/mi50-vllm-lab/blob/HEAD/docs/RESULTS.md) (vLLM) | 2 × 16 GB, TP2, 90 W | AWQ-INT4 | 286.4 (7.8k) · 160.4 (62.9k) | **73.7** DFlash2 · **65.1** MTP · 86.8 total @ 4 users |
| [bradgharrison/mi50-vllm](https://github.com/bradgharrison/mi50-vllm/blob/HEAD/README.md) v2.1.0 (vLLM) | 4 × 32 GB, TP4 | W8A8 GS128 | 668.5 (1k) · 445.9 (128k) | **123.1** DFlash2 · 226.5 total @ 8 · 274.6 total @ 16 |
| [ttdxq/gfx906-vllm](https://github.com/ttdxq/gfx906-vllm/blob/HEAD/README.md) (vLLM, GGUF) | 1 × 32 GB | UD-Q6_K_XL | 238.6 (16k) | 18.9 plain |

### Qwen3.8-Flash-Next (QFN / Swift 1.5, 177B MoE, `qwen4exp`)

| engine | cards | quant | prefill tok/s | decode tok/s |
|---|---|---|---|---|
| [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce/blob/HEAD/docs/BENCHMARKS.md), decode profile (llama.cpp) | 4 × 32 GB, two TP2 pairs | UD-Q4_K_XL | 1,939.2 (2048) | **119.0** MTP · 79.5 plain |
| ↳ same, prefill profile | 4 × 32 GB, layer split | UD-Q4_K_XL | 2,614.7 (2048) | **79.1** MTP · 52.3 plain |
| [Llaminar/llaminar](https://github.com/Llaminar/llaminar/blob/HEAD/docs/v2/projects/2026-11/QFN_MI50_STAGE_COMPARISON_20261118.md) | 4 × 32 GB, TP4 | UD-Q4_K_XL | 1,003 (512) · 922 (2048) | **117.0** MTP @ 512 · **79.9** @ 2048 |
| [sixvolts/llamacpp-gfx906-furnace](https://github.com/sixvolts/llamacpp-gfx906-furnace/blob/HEAD/README.md) (llama.cpp) | 4 × 32 GB, layer split | UD-Q4_K_XL | 1,977 (8192) | 49.2 plain · 104.6 total @ 6 users |
| [mxxm-t/mx-llama.cpp](https://github.com/mxxm-t/mx-llama.cpp/blob/HEAD/FEATURES.md) (llama.cpp) | 4 × | UD-Q4_K_XL | 1,047 (15.8k) | **42.5** MTP |
| [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick/blob/HEAD/docs/gfx906/DEVLOG-qwen38-flash-qsa.md) (vLLM) | 4 × 32 GB, TP4 + EP | AWQ-INT4 | — | **21.9** MTP |
| [ttdxq/gfx906-vllm](https://github.com/ttdxq/gfx906-vllm/blob/HEAD/README.md) (vLLM, GGUF) | 2 × 32 GB, TP2 | UD-IQ4_XS | 833.8 (16k) · 796.2 (256k) | 33.3 plain |
| ↳ same, Swift-1.5 | 2 × 32 GB, TP2 | IQ2_XS | 889.8 (16k) | 40.7 plain |
| [hboyd2003/Strata](https://github.com/hboyd2003/Strata/blob/HEAD/docs/bench-results/2026-10-03-community-2x-mi50/README.md) (Strata), GSQ-RCO-Coder | 2 × 16 GB, 85 W, layer split | IQ1_M | 320.9 (4k) · 522.8 (32k) | **50.1** MTP · **45.7** @ 128k |
| [hboyd2003/Strata](https://github.com/hboyd2003/Strata/blob/HEAD/docs/gfx906/README.md) v0.2.13+0.5-gfx906 (Strata) | 1 × 32 GB, 225 W + system RAM | IQ3_S | ~724 (4k) · ~822 (16k) · ~720 (100k) | **~94** MTP · **87** @ 32k |

### Qwen4-35B-A3B (MoE, 3B active)

| engine | cards | quant | prefill tok/s | decode tok/s |
|---|---|---|---|---|
| [sixvolts/llamacpp-gfx906-furnace](https://github.com/sixvolts/llamacpp-gfx906-furnace/blob/HEAD/QWEN4.md) (llama.cpp) | 1 × 32 GB | UD-Q4_K_XL | 1,119 (512) · 921 @ 32k ctx · 684 @ 250k ctx | **102.1** MTP · 77.8 plain · 50.0 plain @ 250k |
| [ttdxq/gfx906-vllm](https://github.com/ttdxq/gfx906-vllm/blob/HEAD/README.md) (vLLM, GGUF) | 1 × 32 GB | UD-Q4_K_XL | 952.5 (4k) · 949.9 (131k) | **93.8** MTP · **85.9** @ 131k prompt · 69.7 plain |
| ↳ same, community run | 2 × 16 GB, TP2 | Q4_K_M | ~1,290 | **97** MTP · **~93** @ 64k |
| [Strata](https://github.com/hboyd2003/Strata/blob/HEAD/docs/bench-results/2026-12-05-community-instinct-mi50-qwen4/README.md) 0.2.27 | 1 × 32 GB, 140 W | UD-Q8_0 | 785.8 (4k) · 752.5 (32k) | **76.2** MTP |

### More models

| model | engine | cards | quant | prefill tok/s | decode tok/s |
|---|---|---|---|---|---|
| Inkling-2-Mini (26B MoE) | [sixvolts/llamacpp-gfx906-furnace](https://github.com/sixvolts/llamacpp-gfx906-furnace/blob/HEAD/INKLING.md) | 1 × 32 GB | UD-Q4_K_XL | 1,021 (512) | **73.6** DSpark · 58.0 plain |
| Qwen3.6-35B-A3B | [Llaminar/llaminar](https://github.com/Llaminar/llaminar/blob/HEAD/benchmarks/production/published/results.json) | 1 × 32 GB | UD-IQ3_S | 831 (512) | **148.5** MTP |
| Qwen3.6-35B-A3B | [joe2gaan/localaiservers](https://github.com/joe2gaan/localaiservers/blob/HEAD/README.md) (vLLM) | 4 × 32 GB, TP4 | GGUF F16 | — | 118.9 plain |
| Qwen3.6-35B-A3B | [mxxm-t/mx-llama.cpp](https://github.com/mxxm-t/mx-llama.cpp/blob/HEAD/FEATURES.md) | 1 × | Q4_K_M | — | 86.6 plain |
| Ornith-1.5-35B (MoE) | [Llaminar/llaminar](https://github.com/Llaminar/llaminar/blob/HEAD/benchmarks/production/published/results.json) | 1 × 32 GB | Q4_K_M | 822 (512) | **166.2** MTP |
| Qwen3.5-35B-A3B | [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick/blob/HEAD/README.md) (vLLM) | 1 × 32 GB | AWQ | ~2,140 (2048) | **88.6** MTP · 66.1 plain · 193 total @ 8 users |
| Qwen3.5-122B-A10B | [Llaminar/llaminar](https://github.com/Llaminar/llaminar/blob/HEAD/benchmarks/production/published/results.json) | 4 × 32 GB + CPU experts | UD-Q8_K_XL | 171 (512) | **27.5** MTP |
| Gemma 4 26B-A4B | [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick/blob/HEAD/docs/gfx906/README.md) (vLLM) | 1 × 32 GB | AWQ 4-bit | 1,076–1,082 (3.8k) | 85.0 plain, short reply · 67.0 @ 2k |
| Gemma 4 26B-A4B | [anng-phtk/rocm-vega-llama.cpp](https://github.com/anng-phtk/rocm-vega-llama.cpp/blob/HEAD/README.md) (llama.cpp) | 1 × 16 GB | Q4_K_M | — | ~58–59 plain |
| Gemma 4 31B (dense) | [KIntegrated/vllm-gfx906-mobydick](https://github.com/KIntegrated/vllm-gfx906-mobydick/blob/HEAD/docs/gfx906/README.md) (vLLM) | 2 × 32 GB, TP2 | AWQ 4-bit | 383 | 35.8 plain · 29.3 @ 2k |
| Gemma 4 31B (dense) | [sixvolts/llamacpp-gfx906-furnace](https://github.com/sixvolts/llamacpp-gfx906-furnace/blob/HEAD/README.md) | 1 × 32 GB, 1825 MHz / 300 W | UD-Q4_K_XL | 220.3 | 27.9 plain |
| DeepSeek V4 Flash | [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce/blob/HEAD/docs/BENCHMARKS.md) | 4 × 32 GB, TP4 | IQ2XXS | 1,160.8 (2048) | **81.3** DSpark · 63.5 plain |
| DeepSeek V4.1 Flash | [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce/blob/HEAD/docs/BENCHMARKS.md) | 8 × 32 GB, two TP4 groups | Q2_K | 1,316.4 (2048) | 86.4 plain |
| GLM-5.3-Flash | [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce/blob/HEAD/docs/BENCHMARKS.md) | 4 × 32 GB, TP4 | UD-Q2_K_XL | 978.4 (2048) | **79.5** MTP · 70.2 plain |
| GLM-5.3-Flash | [benpeterson40/castagna-veloce](https://github.com/benpeterson40/castagna-veloce/blob/HEAD/docs/BENCHMARKS.md) | 8 × 32 GB, two TP4 groups | UD-Q4_K_XL | 1,298.6 (2048) | **78.9** MTP · 63.7 plain |
| MiniMax-M2.7 | [cassettesgoboom/gfx906-fa-vllm](https://github.com/cassettesgoboom/gfx906-fa-vllm/blob/HEAD/docs/performance.md) (vLLM) | 8 × 32 GB, TP8 | AWQ 4-bit | — | 27.7 plain @ 1k ctx · 7.7 @ 32k |

Diffusion: [Archimedes1618/renaissance](https://github.com/Archimedes1618/renaissance) runs FLUX.2 / FLUX 3 Klein,
Ideogram 4.6, Wan 2.2 and LongCat-Video-Avatar on gfx906 under Windows (ZLUDA): 2.3–2.8× faster than its fp16
baseline on one card, 4.4–4.5× on two. Its published timings are from an MI60 (same gfx906 silicon).

## Common info

### gfx906 Discord

[gfx906 Discord invite](https://discord.gg/VSqu8gXq2) — the MI50 / gfx906 community.

### P2P Guide

[mi50-p2p-fixes](https://github.com/DByte308/mi50-p2p-fixes) — DByte308's PCIe P2P write-up for the MI50 (X99 three-gate story + four-MI50 + 7900 XTX case study).

[mi50-p2p-check.sh](https://github.com/hermesbradgharrison/gfx906-hub/raw/main/tools/mi50-p2p-check.sh) — run it on any MI50 box: gate-by-gate P2P diagnosis, every failure with a why+fix (`--deep` adds the byte-verified GPU-to-GPU copy).

### MI50 VBIOS reference

[MI50 32GB VBIOS](https://gist.github.com/evilJazz/14a4c82a67f2c52a6bb5f9cea02f5e13)
— evilJazz's consolidated VBIOS ROM reference: the ROM matrix (P2P support, ReBAR,
power caps, clocks), original vs modified PCB, amdvbflash flashing, and UPP overrides.

## Change log


[CHANGELOG.md](CHANGELOG.md) — every repo move, newest first.

<!-- HUB-FOOTER:BEGIN -->
_Hub status last updated: 2026-12-24 — 19 tracked, 0 unreachable._
<!-- HUB-FOOTER:END -->
