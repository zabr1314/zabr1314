<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI-Native Multi-Agent Systems Orchestrator · 多 Agent 协作调度与防作弊真机验证实践者
*Not pretending to be a 10-year hand-written assembly veteran — I orchestrate specialized AI roles against fail-closed subprocess hardware referees, pluggable silicon `SKILL.md` packs, and real physical silicon across 4 chip ecosystems.*

<p>
  <a href="https://github.com/zabr1314/ascend-kernel-forge"><img src="https://img.shields.io/badge/KernelForge%20v0.8.0-20%2F20%20Gauntlet%20%2B%206%20SKILL.md-CF0A2C?style=for-the-badge&logo=huawei&logoColor=white" alt="KernelForge v0.8.0" /></a>
  <a href="https://github.com/tile-ai/TileOPs/pull/3486"><img src="https://img.shields.io/badge/Upstream%20Merged-6%2F6%20tile--ai%20%28100%25%29-16A34A?style=for-the-badge&logo=github&logoColor=white" alt="6/6 tile-ai Merged" /></a>
  <a href="https://github.com/triton-lang/triton-ascend/pull/4053"><img src="https://img.shields.io/badge/4--Chip%20Live%20Silicon-NVIDIA%20%7C%20Ascend%20%7C%20MetaX%20%7C%20MI308X-2563EB?style=for-the-badge&logo=amd&logoColor=white" alt="4-Chip Live Silicon" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-Peak%2016%2F32%20%231%20%28H100%20Conv2D%20%231%29-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE Peak 16/32 #1" /></a>
  <a href="https://github.com/zabr1314/DualPolarMuon"><img src="https://img.shields.io/badge/DualPolarMuon-1.334B%20MoE%20--5.15%20PPL-7C3AED?style=for-the-badge&logo=pytorch&logoColor=white" alt="DualPolarMuon" /></a>
</p>
<p>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://zhuanlan.zhihu.com/p/2119447427690280279"><img src="https://img.shields.io/badge/Zhihu-910B4%20Deep%20Dive-0066FF?style=for-the-badge&logo=zhihu&logoColor=white" alt="Zhihu" /></a>
  <a href="https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge"><img src="https://img.shields.io/badge/GitCode-%E5%9B%BD%E5%86%85%E5%85%8D%E5%A2%99%E9%95%9C%E5%83%8F-E11D48?style=for-the-badge&logo=git&logoColor=white" alt="GitCode Mirror" /></a>
  <a href="mailto:yulin@yuyuanaigc.com"><img src="https://img.shields.io/badge/Email-yulin%40yuyuanaigc.com-2563EB?style=for-the-badge&logo=maildotru&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Discord-zabr__-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
</p>

</div>

---

### 🎯 Top 10 Independently Verifiable Engineering Proofs（Top 10 S 级可核验实战成果）

> **Signal-Over-Volume Discipline (API-verified `2026-12-25 12:35 BJT`)**: We actively prune host-only / non-silicon PRs (recently closed 24 non-silicon PRs voluntarily) to keep our upstream footprint strictly focused on **merged compiler/runtime fixes, real 4-chip live-silicon kernels, and official hardware CI passes** (**47 active high-signal compute PRs**: **`6 MERGED` + `41 OPEN`** across `17` GitHub repos `182.9k★` + `8` official Huawei CANN repos `167/167` CI green). Every single row below links directly to third-party merges, official hardware CI logs, or raw silicon traces.

