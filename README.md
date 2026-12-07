<h1 align="center">Archana Suresh Patil</h1>

<p align="center">
  <b>Machine Learning Engineer&nbsp;·&nbsp;LLM Training &amp; Inference Infrastructure</b>
</p>

<p align="center">
  I make LLM training and inference cheaper and more reliable: I measure why large runs fail, hang and spike,<br/>
  fix it in the kernels, compilers and libraries underneath, and report how sure each answer is.
</p>

<p align="center">
  <b>Merged &amp; approved upstream:</b> DeepSpeed <a href="https://github.com/deepspeedai/DeepSpeed/pull/9124">#9124</a>, <a href="https://github.com/deepspeedai/DeepSpeed/pull/9123">#9123</a>, <a href="https://github.com/deepspeedai/DeepSpeed/pull/9213">#9213</a>&nbsp;·&nbsp;TransformerEngine <a href="https://github.com/NVIDIA/TransformerEngine/pull/3935">#3935</a>&nbsp;·&nbsp;FlashInfer <a href="https://github.com/flashinfer-ai/flashinfer/pull/9748">#9748</a> (approved)<br/>
  <b>Under review:</b> vLLM, Triton, Megatron-LM, TransformerEngine, DeepSpeed, Liger-Kernel, PhysicsNeMo, Ray, torchao, NVRx
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/archana-suresh-patil-792213245/"><img src="https://img.shields.io/badge/LinkedIn-Archana%20Suresh%20Patil-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:apatil@sandiego.edu"><img src="https://img.shields.io/badge/Email-apatil%40sandiego.edu-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://img.shields.io/badge/Location-Sunnyvale,%20CA-555555?style=flat-square&logo=googlemaps&logoColor=white" alt="Sunnyvale, CA">
  <img src="https://img.shields.io/badge/NVIDIA%20Certified-AI%20Infrastructure%20%26%20Operations-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="NVIDIA Certified">
</p>

---

## Open source

### Merged and approved

