# Hi, I'm GTilor 👋

Graduate student in Mathematics at **Beijing Jiaotong University (BJTU)**, working at the intersection of **Math × AI** — focusing on **LLM alignment & mechanistic interpretability**, **GPU / AI infrastructure (CUDA & Triton)**, and occasional notes on investing.

[![Blog](https://img.shields.io/badge/Blog-gtilor.github.io-2563EB?style=flat-square&logo=rss&logoColor=white)](https://gtilor.github.io/)
[![Email](https://img.shields.io/badge/Email-lvguo0829%40gmail.com-4B5563?style=flat-square&logo=gmail&logoColor=white)](mailto:lvguo0829@gmail.com)

---

## Research & AI Infrastructure

- **[qwen3-moe-reward-subsystem](https://github.com/GTilor/qwen3-moe-reward-subsystem)** — *Mechanistic Interpretability · Qwen3-30B-A3B · vLLM*
  - Reproduced sparse value neurons on `Qwen3-30B-A3B` (`MATH-500`): **1% (21/2048)** Layer-36 neurons reach **0.832 ROC-AUC** from the question prompt alone.
  - Proposed **MoE Router Value Probes** using only 128-dim router probabilities (**0.794 AUC** at Layer 24; **0.767 AUC** with just **7/128** experts at Layer 36), plus Layer-8 causal ablation isolating massive-activation failure modes.

- **[fuld-cuda](https://github.com/GTilor/fuld-cuda)** — *CUDA C++17 (`float4`) · Triton · CUDA Graphs*
  - High-performance GPU implementation and theoretical errata for ICML 2020 FULD: corrected generalized-temperature Eq. (19) (cutting stationary L1 error by >50%, `0.0530 → 0.0231`) and isolated the original codebase's `/2` learning-rate confound.
  - Replaced a 32 MB CPU lookup table with a pole-free `(3,4)` rational approximation + flat-buffer fused kernels: **242.4 GB/s** effective bandwidth on Tesla T4 (**+6%** vs. PyTorch `SGD(fused=True)`), **5.15×** end-to-end speedup via 10-step CUDA Graph capture, and **26.35B steps/s** register-resident sampling.

- **[llm-spike-fuld-study](https://github.com/GTilor/llm-spike-fuld-study)** — *LLM Pretraining Dynamics · Optimization · Controlled Ablations*
  - Single-pass domain-shift benchmark (`Python → PG-19`, **384** held-out trajectories) pinpointing **569×** dormant preconditioner amplification mismatch as the primary driver of shift-induced loss spikes.
  - Proved a prior-scale floor cuts new-domain false suppression by **6.86×** (`38.81% → 5.66%`), while rigorously falsifying redescending FULD updates against flat-top saturation and tuned `AdamW + GradClip`.

## Open-Source Tools

- **[dsh-session-delete](https://github.com/GTilor/dsh-session-delete)** [![GitHub stars](https://img.shields.io/github/stars/GTilor/dsh-session-delete?style=flat-square)](https://github.com/GTilor/dsh-session-delete/stargazers) [![npm version](https://img.shields.io/npm/v/dsh-session-delete-lite?style=flat-square)](https://www.npmjs.com/package/dsh-session-delete-lite) [![npm downloads](https://img.shields.io/npm/dm/dsh-session-delete-lite?style=flat-square)](https://www.npmjs.com/package/dsh-session-delete-lite)
  - Minimal DeepSeek Harness (DSH) plugin (`dsh-session-delete-lite`) adding a one-click **Delete session** action to the sidebar.

## Tech Stack

- **LLM & Research:** PyTorch, vLLM, Hugging Face Transformers, Mechanistic Interpretability
- **GPU & Systems:** CUDA C++17, Triton, CUDA Graphs, Kernel Profiling
- **Languages:** Python, C++, JavaScript / Node.js

## Selected Writing

- **2026-05-22** · [Byte-Pair Encoding (BPE) Explained](https://gtilor.github.io/2026/05/22/bpe-explained/) *(ZH)* — Tokenization fundamentals and the first data pipeline step for LLMs
- **2026-05-17** · [nanoGPT Explained from Scratch](https://gtilor.github.io/2026/05/17/nanogpt-explained/) *(ZH)* — Building, training, and running inference on a GPT model end to end
- **2026-04-03** · [Jevons Paradox in the Age of AI](https://gtilor.github.io/2026/04/03/jevons-paradox-ai-era/) *(ZH)* — Reflections on AI efficiency, induced demand, and investing
