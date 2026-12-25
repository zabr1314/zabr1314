<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI-Native Systems & Kernel Engineering · Multi-Agent Verification Across 4 Silicon Architectures
*Building fail-closed hardware verification harnesses, silicon microarchitecture specs, and red-team multi-agent workflows for GPU/NPU compilers, kernels, and LLM pretraining.*

<p>
  <a href="https://github.com/tile-ai/TileFoundry/pull/439"><img src="https://img.shields.io/badge/tile--ai-6%2F6%20MERGED%20(H200%20Verified)-16A34A?style=for-the-badge&logo=github&logoColor=white" alt="tile-ai 6/6 MERGED" /></a>
  <a href="https://github.com/zabr1314/ascend-kernel-forge"><img src="https://img.shields.io/badge/KernelForge%20v0.8.0-20%2F20%20Anti--Cheat%20Gauntlet-CF0A2C?style=for-the-badge&logo=huawei&logoColor=white" alt="KernelForge v0.8.0" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-Peak%2016%2F32%20%231%20(H100%20Conv2D%20%231)-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE Peak 16/32 #1" /></a>
  <a href="https://github.com/KellerJordan/modded-nanogpt/pull/429"><img src="https://img.shields.io/badge/modded--nanogpt%20%23429-2%2C275%20steps%20(n%3D16)-EA580C?style=for-the-badge&logo=github&logoColor=white" alt="modded-nanogpt PR #429" /></a>
  <a href="https://github.com/zabr1314/DualPolarMuon"><img src="https://img.shields.io/badge/DualPolarMuon-1.334B%20MoE%20--5.15%20PPL-7C3AED?style=for-the-badge&logo=pytorch&logoColor=white" alt="DualPolarMuon" /></a>
</p>
<p>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://zhuanlan.zhihu.com/p/2119447427690280279"><img src="https://img.shields.io/badge/Zhihu-910B4%20Deep%20Dive-0066FF?style=for-the-badge&logo=zhihu&logoColor=white" alt="Zhihu" /></a>
  <a href="https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge"><img src="https://img.shields.io/badge/GitCode-%E5%9B%BD%E5%86%85%E9%95%9C%E5%83%8F-E11D48?style=for-the-badge&logo=git&logoColor=white" alt="GitCode Mirror" /></a>
  <img src="https://img.shields.io/badge/Discord-zabr__-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
</p>

</div>

---

### 🔍 Selected Verified Systems & Compiler Work（核心可独立核验成果）

> **Verification Discipline (API-verified `2026-12-25 12:25 BJT`)**: Every item below links directly to merged commits, maintainer hardware verification, upstream CI runs, or reproducible live-silicon ledgers across **4 live silicon architectures**: **NVIDIA** (`A10` / `A100` / `H100` / `L4` / `B200`), **Huawei Ascend** (`910B4` / `A3` / `A5` CI), **MetaX** (`C550 64GB`), and **AMD Instinct** (`MI308X`, `gfx942`, `80 CUs`, `192 GiB HBM3`).

