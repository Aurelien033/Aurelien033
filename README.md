# Christien Antonio (`Aurelien033`)

**Independent AI Researcher & Systems Engineer** · Tampa, FL
[Hugging Face (`Aurelien33`)](https://huggingface.co/Aurelien33) · [LinkedIn](https://www.linkedin.com/in/christien-antonio/) · [Flagship Repo (`Aurelius`)](https://github.com/Aurelien033/Aurelius)

> *Falsification first: every claim carries its measured scope, and null or falsified results stay published.*

---

## Active Flagship Research — `Aurelius-Zero-4B-A1B`

From-scratch pretraining of a looped hybrid linear-attention + MoE architecture:

- **Architecture:** 20 unique blocks / 32 executions (`4 prelude + 12 looped core × 2 + 4 tail`), **3:1 Gated DeltaNet + GQA** hybrid (`24 GDN + 8 GQA`), 4-stream `xHC`, tied `32,768` vocab with native `<|think|>` / `</think>` tokens.
- **Scale & Upcycling:** `3.457B` Stage-1 (`23` routed + `1` shared + `1` active) → `4.086B` Stage-2 (`28` routed experts via zero-shock squared-gain hierarchical upcycling), **~1.06B active MACs/token**.
- **Live Status (2026-12-12):** Stage-1 reached **1.105B tokens** (`step 16,860`, `val_loss = 2.2247` at step `16,800`) pre-move and resumed cleanly from `ckpt_step_016500` with lossless `a_proj`/`b_proj` Muon→AdamW migration. Completed **18 Dec 12 Kaggle pilots/audits** (`ns4_then_ns10_cooldown`, `wd_003`, `gate_lr_10x`, `arm4_omega_gptoss_full` won; `SAGE-CLR`, `crosspass_r16`, stochastic depth dropout rejected; `OpenThoughts-114k` flagged at `dup_frac=0.998`) and **5-branch DiLoCo pre-merge verification** (`538` keys, `0` non-finite deltas, `19.41 dB` real-ckpt MXFP4 SQNR). Stage-2 v3 shards (`7B` stable + `3B` anneal) and opt-in zero-shock reasoning stack (`MTP`, `LoopSpec`, `Aurelius-Think v2`, `Aurelius-IM³`) are CPU-verified and staged.

---

## Published Models, Breakthroughs & Audited Falsifications

| Work | Key Verified Result |
|---|---|
| **[Aurelius-9B](https://huggingface.co/Aurelien33/Aurelius-9B)** | Public, non-gated Apache-2.0 merged BF16 hybrid (`24 GDN + 8 GQA`). P3 RLVR from-base passed **+4.77 pp** Mean4 (`n=840`); thinking-budget study achieved **0.66×–0.76×** tokens with no accuracy loss. |
| **SISA (Self-Indexed Sparse Attention)** | Training-free KV indexer. Pre-registered follow-up passed **24/32** tests on Qwen and replicated **24/32** on Mistral-7B (`0` harm). Public dataset: [sisa-structured-context-index](https://huggingface.co/datasets/Aurelien33/sisa-structured-context-index). |
| **112-Byte Conditional-28 Value-Cache Readout** | Zero extra key cache (reuses final GQA values). Passed all 4 locked checks on `65,536` held-out targets: **−1.74% PPL** (`32/32` shards improved, `+59` correct / `+31` novel; **−2.06% PPL** post-restart). |
| **Precision & Architecture Audits** | Diagnosed and remediated total BF16 RMSNorm AdamW freeze (`87,168/87,168` weights stuck at `1.0`), `xHC` lane 2/3 bitwise collapse (`7,104/7,104` outputs), block-15 `RMS ≈ 1,341` BF16 visibility scaling, hierarchical 23→28 upcycling (`0` flips across `201.3M` BF16 logits), and published `TRACE_PLAN` falsification (`0/6` criteria passed for `ordered` two-pointer selector, saving ~9.5 GPU-hrs). |

---

## Open-Source Projects & Engineering Portfolio

- **AI Research & Agent Platforms:** [`Aurelius`](https://github.com/Aurelien033/Aurelius) · [`Borealis`](https://github.com/Aurelien033/Borealis) · [`Aurelius-v2`](https://github.com/Aurelien033/Aurelius-v2) · [`mosaic`](https://github.com/Aurelien033/mosaic) · [`bugbounty-agent`](https://github.com/Aurelien033/bugbounty-agent) · [`ollama-api-gateway`](https://github.com/Aurelien033/ollama-api-gateway) · [`lora-finetune-walkthrough`](https://github.com/Aurelien033/lora-finetune-walkthrough)
- **Security, Cloud Auditing & Systems Automation:** [`azure-ad-auditor`](https://github.com/Aurelien033/azure-ad-auditor) · [`conditional-access-analyzer`](https://github.com/Aurelien033/conditional-access-analyzer) · [`password-policy-checker`](https://github.com/Aurelien033/password-policy-checker) · [`homelab-monitoring-stack`](https://github.com/Aurelien033/homelab-monitoring-stack) · [`docker-compose-collection`](https://github.com/Aurelien033/docker-compose-collection) · [`ps-it-toolkit`](https://github.com/Aurelien033/ps-it-toolkit) · [`intune-autopilot-lab`](https://github.com/Aurelien033/intune-autopilot-lab) · [`ps-graph-toolkit`](https://github.com/Aurelien033/ps-graph-toolkit)

---

## Technical Stack

`Python` · `PyTorch` · `Triton / FLA` · `CUDA` · `Rust` · `TypeScript / React` · `Node.js` · `PowerShell` · `Docker`
