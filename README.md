<div align="center">

# Relax (`zabr1314`)

<p>
  <a href="mailto:yulin@yuyuanaigc.com"><img src="https://img.shields.io/badge/Email-yulin%40yuyuanaigc.com-334155?style=flat-square&logo=maildotru&logoColor=white" alt="Email" /></a>
  <a href="#链接--links"><img src="https://img.shields.io/badge/WeChat-Relieved____Nostalgia-07C160?style=flat-square&logo=wechat&logoColor=white" alt="WeChat" /></a>
  <a href="https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge"><img src="https://img.shields.io/badge/GitCode-Mirrors-475569?style=flat-square&logo=git&logoColor=white" alt="GitCode" /></a>
  <a href="https://zhuanlan.zhihu.com/p/2120176480944649683"><img src="https://img.shields.io/badge/Zhihu-Tech%20Notes-0F62FE?style=flat-square&logo=zhihu&logoColor=white" alt="Zhihu" /></a>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-1E293B?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
</p>

</div>

---

### 近 1 个月可核验工程记录（2026.12）· Verifiable Work (Past Month)

> 以下全部记录均完成于最近 1 个月内（`2026 年 12 月`），按外部可核验含金量与技术纵深由高到低排列；`MERGED` 与 `OPEN` 状态均按实况标注。