| Track | Highlights & Independent Verification | Direct Proof Links |
|---|---|---|
| **🏆 `tile-ai` Core (`6 / 6 MERGED`)** | **`TileFoundry#439` & `#440` (`MERGED`)**: caught a real CuTe factored-layout **silent miscompilation** and a **32× CTA shared-memory under-allocation (illegal memory access)** — both reproduced & verified on **NVIDIA H200** by maintainer `@zhen8838` and merged cleanly.<br>**`TileOPs` `4 / 4 MERGED`** (`#3486`, `#3488`, `#3490`, `#3494`, all reviewed & merged by `@lcy-seso`). | [**`TileFoundry#439` (MERGED)**](https://github.com/tile-ai/TileFoundry/pull/439) · [**`#440` (MERGED)**](https://github.com/tile-ai/TileFoundry/pull/440) · [**`TileOPs#3486`**](https://github.com/tile-ai/TileOPs/pull/3486) · [**`#3488`**](https://github.com/tile-ai/TileOPs/pull/3488) · [**`#3490`**](https://github.com/tile-ai/TileOPs/pull/3490) · [**`#3494`**](https://github.com/tile-ai/TileOPs/pull/3494) |
| **⚙️ Pure C++/MLIR Compiler Passes (`triton-ascend`)** | **3 pure C++/MLIR compiler PRs — ALL 3 passed `9/9` real Ascend A3 + Ascend 950 (A5) hardware CI**: `#4053` (Euclidean div/rem index folding with `tt.addptr` `sext64` unsigned-i32 soundness guard, removing 7.5× `triton_indirect_store` cliff), `#4057` (preserving zero-stride axes on stores/atomics in `TritonToStructured`), `#4059` (preserving scalar pointer offsets across custom ops in `linalg`). | [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053) · [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057) · [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059) |
| **🛡️ Huawei CANN Official (`8 / 8` Repos · `167 / 167` CI Green)** | All 8 official CANN repos passed full upstream CI (`167/167` gates green), including **3 live human-reviewed PRs with all review comments resolved**: `ops-nn#21626` (`42/42` + `lgtm 2/2` + `approve 1/1`), `cannbot-skills#2268` (`@xutianze` + `@DaiHuina1` resolved, fixing 3 verifier false-speedup loopholes), `cannbot-knowledge#420` (`@Lycheeeee` `5/5` resolved), plus `cann-recipes-train#495` (fixing `+1,000,000.0` RL reward explosion) & `cann-bench#738` (384 MiB cold-L2 eviction). | [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) · [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268) · [`knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420) · [`recipes-train#495`](https://gitcode.com/cann/cann-recipes-train/pull/495) · [`cann-bench#738`](https://gitcode.com/cann/cann-bench/pull/738) · [`ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573) · [`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481) · [`cannbot#756`](https://gitcode.com/cann/cannbot/pull/756) |
| **⚡ 4-Silicon Live Kernel Engineering (`NVIDIA` / `Ascend` / `MetaX` / `AMD`)** | **`vllm-project/vllm#77685/#77686`**: TurboQuant Triton fixes verified on real NVIDIA A10 (`memcheck 0 errors`) + 192 GiB AMD MI308X (bit-exact `diff: 0.0` across `2.16B > 2^31` elements).<br>**`ROCm/aiter#10264/#10266`**: live MI308X `gfx942` fixes (`MLA` `-inf` NaN `3 failed → 9 passed`; `FlashKDA` `89/89` pass + 64 KiB LDS guard).<br>**`sgl-kernel-npu#1304/#1308`**: live 910B4 `4.77× / 44.27×` across 17/17 shapes.<br>**`fla#2311`**: first MetaX MACA backend (`55.10×` fwd on C550, H100 CI green). | [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685) · [`#77686`](https://github.com/vllm-project/vllm/pull/77686) · [`aiter#10264`](https://github.com/ROCm/aiter/pull/10264) · [`#10266`](https://github.com/ROCm/aiter/pull/10266) · [`sgl-npu#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308) · [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311) · [`triton#13418`](https://github.com/triton-lang/triton/pull/13418) |
| **🔒 Fail-Closed `KernelForge v0.8.0` & 4-Chip `OpenKDA`** | **`ascend-kernel-forge`** (`v0.8.0`, CI ✅): `python -I` subprocess sandbox + 256-bit HMAC telemetry + `akf gauntlet` **`20/20`** real kernel reward-hacking exploits blocked (`0` false positives, incl. upstream CANN `E17–E20`) + 4 live 910B4 production Transformer chains.<br>**`openkda-multi-backend`** (CI ✅): 4-silicon real-hardware cold-L2 ledger (`NVIDIA` / `Ascend 910B4` / `MetaX C550` / `AMD MI308X 192 GiB`, `1902.4 GB/s`). | [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge) · [`ANTI_CHEAT_GAUNTLET.md`](https://github.com/zabr1314/ascend-kernel-forge/blob/main/docs/ANTI_CHEAT_GAUNTLET.md) · [`THREAT_MODEL.md`](https://github.com/zabr1314/ascend-kernel-forge/blob/main/docs/THREAT_MODEL.md) · [`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend) |
| **🥇 NVIDIA GPU MODE & Pretraining (`DualPolarMuon` / `modded-nanogpt`)** | **GPU MODE** (`zabr_`, zero human-written CUDA): **Peak `16/32` `#1` (50%)**, live `11/32 #1` (`H100 conv2d_v3 #1`, `A100 histogram_v3 #1`, `L4 8/8 Top-2`, blind `B200 #3` 32 ns from `#1`).<br>**`modded-nanogpt#429`**: **`2,275 steps`** (`n=16` H100, `p=0.00374`).<br>**`DualPolarMuon`** (128 A100 runs): `1.334B MoE -5.15 PPL` / `400M Dense -6.45 PPL`. | [gpumode.com (`zabr_`)](https://www.gpumode.com/) · [Screenshots](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15) · [`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429) · [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) |

<details>
<summary><strong>📂 Additional Hardware-Verified Upstream PRs in Active Review (Click to expand)</strong></summary>

- **`vllm-project/vllm-ascend`** (910B4 verified; co-review queued on `#28215` & `#27900` with RFC `#27461` author `@Hao-Yuan-He`; `#28332` inline review resolved): [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215) · [`#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900) · [`#28332`](https://github.com/vllm-project/vllm-ascend/pull/28332) · [`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982) · [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983) · [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168) · [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226)
- **`tile-ai` Multi-Backend** (`tilelang`, `tilelang-ascend` 910B4 51/51 green, `tilelang-metax` C550): [`tilelang#5428`](https://github.com/tile-ai/tilelang/pull/5428) · [`#5429`](https://github.com/tile-ai/tilelang/pull/5429) · [`tilelang-ascend#2111`](https://github.com/tile-ai/tilelang-ascend/pull/2111) · [`#2112`](https://github.com/tile-ai/tilelang-ascend/pull/2112) · [`tilelang-metax#166`](https://github.com/tile-ai/tilelang-metax/pull/166) · [`#167`](https://github.com/tile-ai/tilelang-metax/pull/167)
- **FlagOS / SGLang / MetaX**: [`FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946) (910B4 `4.12×`, prior commit `ascend-cann900` CI ✅) · [`#12968`](https://github.com/flagos-ai/FlagGems/pull/12968) · [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) · [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515) · [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42) · [`#43`](https://github.com/flagos-ai/FlagMega/pull/43) (10/10 CI ✅ + live MI308X `wave64` aligned) · [`sgl-kernel-npu#1304`](https://github.com/sgl-project/sgl-kernel-npu/pull/1304) · [`sglang#61170`](https://github.com/sgl-project/sglang/pull/61170) · [`vLLM-metax#407`](https://github.com/MetaX-MACA/vLLM-metax/pull/407) · [`#408`](https://github.com/MetaX-MACA/vLLM-metax/pull/408)
- **Ascend S10 Blind-Box Operator Challenge (`cannjudge.cn`)**: 5/5 Ascend C ops Pass, score `356.48` (National `#74`; `poisson_nll_loss` `#69/506`).

</details>

---

### 💡 Focus & Methodology

I focus on **multi-agent systems engineering grounded in fail-closed hardware verification**: pairing specialized coding/analysis agents with isolated subprocess referees, cold-LLC ABBA benchmarks, and explicit microarchitecture specs across **NVIDIA, Huawei Ascend, MetaX, and AMD Instinct** hardware.

#### 🎯 Open to Collaborate
- **Next-Gen Hardware Testing & Benchmarking**: Ascend 910C / 950 (`arch35`), multi-card clusters, or domestic/ROCm GPU testbeds — feeding fixes and benchmarks directly back upstream;
- **Production Kernel & Serving Bottlenecks (POC)**: W8A8 / FP8 / MoE / linear-attention (`KDA` / `GatedDeltaNet`) hot paths and anti-regression CI gates;
- **Systems / Compiler Partners & RLVR Verification**: collaborating with compiler engineers, inference teams, and labs building tamper-proof kernel verification environments.

---

### 🧠 LLM Pretraining & Optimizer Research: [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) & `modded-nanogpt`

- **[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)** *(56/56 unit tests, AST-verified zero `eigh`/`svd`, 128 single-A100-SXM4-40GB FineWeb10B runs covering `154M / 432M / 1.334B (64E)` MoE & `150M / 400M` Dense)*:
  - Identifies **Output-Head Bottleneck Masking** (decoupling `lm_head` step size to `2.0×` improves MuonClip across all architectures with zero extra FLOPs);
  - `DualPolarMuon` (`PreSNR` + $O(d^2)$ `EMA-VocabMuon`): **`-5.15 PPL`** on `1.334B/64E MoE` (`+1.42%` wall-clock overhead) and **`-6.45 PPL`** on `400M Dense`, with 12/12 norm-matched counterfactual probes, 10 documented negative results, and CUTLASS `F.grouped_mm` speedups (`1.94×–2.82×`).
- **[`modded-nanogpt` Track 3 PR `#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)**: **`2,275` optimizer steps** (`n=16` independent H100 seeds, `val_ema = 3.2789 < 3.28`, $p = 0.00374$, `-15.43%` steps vs record `#46`).

| `DualPolarMuon` Scaling Across MoE & Dense | Dense vs MoE Gain & Routing Pareto |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig4_dense_vs_moe_and_pareto.png" width="420" /> |

---

### 🏆 NVIDIA Silicon Proof: [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels) (`zabr_`)

> **Zero human-written CUDA** — 8 PMPP v3 ops × 4 NVIDIA GPUs (`A100 / H100 / L4 / B200`, 32 leaderboards, verified `2026-12-20 07:27 UTC`, uncropped screenshots in [`assets/dec15/`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15)):
> **Peak `16/32` `#1` (50.0%)** · **Live `11/32` `#1`** (`H100 conv2d_v3 #1`, `A100 histogram_v3 #1`, `L4 6/8 #1 & 8/8 Top-2`) · **Blind B200** `8/8` ranked (`histogram_v3` peak `#3`, `32 ns` from `#1`).

| Kernel | A100 | H100 | L4 | B200 *(Blind)* |
|---|---|---|---|---|
| **`conv2d_v3`** | 🥈 #2 (`1,614.5 μs`) | 🥇 **#1** (`4,374.2 μs`) | 🥇 **#1** (`50,234.0 μs`) | #9 (`12,834.9 μs`) |
| **`sort_v3`** | 🥇 **#1** (`1,530.6 μs`) | 🥉 #3 (`825.6 μs`) | 🥇 **#1** (`5,351.4 μs`) | #4 (`619.4 μs`) |
| **`histogram_v3`** | 🥇 **#1** (`15.81 μs`) | 🥉 #3 (`11.72 μs`) | 🥇 **#1** (`62.46 μs`) | #4 (`10.24 μs`) |
| **`prefixsum_v3`** | 🥇 **#1** (`1,269.2 μs`) | 🥉 #3 (`717.0 μs`) | 🥇 **#1** (`8,408.7 μs`) | #6 (`319.6 μs`) |
| **`vectoradd_v3`** | 🥇 **#1** (`894.3 μs`) | 🥉 #3 (`529.3 μs`) | 🥇 **#1** (`6,258.7 μs`) | #10 (`232.2 μs`) |
| **`vectorsum_v3`** | 🥈 #2 (`129.2 μs`) | 🥈 #2 (`75.9 μs`) | 🥇 **#1** (`856.1 μs`) | #13 (`41.0 μs`) |
| **`matmul_v3`** | #4 (`626.7 μs`) | #5 (`214.8 μs`) | 🥈 #2 (`2,179.8 μs`) | #9 (`98.5 μs`) |
| **`grayscale_v3`** | 🥈 #2 (`2,369.3 μs`) | 🥉 #3 (`1,378.5 μs`) | 🥈 #2 (`16,222.5 μs`) | #9 (`596.1 μs`) |

---

### 📬 Connect

- **GitCode (CN Mirror)**: [gcw_jEmkCup3/ascend-kernel-forge](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge) · [openkda-multi-backend](https://gitcode.com/gcw_jEmkCup3/openkda-multi-backend) · [DualPolarMuon](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon)
- **Zhihu**: [910B4 Deep Dive Column](https://zhuanlan.zhihu.com/p/2119447427690280279) · **Juejin**: [Featured Post](https://juejin.cn/post/7722692404391198771)
- **X**: [@Gprofessor516](https://x.com/Gprofessor516) · **Discord / GPU MODE**: `zabr_`