| # | Flagship Proof (Top 10 S-Tier) | Exact Status & Verifiable Claim (with Timestamps) | Direct Primary Proof Links |
|---:|---|---|---|
| **1** | **🎉 `tile-ai` Core Repos `6 / 6 = 100% MERGED`** | **`TileOPs` `4/4` MERGED** by `@lcy-seso` (`#3486` non-zero NPU `info.json.<id>` & STARS sort, `#3488` Nightly prefixes, `#3490` tensorless `current_device()`, `#3494` nonempty `meta`/`FakeTensor` view-alias guard) + **`TileFoundry` `2/2` MERGED** by `@zhen8838` (`#439` CuTe factored-layout reduce miscompile, `#440` CTA-shared 32× memory OOB — both reproduced on real **H200**!) | [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486) · [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488) · [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490) · [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494) · [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439) · [`#440`](https://github.com/tile-ai/TileFoundry/pull/440) |
| **2** | **🧠 `3 / 3` Blind-Written Pure MLIR/C++ Compiler PRs Pass Real Ascend A3 + 950 (A5) CI on Commit #1** | Zero local BiShengIR/NPU build host (macOS laptop); formal IR invariants + red-team audit before push -> **`triton-ascend#4053`** (eliminates `7.5×` `triton_indirect_store` cliff, guards sub-64b unsigned `sext64`), **`#4057`** (fixes Ascend 950 BlockMask zero-stride `store`/`atomic` verifier crash), **`#4059`** (preserves scalar pointer offset across `hivm.hir.custom`). **All `3/3` (`OPEN`, `1` commit each): `9p/1s` (`0` fail) across real Ascend A3 & 950 A5 hardware CI!** | [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053) · [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057) · [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059) |
| **3** | **🚀 `vllm-project/vllm` (`99.5k★`) Live NVIDIA A10 TurboQuant Fixes** | **58 minutes on free NVIDIA A10 24GB (`¥0` GPU cash, excl. LLM tokens)** after duplicate-check pivoted off `#74681`: **`#77685`** (`OPEN`, non-pow2 `num_segments` JIT crash `2 failed -> 5 passed` + `block_table` mask, `compute-sanitizer memcheck` `0 errors`) & **`#77686`** (`OPEN`, 19 `tl.int64` strides in AoS TurboQuant decode, repro'd CUDA `illegal memory access` at `8.06 GiB` `bid=4064` -> **`atol=0, rtol=0`** past $2^{31}$ boundary) | [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685) · [`vllm#77686`](https://github.com/vllm-project/vllm/pull/77686) |
| **4** | **🔴 Live AMD Instinct MI308X 192 GiB (`gfx942`, 80 CUs) — Completing 4-Chip Live Silicon!** | Real **191.69 GiB HBM3 MI308X (`ROCm 7.2`)** verification: **`ROCm/aiter#10264`** (`OPEN`, MLA stage2 `-inf` LSE NaN guard) & **`#10266`** (`OPEN`, FlashKDA `A_seg - I` bf16 factorization); **`openkda-multi-backend`** live `gfx942` judge ledger; `TileLang` 3-chip closed loop (`FusedAddRMSNorm` **`1956.6 GB/s` / `5.64×`** vs Eager, `SwiGLUOAI` `5.05×`, `CDNA3_FA2` `2.97×`); `FlagMega` CDNA3 15/15 + 2-layer Qwen3 `max_abs_err=0.000862` (shortfalls logged verbatim) | [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264) · [`#10266`](https://github.com/ROCm/aiter/pull/10266) · [`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend) |
| **5** | **🛡️ `KernelForge v0.8.0` (`20/20` Anti-Cheat) + Huawei CANN `8 / 8` Official Repos `167 / 167` CI Green** | Apache-2.0 fail-closed `python -I` subprocess referee + unified 256-bit HMAC + `akf gauntlet` **`20/20`** real exploits blocked in ~2s / 0 GPU (`0` FP) + 6 `SKILL.md` (incl. 3 BiShengIR laws). Fed real evaluator & operator bugfixes back to **all `8/8` official Huawei CANN repos (`167/167` gates 100% green, `OPEN`)**: `ops-nn#21626` (`lgtm 2/2 + activation approve 1/1`), `cann-bench#738` (384 MiB L2 eviction), `cannbot-skills#2268` (`2.31×/51.0×` fake-speedup fix), `cannbot#756`, `cann-recipes-train#495` (`+1M` RL reward fix) | [`ascend-kernel-forge` (`v0.8.0`)](https://github.com/zabr1314/ascend-kernel-forge) · [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) · [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268) · [`recipes-train#495`](https://gitcode.com/cann/cann-recipes-train/pull/495) |
| **6** | **⚡ Huawei Ascend 910B4 Bare-Metal Kernels & Serving (`sgl-kernel-npu` `4.77×` / W8A8 `15/17` / `75/75` PDL)** | **`sgl-kernel-npu#1308`** (`OPEN`, 910B4 Level2 **17/17 0-reg**, Non-Gated **`4.77×`**, Gated **`3.87×`**, vs native **`44.27×`**) & **`#1304`** (`3.76×`/`35.16×`); **`KernelForge` W8A8 MLP** beats Huawei's official fused `npu_add_rms_norm_dynamic_quant` **15/17** (`1.17×`) & `FRACTAL_NZ` **20/20** (`1.31×`); **`75/75`** Dual-Stream PDL vs native `MIX` proof (`vllm-ascend#27200`); **`vllm-ascend`** `7/7` `DCO+ci-basic` green (4 indexed in `#27461` with `@Hao-Yuan-He`); **`FlagGems#12946`** (`4.12×`, prior commit passed `ascend-cann900` HW CI) | [`sgl-kernel-npu#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308) · [`#1304`](https://github.com/sgl-project/sgl-kernel-npu/pull/1304) · [`ascend-pdl`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear) · [RFC `#27461`](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) |
| **7** | **💎 MetaX C550 64GB (`¥10.91 / ~$1.51` Cloud GPU Voucher, `$0` Cash -> 5 Live PRs)** | Strict GPU-voucher spend **`¥10.91 / ¥100`** (`¥89.09` left, `$0` cash, excl. LLM tokens & Ascend/NVIDIA compute): **`fla#2311`** (`6.2k★`, 1st MetaX MACA backend + 1-line `check_shared_mem` bug, `chunk_kda fwd` **`55.10×`** vs FP32 ref, 0 code defects), **`FlagGems-sglang#514/#515`** (`20.22×` / `9.45×` vs Torch), **`vLLM-metax#407/#408`** (`3.29×` MHA peak / `1.66×` GLM-5-Next KDA) | [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311) · [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) · [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515) · [`vLLM-metax#407`](https://github.com/MetaX-MACA/vLLM-metax/pull/407) · [`#408`](https://github.com/MetaX-MACA/vLLM-metax/pull/408) |
| **8** | **🏅 Black-Box Ascend S10 Contest (`#76`, `354.17`)** | Live official judge (`cannjudge.cn`, `2026-12-25 08:40 BJT`, `gcw_jEmkCup3`): **5/5 Ascend C ops Pass**, score **`354.17`**, nationwide **`#76`** (climbed `#489 -> #134 -> #106 -> #95 -> #90 -> #76`, `poisson_nll_loss #69/506`, `bessel_i0e` Case 1 `3.51 μs` beating `#1` `3.59 μs`) | [Official Judge (`cannjudge.cn`)](https://www.cannjudge.cn/) · [`ascend-s10-ascendc/SKILL.md`](https://github.com/zabr1314/ascend-kernel-forge/blob/main/skills/ascend-s10-ascendc/SKILL.md) |
| **9** | **🥇 NVIDIA GPU MODE (Zero Hand-Written CUDA -> Peak `16 / 32` Global `#1`)** | Verified `2026-12-20 07:27 UTC` across 8 ops × 4 GPUs (A100/H100/L4/B200): **Peak `16/32` `#1` (50.0%)**, live `11/32 #1` (`H100 conv2d_v3 #1`, `A100 histogram_v3 #1`, `L4 8/8 Top-2`, blind `B200 #3` 32 ns from `#1`) | [gpumode.com (`zabr_`)](https://www.gpumode.com/) · [9 Uncropped Screenshots](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15) · [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels) |
| **10** | **🧬 LLM Pretraining (`DualPolarMuon` & `modded-nanogpt#429`)** | **`DualPolarMuon`** (`56/56` AST zero-`eigh` pytest, 128 A100 runs): `1.334B MoE -5.15 PPL`, `400M Dense -6.45 PPL`, CUTLASS `F.grouped_mm` `2.82×`; **`modded-nanogpt#429`** (`OPEN`): **`2,275 steps`** (`n=16` H100 seeds, `p=0.00374`) | [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) ([GitCode](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon)) · [`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429) |

<details>
<summary>📋 <b>Full Active Upstream Index (47 High-Signal Compute PRs: 6 MERGED + 41 OPEN across 17 GitHub Repos 182.9k★ + 8 Huawei CANN Repos — Click to Expand)</b></summary>

- **`tile-ai` Core (`6/6 MERGED`) + Backends (`6 OPEN`)**:
  - **MERGED**: [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486), [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488), [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490), [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494), [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439), [`#440`](https://github.com/tile-ai/TileFoundry/pull/440)
  - **OPEN**: [`tilelang#5428`](https://github.com/tile-ai/tilelang/pull/5428), [`#5429`](https://github.com/tile-ai/tilelang/pull/5429) (`9.2k★`, CodeRabbit+pre-commit ✅), [`tilelang-ascend#2111`](https://github.com/tile-ai/tilelang-ascend/pull/2111) (910B4 51/51), [`#2112`](https://github.com/tile-ai/tilelang-ascend/pull/2112) (`1.129×/1.134×`), [`tilelang-metax#166`](https://github.com/tile-ai/tilelang-metax/pull/166), [`#167`](https://github.com/tile-ai/tilelang-metax/pull/167)
- **Huawei CANN Official (`8/8` Repos · `8 OPEN` — `167/167` Official CI Gates 100% Green)**:
  - [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) (42/42, `lgtm 2/2 + activation approve 1/1`), [`ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573) (47/47), [`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481) (18/18), [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420) (7/7), [`cann-bench#738`](https://gitcode.com/cann/cann-bench/pull/738) (8/8, [RFC `#599`](https://gitcode.com/cann/cann-bench/issues/599)), [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268) (18/18), [`cannbot#756`](https://gitcode.com/cann/cannbot/pull/756) (14/14), [`cann-recipes-train#495`](https://gitcode.com/cann/cann-recipes-train/pull/495) (13/13)
- **Triton & AMD ROCm (`6 OPEN`)**:
  - [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053), [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057), [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059) (**all `3/3` `9p/1s` on real Ascend A3 + 950 A5 HW CI!**); [`triton#13418`](https://github.com/triton-lang/triton/pull/13418) (`20.8k★`, AMD HIP launcher); [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264), [`#10266`](https://github.com/ROCm/aiter/pull/10266) (live MI308X `gfx942`)
- **Global Serving & Operator Libraries (`21 OPEN`)**:
  - [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685), [`#77686`](https://github.com/vllm-project/vllm/pull/77686) (`99.5k★`, live A10); [`sgl-kernel-npu#1304`](https://github.com/sgl-project/sgl-kernel-npu/pull/1304), [`#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308); [`sglang#61170`](https://github.com/sgl-project/sglang/pull/61170) (`40.2k★`); [`vllm-ascend`](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) (`3.6k★`, `7/7` `DCO+ci-basic` green: [`#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900) [`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982) [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983) [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168) [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215) [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226) [`#28332`](https://github.com/vllm-project/vllm-ascend/pull/28332)); [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311) (`6.2k★`); [`vLLM-metax#407`](https://github.com/MetaX-MACA/vLLM-metax/pull/407), [`#408`](https://github.com/MetaX-MACA/vLLM-metax/pull/408); [`FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946), [`#12968`](https://github.com/flagos-ai/FlagGems/pull/12968); [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514), [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515); [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42), [`#43`](https://github.com/flagos-ai/FlagMega/pull/43) (10/10 CI green)

*(Note: Ascend 950 `arch35` hardware KB remains `Provisional / Public Source Only`, though `#4053/#4057/#4059` passed official upstream Ascend 950 A5 CI runners; `¥10.91` / `$0` cash figures count cloud GPU compute bills only and exclude Coding Agent LLM subscriptions/tokens. Plus 2 Open `modded-nanogpt` Track 3 PRs `#425/#429`.)*

</details>

---

### 💡 我在做什么：AI-Native Multi-Agent Systems Orchestrator

我并不是传统科班出身、靠肉身背汇编手搓底层指令集的老兵。我真正擅长的，是**深度理解 AI 的边界与失效模式，把多个 AI 角色编排成有分工、会红蓝对抗、直连「不可篡改子进程沙箱裁判台」持续迭代的协作军团（AI 原生团队范式）**。

在外部算力约束持续收紧的当下，我希望为中国 AI 生态的长期突围添几块扎实的砖：从最底层的**四大真实硅片生态（NVIDIA CUDA + 华为昇腾 910B4/950 + 沐曦 C550 + 192 GiB AMD Instinct MI308X）**切入，向上延伸到**大语言模型预训练优化器与架构创新**。我们主动裁剪了 24 个纯 CPU / 无真卡 PR，把全部精力聚焦在**真合并、真硬件 CI 全绿、真硅片复现**的高信噪比硬核突破上。

#### 🎯 开放协作与资源对接（Open to Collaborate）
- **下一代国产真机测试算力**：昇腾 910C / 950（`arch35`）、多卡超节点，或沐曦 / 海光 / 寒武纪 / 摩尔线程远程测试环境 —— 同步反哺公开基准、上游开源 PR 与底层算子提速；
- **一线生产级性能瓶颈（POC 共建）**：大模型厂商、智算中心或推理云团队线上真实卡脖子的 W8A8 / FP8 / MoE / 线性注意力热路径；
- **强互补的底层工程与产业伙伴**：有芯片原厂编译器、AI Infra 大集群稳定性或 B 端交付经验、认同「以人引领多 Agent 协作 + 不可篡改真机裁判」的工程师 / 潜在联创；
- **开源社区与硬科技早期生态**：`TileLang` / `TileOPs` / `TileFoundry` / `CANN` / `triton-ascend` / `vLLM` / `vllm-ascend` / `SGLang` / `ROCm/aiter` / `FLA` / `FlagOS` 异步深度共建。

---

### 🔥 自研开源双旗舰（Apache-2.0 · 同步国内免墙 GitCode 镜像）

1. **[`KernelForge v0.8.0` (`ascend-kernel-forge`)](https://github.com/zabr1314/ascend-kernel-forge)** *(tag `v0.8.0` @ `bc67186` · `main` `d3935ef` · Cloud CI 双绿 · [GitCode 免墙镜像](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge))* — **`python -I` 子进程隔离防作弊裁判台 + 全 6 Harness 统一 256-bit HMAC 父进程验签 + `akf gauntlet` `20/20` 真实反作弊全拦截（0 GPU / 2 秒复现 / 0 误报）+ 3 条实卡验证 BiShengIR 910B4 铁律 + 5 角色 `playbook/` + 6 套跨工具即插即用 `skills/` + 4 篇带《人类决策笔记》战例 `case_studies/`**，并含昇腾 910B4 **4 条生产级 Transformer 算子链**：
   - **完整 W8A8 Transformer MLP Block**：单算子 `aiv_add_rmsnorm_dynamic_quant` **15/17 胜华为官方融合核**（最高 **`1.17×`**，`(41,4096)` 落后 `0.91×` 已披露）；全链对比 `StockFusMLP` **L2-Hot 13/15（`1.15×`）**、**L2-Cold 11/15（`1.11×`，4 组大 M `5120` `-0.4%`–`-3.0%`）**；
   - **生产 W8A8 `SwiGLU + DynQuant + FRACTAL_NZ QMM`**：Bit-Exact `q_diff=0`，端到端 **20/20 全胜 `FRACTAL_NZ`**（L2-Hot **`1.31×`**，L2-Cold **`1.22×`**）；
   - **FP16 `SwiGLU + DownProj` 3 代自动演进**：L2-Hot **18/18 全胜** `aclnnOut`（`1.44×`）与 `aclnnNZ`（`1.37×`），L2-Cold **16/18 胜 `aclnnOut`**；
   - **[`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear)**：L2-Cold **18/18 全胜**，跨两大算子链 **75/75 完胜单核原生 `MIX_AIC_1_2`**（[知乎拆解](https://zhuanlan.zhihu.com/p/2119447427690280279) · [昇腾连载](https://www.hiascend.com/developer/blog/details/02240233475852095131)）。
2. **[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)** *(28/28 单测 + 3/3 CI 绿 + 真实 **AMD MI308X 192 GiB `gfx942`** & **MetaX C550** 实卡账本 · [GitCode 镜像](https://gitcode.com/gcw_jEmkCup3/openkda-multi-backend))*（魔搭 2027 AI Hackathon Track 1.1，Apache-2.0）：4 厂商后端 + 子进程防作弊裁判 + 自主演进循环与 CLI。

---

### 🧠 大模型预训练与架构创新：[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) & `modded-nanogpt` Track 3

- **[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)** *([GitCode](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon))*：完整顶会级论文源码 + 56/56 AST 零 `eigh`/零 `svd` 单测 + 128 场单卡 A100-40GB 实证（FineWeb10B）。揭示「输出头瓶颈遮蔽效应」，并提出 3 行 `PreSNR` + 常数 $O(d^2)$ `EMA-VocabMuon`：**1.334B MoE / 64E 再降 `-5.15 PPL`**（等墙钟同步胜出，额外开销仅 `+1.42%`），**400M Dense 再降 `-6.45 PPL`**，CUTLASS `F.grouped_mm` 提速 **`1.94×–2.82×`**。
- **`KellerJordan/modded-nanogpt` Track 3 ([PR `#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429))** *(OPEN)*：**`2,275` 步**（`n=16` H100 连续种子，`val_ema = 3.2789 < 3.28`，单向 $t = -3.089, p = 0.00374$），较官方 `#46` 减少 **`415` 步（`-15.43%`）**。

| `DualPolarMuon` 跨架构实测总览（154M–1.334B MoE & 150M–400M Dense） | Dense vs MoE 收益放大与精度–路由 Pareto 前沿 |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig4_dense_vs_moe_and_pareto.png" width="420" /> |

---

### 🏆 NVIDIA 硅片前线：[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)（GPU MODE PMPP v3 · `zabr_`）

> **零手写底层 CUDA，在 [gpumode.com](https://www.gpumode.com/) 8 算子 × 4 卡（A100 / H100 / L4 / B200）32 榜全通过 6/6 公私集硬校验（核验至 `2026-12-20 07:27 UTC`，9 张未裁剪原图见 [`assets/dec15/`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15)）：峰值 `16/32` 全球第一（50.0%），实时 `11/32 #1`，H100 `conv2d_v3 #1`，A100 `histogram_v3 #1`，L4 `8/8` 全前二，零本地真机盲打 B200 峰值 `#3`（距第一 `32 ns`）。**

| `sort_v3` — H100 / A100 / L4 三卡全 `#1` *(Dec 15 峰值快照)* | `histogram_v3` — 零真机盲打 B200 `#3`（距第一仅差 32 ns）*(Dec 15 峰值快照)* |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/01_sort_rank1_h100_a100_l4.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/08_histogram_b200_rank3_32ns.png" width="420" /> |

---

### 📬 欢迎交流 (Connect)

- **Email**: `yulin@yuyuanaigc.com`
- **知乎 (Zhihu)**: [910B4 深度实测专栏](https://zhuanlan.zhihu.com/p/2119447427690280279)
- **掘金 / CSDN**: [稀土掘金（首页推荐）](https://juejin.cn/post/7722692404391198771) · [CSDN（93 分高质量）](https://blog.csdn.net/zabr1314/article/details/173002209)
- **GitCode（国内免墙）**: [gcw_jEmkCup3/ascend-kernel-forge](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge) · [gcw_jEmkCup3/openkda-multi-backend](https://gitcode.com/gcw_jEmkCup3/openkda-multi-backend) · [gcw_jEmkCup3/DualPolarMuon](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon)
- **X (Twitter)**: [@Gprofessor516](https://x.com/Gprofessor516)
- **Discord / GPU MODE**: `zabr_` ([gpumode.com](https://www.gpumode.com/))