| Project | Pull request | What it fixed |
| :--- | :--- | :--- |
| **DeepSpeed** | [#9124](https://github.com/deepspeedai/DeepSpeed/pull/9124)<br/><sub>merged 23 Nov 2026</sub> | `HybridEngineRollout` crashed when generating under `torch.autocast` ([#9102](https://github.com/deepspeedai/DeepSpeed/issues/9102)). I traced the real cause: rotary embeddings promote keys back to fp32 while values stay bf16, so the KV caches rejected the write. The fix casts incoming keys and values to the cache dtype (a no-op when they already match, so graph capture is unchanged) and prefills full-attention models into a DeepSpeed cache that is sized for tensor-parallel KV heads. Fixes Llama, Qwen2/Qwen3, Mixtral, Phi-3 and GPT-NeoX; 30 rollout scenarios without autocast produce identical tokens to master. New unit tests included |
| | [#9123](https://github.com/deepspeedai/DeepSpeed/pull/9123)<br/><sub>merged 1 Dec 2026</sub> | Three CPU unit tests hard-coded the same port and collided under parallel CI. Each now gets its own port |
| | [#9213](https://github.com/deepspeedai/DeepSpeed/pull/9213)<br/><sub>merged 7 Dec 2026</sub> | With transformers `main`, the kernels-hub decorator wraps `apply_rotary_pos_emb` in a module, so DeepSpeed's fused-RoPE installer stopped recognizing it and patched nothing; this broke the nightly torch-latest run ([#9209](https://github.com/deepspeedai/DeepSpeed/issues/9209)). Unwraps the decorated function before matching |
| **TransformerEngine** | [#3900](https://github.com/NVIDIA/TransformerEngine/pull/3900) → [#3935](https://github.com/NVIDIA/TransformerEngine/pull/3935)<br/><sub>merged 2 Dec 2026</sub> | Docs: the installation guide named the wrong environment variable for the CUDA include directory. Maintainers folded it into their batch of community fixes with my authorship kept |
| **FlashInfer** | [#9748](https://github.com/flashinfer-ai/flashinfer/pull/9748)<br/><sub>approved 4 Dec 2026, awaiting merge</sub> | Opt-in check that `checkpoint_cu_starts` is given in checkpoint units for GDN prefill |

### Under review

Twenty more pull requests are open as of 7 December 2026. Code fixes ship with tests.

| Project | Pull request | What it does |
| :--- | :--- | :--- |
| **vLLM** | [#70956](https://github.com/vllm-project/vllm/pull/70956) | Speculative decoding gave wrong tokens for Bailing V2.5 models (Ling-2.6-flash, Ring-2.5) on Model Runner V2: a hard-coded builder list had dropped Bailing, so verification rows were built as prefills. Passes the metadata, keeps short prompts on the prefill path, and lets each attention builder declare support so none can be dropped silently. The end-to-end test fails on main and passes with the fix, and full CUDA graphs stay on: 1.5–2.4× lower latency on an A100 than the fallback proposed elsewhere |
| | [#70958](https://github.com/vllm-project/vllm/pull/70958) | With prefix caching on a Mamba or hybrid model and a draft model, a prefill that could not fit a whole Mamba block in one step hung the engine forever. Sizes the block-aligned split by the per-request budget. The end-to-end test times out at 900 s on main and passes in about 2 minutes with the fix (A100 and T1000) |
| | [#72140](https://github.com/vllm-project/vllm/pull/72140) | CI: a CPU-only test that runs tiny random checkpoints at tensor-parallel size 2 and checks the output against TP=1, so TP sharding bugs are caught without a GPU |
| **Triton** | [#12883](https://github.com/triton-lang/triton/pull/12883) | `tl.topk` and `tl.sort` changed the dtype of inputs narrower than 32 bits depending on `k`: `uint8` came back as `int32` and fp16/bf16 as fp32 ([#12861](https://github.com/triton-lang/triton/issues/12861)). Casts the result back. Measured on H100 and T1000: PTX identical to main in 36 of 36 configs when the result is stored, timing within 1.5% |
| | [#12882](https://github.com/triton-lang/triton/pull/12882) | Docs: gives `tl.sort` a public docstring and documents how NaN and signed zeros behave in its sorting network ([#12860](https://github.com/triton-lang/triton/issues/12860)) |
| **Megatron-LM** | [#9950](https://github.com/NVIDIA/Megatron-LM/pull/9950) | On the native `torch.optim` fallback, `DistributedOptimizer.load_state_dict()` gave every parameter the same step tensor, so after a checkpoint load the step advanced once per parameter per optimizer step and Adam's bias correction was silently wrong for the rest of the run. Clones the step per parameter |
| **TransformerEngine** | [#3977](https://github.com/NVIDIA/TransformerEngine/pull/3977) | Grouped NVFP4 Hadamard-transform cast fusion computed member offsets in 32 bits; past 2^31 elements, rows were quantized with the wrong tensor's amax ([#3971](https://github.com/NVIDIA/TransformerEngine/issues/3971)). Computes the offsets in 64 bits |
| | [#4035](https://github.com/NVIDIA/TransformerEngine/pull/4035) | Builds with clang as the CUDA 13 host compiler failed because `CUtensorMap` locals were aligned to 64 bytes instead of the 128 the type requires ([#2384](https://github.com/NVIDIA/TransformerEngine/issues/2384)). Aligns them to 128 |
| | [#4032](https://github.com/NVIDIA/TransformerEngine/pull/4032) | The NVFP4 2D partial cast accepted an odd width or start offset, then wrote the wrong byte or nibble and could race on bytes shared across tiles ([#4003](https://github.com/NVIDIA/TransformerEngine/issues/4003)). Rejects them up front on the host |
| **DeepSpeed** | [#9214](https://github.com/deepspeedai/DeepSpeed/pull/9214) | The ZeRO-2 CPU-offload grad-accumulation test never reached an accumulation boundary and only checked that a norm changed, so it passed on wrong gradients. Now compares each boundary against the exact window sum (part of [#8957](https://github.com/deepspeedai/DeepSpeed/issues/8957)) |
| | [#9122](https://github.com/deepspeedai/DeepSpeed/pull/9122) | Warns when `save_checkpoint` writes into a tag that already has files |
| **Liger-Kernel** | [#1657](https://github.com/linkedin/Liger-Kernel/pull/1657) | `cross_entropy=True` rebound `torch.nn.functional.cross_entropy` process-wide and broke unrelated 3-D and soft-target calls ([#1639](https://github.com/linkedin/Liger-Kernel/issues/1639), confirmed on B300 by another user). Scopes the patch to transformers' `loss_utils` and falls back to PyTorch for unsupported calls |
| | [#1750](https://github.com/linkedin/Liger-Kernel/pull/1750) | Fused linear cross-entropy left `weight.grad` and `bias.grad` as `None` when the input was frozen (linear probing, frozen backbone) ([#1704](https://github.com/linkedin/Liger-Kernel/issues/1704)). Gates each gradient on its own tensor |
| | [#1751](https://github.com/linkedin/Liger-Kernel/pull/1751) | PolyNorm crashed in backward with a `(1,)`-shaped bias ([#1709](https://github.com/linkedin/Liger-Kernel/issues/1709)). Returns the bias gradient in the bias's shape |
| **PhysicsNeMo** | [#2353](https://github.com/NVIDIA/physicsnemo/pull/2353) | DiT built its detokenizer for `hidden_size` inputs, so any conditioning embedder with a different output size (`edm`, `zero`, ...) failed on the first forward pass ([#2330](https://github.com/NVIDIA/physicsnemo/issues/2330)) |
| | [#2355](https://github.com/NVIDIA/physicsnemo/pull/2355) | Lets the Muon optimizer take parameters that stack several matrices, such as per-head latent queries `[H, M, D]`, by orthogonalizing each matrix in one batched Newton-Schulz call ([#2304](https://github.com/NVIDIA/physicsnemo/issues/2304)) |
| **Ray** | [#68773](https://github.com/ray-project/ray/pull/68773) | After `ray.shutdown()` and a second `ray.init()` under a chaining signal handler, absl's failure handler was reinstalled and a crash signal looped between handlers forever ([#68711](https://github.com/ray-project/ray/issues/68711)) |
| | [#68772](https://github.com/ray-project/ray/pull/68772) | Bumps the bundled `jackson-databind` to 2.18.12 for a CVE ([#68765](https://github.com/ray-project/ray/issues/68765)) |
| **NVRx** | [#548](https://github.com/NVIDIA/nvidia-resiliency-ext/pull/548) | A closed shared-memory checkpoint queue raised an `ImportError` at interpreter shutdown, and closing an old queue could unregister a newer queue's drain ([#423](https://github.com/NVIDIA/nvidia-resiliency-ext/issues/423)). Offered to fold into a parallel proposal |
| **torchao** | [#5142](https://github.com/pytorch/ao/pull/5142) | Docs: fixes the remaining documentation build warnings |

**Triton layout fix:** a chained fp32 division feeding a reduction emitted 4,128 `div.full.f32` instructions instead of about 64, because layout resolution picked a fully replicated layout. My fix ([#11117](https://github.com/triton-lang/triton/pull/11117), root-cause write-up in [triton-10987-layout-fix](https://github.com/ArchanaChetan07/triton-10987-layout-fix)) went stale with merge conflicts, and I closed it in November 2026 to stay within Triton's limit on open PRs from outside contributors.

**vLLM:** diagnosed the Aria garbage-output bug at tensor-parallel size > 1 ([#49122](https://github.com/vllm-project/vllm/issues/49122)) as a double all-reduce of shared-expert output and verified a fix on CPU. Upstream resolved it by moving Aria to the Transformers backend ([#59767](https://github.com/vllm-project/vllm/pull/59767)), so my PR [#49366](https://github.com/vllm-project/vllm/pull/49366) was closed. My MiniCPM-SALA port ([#48999](https://github.com/vllm-project/vllm/pull/48999)) adds a ~9.5B hybrid model (24 linear-attention + 8 GQA layers; +1,630 lines, 34 CPU-only test cases). Its greedy tokens and logprobs match the Hugging Face reference on an A100, including an 8,306-token prompt, and TP=1/2/4 give identical tokens on 4× RTX 4090 ([logs](https://github.com/ArchanaChetan07/vLLM-HybridAttn/tree/main/docs/validation_logs/2026-07-17)). The upstream PR was closed; the port and validation logs are in [vLLM-HybridAttn](https://github.com/ArchanaChetan07/vLLM-HybridAttn).

---

## LLM training reliability

| Project | Question | Result |
| :--- | :--- | :--- |
| **[LLM Training Reliability](https://github.com/ArchanaChetan07/LLM-Training-Reliability-Failure-Analysis-Checkpoint-Optimization)**<br/><sub>survival analysis · PyTorch DDP</sub> | How often do large training runs fail, and how often should they checkpoint? | OPT-175B logbook: 50 unplanned interruptions in 56 days on 992 GPUs. Per-job hazards are Weibull with shape about 0.5–0.6, so a per-GPU-hour MTBF is the wrong planning unit. A tuned Daly schedule beats OPT's 80-minute schedule by 0.97 points of goodput at a 10 s checkpoint cost and 2.9 points at 10 min, with bootstrap CIs |
| **[spikewatch](https://github.com/ArchanaChetan07/LLM-Training-Loss-Spike-Detection)**<br/><sub>e-processes · conformal p-values</sub> | Can a loss-spike alarm guarantee its false-alarm rate? | On 1.7M steps of AI2 OLMo telemetry: 54 of 71 held-out spikes caught at a 4.7% pooled false-alarm rate, where the common 7σ rule hits 74–97%. The pre-registered target was **not met** (one series at 5.6%, 13% flagged before onset), and the repo says so |
| **[Scaling laws with honest uncertainty](https://github.com/ArchanaChetan07/LLM-Scaling-Laws-Compute-Optimal-Uncertainty)**<br/><sub>bootstrap · multiverse analysis</sub> | How many tokens per parameter is compute-optimal, and how sure can we be? | 23 for Pythia (95% CI 6–94), 21 for Chinchilla (15–28). The usual i.i.d. checkpoint bootstrap covers the true value only 64% of the time; resampling whole model sizes covers it 94% |

---

## Kernels and inference systems

The pattern across these: write a NumPy or float64 reference first, make it the correctness oracle, gate the kernel against it, and keep the suite runnable on CPU-only CI.

| Project | Result |
| :--- | :--- |
| **[INT4 KV-cache quantization in CUDA, Triton and Pallas](https://github.com/ArchanaChetan07/int4-kv-cache-quantization-cuda-triton-pallas)**<br/><sub>CUDA · Triton · JAX/Pallas · H100</sub> | Llama-2-7B keys compressed 3.56× for +0.29% perplexity, inside a quality gate set before measuring; 0.40 ms decode attention on H100; 154 tests. Found that compiled Pallas kernels race on GPU, so that path is refused by design |
| **[Certified sparse attention](https://github.com/ArchanaChetan07/sparse-attention)**<br/><sub>PyTorch · Transformers · 2× H100</sub> | Detects, without labels, when sparse KV-cache compression silently degrades output (AUC 0.71–0.75 at 7B on Qwen2.5 and Mistral) and turns it into an anytime-valid bound. Hypotheses pre-registered with kill criteria; 88 tests |
| **[losscolumn](https://github.com/ArchanaChetan07/ProofBench-Automated-Performance-Benchmarking-Validation-Framework)**<br/><sub>Triton · CUDA · NCCL · Blackwell</sub> | A benchmarking standard where every result first prints where the method *loses*. Block-sparse FlashAttention kernel, NCCL/gloo collective harness at world sizes 2–8. Found a factor-of-world-size error in an all_gather bandwidth formula; 770 tests |
| **[PagedKV-Fusion](https://github.com/ArchanaChetan07/pagedkv-fusion)**<br/><sub>CUDA · INT8 paged attention</sub> | KV-cache eviction 1.71 ms → 0.56 ms at 16K blocks (~3×); INT8 paged decode attention at ~50% of FP16 KV memory |
| **[GPU stall attribution](https://github.com/ArchanaChetan07/pytorch-gpu-stall-attribution)**<br/><sub>Kineto · CUPTI · fault injection</sub> | Names which of nine causes left a training GPU idle, scored against injected faults as a confusion matrix (0.99 accuracy on synthetic traces; the hardware sweep has not been run yet). 230 tests |

---

## Developer productivity & reliability

- **[Real-Time Feature Store](https://github.com/ArchanaChetan07/Real-Time-Feature-Store-for-ML-Serving)** — a production-readiness audit that surfaced **five real concurrency bugs**, each reproduced and given a regression test. Parquet read-modify-write lost 174/200 records under 8 concurrent writers; the online store applied last-write-wins by arrival order instead of `event_time`.
- **[Agentic Verification Triage System](https://github.com/ArchanaChetan07/Agentic-Verification-Triage-System)** — regression-failure triage: parses logs into failure signatures, clusters related failures, drafts prioritized bugs, and runs a critic pass to suppress false positives.
- **[KubeInfer](https://github.com/ArchanaChetan07/KubeInfer)** — Helm chart for multi-replica vLLM on Kubernetes: session-affinity routing for KV reuse, **queue-depth autoscaling on `vllm:num_requests_waiting`** rather than CPU, NetworkPolicy, RBAC, 12 Prometheus alert rules.
- **[LLM-HDL-Bench](https://github.com/ArchanaChetan07/llm-hdl-bench)** — 46-module SystemVerilog benchmark that requires agreement from **two independent tools** (Yosys + Icarus) before a result counts. Reports 46/46 after one human edge-case fix *and* 45/46 with that fix reverted.

---

## Measurement & causal evaluation

Because "seems better" and "is better" are different claims.

- **[Quasi-Experimental Causal Platform](https://github.com/ArchanaChetan07/quasi-experimental-causal-platform)** — staggered rollouts: naive TWFE difference-in-differences shows +15.6% GMV but fails the parallel-trends test; cohort-robust estimates with not-yet-treated controls give about +7.2%.
- **[A/B Test Guardrail Metrics](https://github.com/ArchanaChetan07/ab-test-guardrail-metrics)** — SRM gating, pre-registered metrics, Holm correction validated against the statsmodels reference, applied to three public experiments.
- **[Toxic Content Prevalence & Intervention Impact](https://github.com/ArchanaChetan07/Toxic-Content-Prevalence-and-Intervention-Impact-Measurement-Platform)** — weighted difference-in-differences on **45.6M Reddit comments**. Reports the label-noise sensitivity that *exceeds* the point estimate rather than burying it.
- **[Causal Inference Toolkit](https://github.com/ArchanaChetan07/Causal-Inference-Toolkit-for-Product-Metrics)** — DiD, Synthetic Control and BSTS behind one API with ground-truth validation and placebo tests. Surfaces **69% cross-method disagreement** instead of averaging incompatible answers.

---

## A note on the numbers

Every metric on this page comes from a committed artifact in the public repository it links to. Where something is unmeasured or missed its target, the repo says so, and pending work is labeled as pending rather than done.

---

## Currently

**AI Engineer, Developer Tooling & Semiconductor Automation** at **SwanTech AI**  
**M.S. Applied Data Science**, University of San Diego · GPA 3.9

---

## Tools

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/-C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Triton](https://img.shields.io/badge/-Triton-4B32C3?style=flat-square)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![JAX](https://img.shields.io/badge/-JAX%2FPallas-A8B9CC?style=flat-square)
![DeepSpeed](https://img.shields.io/badge/-DeepSpeed-0078D4?style=flat-square)
![vLLM](https://img.shields.io/badge/-vLLM-111111?style=flat-square)
![pytest](https://img.shields.io/badge/-pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/-Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/-Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Verilog](https://img.shields.io/badge/-Verilog%2FSystemVerilog-B2B7F8?style=flat-square)

---

<p align="center">
  <sub>Open to Machine Learning Engineer, ML Infrastructure and Applied Scientist roles ·
  <a href="mailto:apatil@sandiego.edu">apatil@sandiego.edu</a> ·
  <a href="https://www.linkedin.com/in/archana-suresh-patil-792213245/">LinkedIn</a></sub>
</p>