| 方向 | 工程记录与核验数据 | 原始链接 |
|---|---|---|
| **1. 上游开源仓正式合入（`13` 个 `MERGED`）** | • **`tile-ai`（`9 MERGED`）**：`TileFoundry` **2 枚**（`@zhen8838` 合入，H200 实机复现 CuTe factored-layout reduce 误编译 `#439` 与 CTA-shared 32× 显存越界 `#440`）；`TileOPs` **7 枚**（`@lcy-seso` 合入，覆盖非零卡号 NPU profiling、nightly 覆盖前缀、`current_device()`、`meta`/`FakeTensor` 视图别名、cuDNN 描述符双释放、API 兼容校验及 caller-allocated/in-place `CompiledProgram` 启动校验）。<br>• **华为官方 CANN（`2 MERGED`）**：`cann/ops-nn#21691`（C++ 算子主仓，修复 `aclnnQuantizedBatchNorm` 混合 dtype 校验关闭 `#13646`，合入 `master @ 5f0014c2`）；`cann/cannbot-knowledge#420`（`@wangsj0012` 合入，昇腾 910B4 实卡调优手册）。<br>• **字节开源 `verl`（`1 MERGED`）**：`verl-project/verl#9526`（`@wucong25` 合入，修复昇腾 `HCCLDeltaShardedCheckpointEngine` 仅在 NPU 宿主注册）。<br>• **智源 `FlagMega`（`1 MERGED`）**：`flagos-ai/FlagMega#43`（`@sunnycase` 合入，修复流式特殊 token 前缀截断、Qwen4 XML 缩进及 think/tool 解析一致性）。 | [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439) · [`#440`](https://github.com/tile-ai/TileFoundry/pull/440) · [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486) · [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488) · [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490) · [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494) · [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497) · [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498) · [`#3505`](https://github.com/tile-ai/TileOPs/pull/3505) · [`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691) · [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420) · [`verl#9526`](https://github.com/verl-project/verl/pull/9526) · [`FlagMega#43`](https://github.com/flagos-ai/FlagMega/pull/43) |
| **2. 昇腾 910C 单卡端到端推理与投机解码引擎** | • [`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)：昇腾 910C 单 Die（`Ascend910_9362`，`20.02 GiB` HBM + `26.04 GiB` Host RSS 含 PLE，CANN `9.0.0`）`Qwen/Qwen4-35B-A3B` W4A8C8 独立推理与内置 MTP 投机解码引擎（零 `transformers` 依赖）：12 题 6 场景混合均值 **`100.7 tok/s`**（`K=4`，较 Wave 27 AR `56.6 tok/s` `1.78×`、较初版 `26.3 tok/s` `3.83×`），数学峰值 **`140.0 tok/s`**（`256/256` 贪心一致），16K 稀疏上下文 **`120.3 tok/s`**（`K=3`），最高熵中文创意下限 `66.7 tok/s`，`N=2048` `PPL = 6.6218`。<br>• [`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)：昇腾 910C 单卡 `Qwen3.5-9B`（24 层 GDN + 8 层全注意力 + 内置 MTP，5 个定制 910C 核 + Fused 2-Graph `ACLGraph`，总权重 `6.90 GiB`）：12 题端到端均值 **`150.9 tok/s`**（`K=3`，较 Step 4 E2E `68.3 tok/s` **`2.21×`**、较官方 CANN `W4A16_G128_NZ` model-only `79.9 tok/s` **`1.89×`**、较原生 BF16 model-only `50.2 tok/s` **`3.00×`**），数学峰值 **`196.4 tok/s`**，16K 上下文 **`165.3 tok/s`**，创意下限 `111.0 tok/s`。 | [`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend) · [`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn) |
| **3. NVIDIA GPU MODE 全球公开榜单** | [gpumode.com](https://www.gpumode.com/) PMPP v3 公开赛（账号 `zabr_`，8 算子 × 4 卡 A100/H100/L4/B200，核验于 `2026-12-20 07:27 UTC`）：32/32 通过公私集校验，峰值 `16/32 #1`（快照时实时 `11/32 #1`，含 H100 `conv2d_v3 #1` 与 A100 `histogram_v3 #1`）；未裁剪原图与调试记录已归档。 | [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels) · [未裁剪截图归档](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15) |
| **4. 大模型预训练优化器与架构** | • [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)：基于 128 次单卡 A100-40GB（FineWeb10B）实验，提出 3 行 `PreSNR` 与常数内存 `EMA-VocabMuon`（`56/56` 零 `eigh` 单测；1.334B MoE `-5.15 PPL`、400M Dense `-6.45 PPL`、`F.grouped_mm` `1.94×–2.82×`）。<br>• `KellerJordan/modded-nanogpt` Track 3（`#429`，`OPEN`）：16 组 H100 随机种子达 `2,275` 步（`val_ema = 3.2789 < 3.28`，`p = 0.00374`，较基线 `#46` 减少 415 步）。 | [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) · [`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429) |
| **5. 编译器、CANN 与主流推理框架在途提交（`OPEN`）** | • `triton-ascend` **4 枚 C++/MLIR 编译器 lowering PR**（`#4053`/`#4057`/`#4059`/`#4066`，上游昇腾 A3 与 950 硬件 CI 均为 `9 passed, 1 skipped`）。<br>• 华为官方 CANN 其余 **12 枚在途 PR**（均过官方 CI），含 `ops-nn#21626`（`lgtm 2/2 + activation approve 1/1`）、`ops-transformer#20649`、`cann-bench#738`、`cannbot-skills#2268`、`cann-recipes-train#495` 等。<br>• 跨芯片推理与算子库融合核/修复：`sglang#61529`（910C DeepSeek-V4 MoE 融合核，`45/45` 通过，384 MB 冷 L2 10 组 ABBA 几何均值 **`5.452×`** 最高 `15.96×`，复现 `torch.compile` UB 溢出）、`vllm#77685/#77686`（A10 TurboQuant 崩溃与 `int32` 步长溢出）、`sgl-kernel-npu#1308/#1334/#1338`、`vllm-ascend`（`#28215`/`#28168`/`#28226` 等入 `#27461` 索引）、`ROCm/aiter#10264/#10266` 及 `flash-linear-attention#2311`；AMD MI308X (`gfx942`) TileLang 实测 `FusedAddRMSNorm` 达 `1,956.6 GB/s`（`1.09×` vs `torch.compile`，较慢算子同步公开）。 | [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053) · [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057) · [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059) · [`#4066`](https://github.com/triton-lang/triton-ascend/pull/4066) · [`sglang#61529`](https://github.com/sgl-project/sglang/pull/61529) · [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) · [`ops-transformer#20649`](https://gitcode.com/cann/ops-transformer/pull/20649) · [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685) · [`#77686`](https://github.com/vllm-project/vllm/pull/77686) · [`sgl-kernel-npu#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308) · [`#1338`](https://github.com/sgl-project/sgl-kernel-npu/pull/1338) · [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264) · [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311) |
| **6. 昇腾算子预检与隔离评测工具链** | [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)（`v0.9.4`，Apache-2.0）：零依赖标准库 910C Triton AST 静态预检器（`akf lint-triton` 9 条真机规则，支持裸 `python3 -I -S` 及 GitHub/GitCode CI 门禁）、`python -I` 隔离评测套件（`20/20` 用例）与 910B4 算子链（W8A8 单算子 `15/17`、`FRACTAL_NZ` `20/20` 优于基线，慢于基线的形状如实记录）；配套 [`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear)。 | [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge) · [`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear) |

<details>
<summary>📋 <b>活跃上游 PR 精选索引（13 MERGED + 48 OPEN 算力仓 PR + 2 篇 modded-nanogpt PR · 点击展开）</b></summary>

- **`tile-ai` 生态（`9 MERGED` + `8 OPEN`）**：
  - **MERGED**: [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439), [`#440`](https://github.com/tile-ai/TileFoundry/pull/440), [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486), [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488), [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490), [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494), [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497), [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498), [`#3505`](https://github.com/tile-ai/TileOPs/pull/3505)
  - **OPEN**: [`TileFoundry#445`](https://github.com/tile-ai/TileFoundry/pull/445), [`tilelang#5428`](https://github.com/tile-ai/tilelang/pull/5428), [`#5429`](https://github.com/tile-ai/tilelang/pull/5429), [`tilelang-ascend#2111`](https://github.com/tile-ai/tilelang-ascend/pull/2111), [`#2112`](https://github.com/tile-ai/tilelang-ascend/pull/2112), [`#2114`](https://github.com/tile-ai/tilelang-ascend/pull/2114), [`tilelang-metax#166`](https://github.com/tile-ai/tilelang-metax/pull/166), [`#167`](https://github.com/tile-ai/tilelang-metax/pull/167)
- **华为 CANN 官方社区（`2 MERGED` + `12 OPEN`）**：
  - **MERGED**: [`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691) (`master @ 5f0014c2`), [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)
  - **OPEN**: [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) (`lgtm 2/2 + activation approve 1/1`), [`#21728`](https://gitcode.com/cann/ops-nn/pull/21728), [`#21739`](https://gitcode.com/cann/ops-nn/pull/21739), [`ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573), [`#20649`](https://gitcode.com/cann/ops-transformer/pull/20649), [`#20678`](https://gitcode.com/cann/ops-transformer/pull/20678), [`#20684`](https://gitcode.com/cann/ops-transformer/pull/20684), [`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481), [`cann-bench#738`](https://gitcode.com/cann/cann-bench/pull/738) ([RFC `#599`](https://gitcode.com/cann/cann-bench/issues/599)), [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268), [`cannbot#756`](https://gitcode.com/cann/cannbot/pull/756), [`cann-recipes-train#495`](https://gitcode.com/cann/cann-recipes-train/pull/495)
- **RL 与推理框架合入（`2 MERGED` + `1 OPEN`）**：
  - **MERGED**: [`verl#9526`](https://github.com/verl-project/verl/pull/9526), [`FlagMega#43`](https://github.com/flagos-ai/FlagMega/pull/43)
  - **OPEN**: [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42)
- **Triton 与 AMD ROCm（`6 OPEN`）**：
  - [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053), [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057), [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059), [`#4066`](https://github.com/triton-lang/triton-ascend/pull/4066); [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264), [`#10266`](https://github.com/ROCm/aiter/pull/10266)
- **推理与算子库（`21 OPEN`）**：
  - [`sglang#61170`](https://github.com/sgl-project/sglang/pull/61170), [`#61529`](https://github.com/sgl-project/sglang/pull/61529); [`sgl-kernel-npu#1304`](https://github.com/sgl-project/sgl-kernel-npu/pull/1304), [`#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308), [`#1334`](https://github.com/sgl-project/sgl-kernel-npu/pull/1334), [`#1338`](https://github.com/sgl-project/sgl-kernel-npu/pull/1338); [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685), [`#77686`](https://github.com/vllm-project/vllm/pull/77686); [`vllm-ascend`](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) ([`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982) [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983) [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168) [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215) [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226) [`#28332`](https://github.com/vllm-project/vllm-ascend/pull/28332)); [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311); [`vLLM-metax#407`](https://github.com/MetaX-MACA/vLLM-metax/pull/407), [`#408`](https://github.com/MetaX-MACA/vLLM-metax/pull/408); [`FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946), [`#12968`](https://github.com/flagos-ai/FlagGems/pull/12968); [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514), [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)
- **预训练研究（`2 OPEN`）**：
  - [`modded-nanogpt#425`](https://github.com/KellerJordan/modded-nanogpt/pull/425), [`#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)

</details>

---

### 部分实测截图 · Snapshots

| [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) · 跨架构预训练实测（154M–1.334B MoE & 150M–400M Dense） | [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels) · GPU MODE `sort_v3`（Dec 15 峰值快照） |
|---|---|
| <img src="./assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="./assets/01_sort_rank1_h100_a100_l4.png" width="420" /> |

---

### 链接 · Links

- **Email**: `yulin@yuyuanaigc.com`
- **WeChat**: `Relieved__Nostalgia`（添加请备注来意）
- **技术笔记**: [知乎（910C 零算力预检器与 DeepSeek-V4 MoE 实测）](https://zhuanlan.zhihu.com/p/2120176480944649683) · [知乎（20 类评测作弊与防作弊实践）](https://zhuanlan.zhihu.com/p/2119811998036801241) · [知乎（MLIR 与 vLLM 实录）](https://zhuanlan.zhihu.com/p/2119774839657517746) · [稀土掘金](https://juejin.cn/post/7722848380545531923)
- **GitCode（国内镜像）**: [ascend-kernel-forge](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge) · [DualPolarMuon](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon) · [openkda-multi-backend](https://gitcode.com/gcw_jEmkCup3/openkda-multi-backend)
- **X / Discord**: [@Gprofessor516](https://x.com/Gprofessor516) · `zabr_`

<p>
  <img src="./assets/wechat_qr.png" width="180" alt="WeChat QR - Relieved__Nostalgia" />
</p>
