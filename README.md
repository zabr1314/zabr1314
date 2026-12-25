<div align="center">

# Relax (`zabr1314`)

**Multi-agent systems orchestration paired with isolated hardware verification — learning from first principles and contributing verifiable work upstream.**

<p>
  <a href="mailto:yulin@yuyuanaigc.com"><img src="https://img.shields.io/badge/Email-yulin%40yuyuanaigc.com-334155?style=flat-square&logo=maildotru&logoColor=white" alt="Email" /></a>
  <a href="https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge"><img src="https://img.shields.io/badge/GitCode-Mirrors-475569?style=flat-square&logo=git&logoColor=white" alt="GitCode" /></a>
  <a href="https://zhuanlan.zhihu.com/p/2119811998036801241"><img src="https://img.shields.io/badge/Zhihu-Tech%20Notes-0F62FE?style=flat-square&logo=zhihu&logoColor=white" alt="Zhihu" /></a>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-1E293B?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
</p>

</div>

---

### 关于我 · About

我不是传统科班出身的底层汇编老兵，仍在持续学习算子、编译器与大模型预训练的工程基础。我最核心的实践能力是**多 Agent 协同调度（Multi-Agent Orchestration）**——把复杂底层任务拆解为架构设计、硬件知识抽象（`SKILL.md`）、并行实现、独立红队审查与不可篡改的子进程真机验证闭环，尽量把可复现的 bug 修复、评测工具与实测记录沉淀回开源社区。

*Not a decade-long hand-written assembly veteran — still learning low-level systems from first principles. My core focus is **multi-agent orchestration**: decomposing hard kernel, compiler, and pretraining problems across specialized AI roles (design, hardware `SKILL.md` constraints, implementation, adversarial red-teaming) anchored by isolated subprocess verification and real-hardware testing.*

---

### 阶段性可核验成果 · Selected Verifiable Work

> 以下仅列出可直接核验上游合并记录、官方硬件 CI 日志或公开第三方榜单的阶段性进展；所有 `MERGED` 与 `OPEN` 状态均如实标注。

| 方向 | 阶段性成果与核验说明 | 原始证明链接 |
|---|---|---|
| **1. 核心上游仓正式合入（`10` 个 `MERGED`）** | • **`tile-ai` 核心仓 `8` 枚 `MERGED`**：`TileFoundry` **2 枚**（`@zhen8838` 合入，H200 实机复现 CuTe factored-layout reduce 误编译 `#439` 与 CTA-shared 32× 显存越界 `#440`）；`TileOPs` **6 枚**（`@lcy-seso` 合入，覆盖非零卡号 NPU profiling、nightly 覆盖前缀、无张量 `current_device()`、`meta`/`FakeTensor` 视图别名校验、cuDNN 描述符双释放及 API 兼容性校验）。<br>• **华为官方 CANN 核心仓 `2` 枚 `MERGED`**：`cann/ops-nn#21691`（C++ 算子主仓，修复 `aclnnQuantizedBatchNorm` 混合 dtype 校验并关闭 `#13646`，主干 commit `5f0014c2`）；`cann/cannbot-knowledge#420`（`@wangsj0012` 合入，昇腾 910B4 实卡调优手册收入官方知识库主干）。 | [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439) · [`#440`](https://github.com/tile-ai/TileFoundry/pull/440) · [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486) · [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488) · [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490) · [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494) · [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497) · [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498) · [`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691) · [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420) |
| **2. 昇腾底层算子、编译器与评测防作弊工具** | • 开源 [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge) (`v0.8.0`, Apache-2.0)：独立 `python -I` 子进程验签裁判台（`20/20` 反作弊自测用例）、5 角色多 Agent 调度协议与硬件 `SKILL.md`，及 910B4 实测算子链（W8A8 单算子 `15/17` 及 `SwiGLU+FRACTAL_NZ` `20/20` 优于基线，慢于基线的形状亦如实记录）；配套 [`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear)。<br>• 向 `triton-ascend` 提交 **4 枚 C++/MLIR 编译器 lowering PR**（`#4053`/`#4057`/`#4059`/`#4066`，`OPEN`，上游昇腾 A3 与 950 硬件 CI 均为 `9 passed, 1 skipped`）。<br>• 向华为官方 CANN 仓库提交其余多枚修复（`OPEN`，均过官方 CI），含 `ops-nn#21626`（`lgtm 2/2 + activation approve 1/1`）、`ops-transformer#20649`（Fixes `#10268`）及 `cann-bench#738`、`cannbot-skills#2268`、`cann-recipes-train#495` 等评测与奖励修复。 | [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge) · [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053) · [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057) · [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059) · [`#4066`](https://github.com/triton-lang/triton-ascend/pull/4066) · [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) · [`ops-transformer#20649`](https://gitcode.com/cann/ops-transformer/pull/20649) · [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268) |
| **3. NVIDIA GPU MODE 公开榜单实践** | 参与 [gpumode.com](https://www.gpumode.com/) PMPP v3 公开赛（账号 `zabr_`，8 算子 × 4 卡 A100/H100/L4/B200，核验于 `2026-12-20 07:27 UTC`）：32 项均通过公私集校验，峰值 `16/32` 排第一（当时实时 `11/32 #1`，含 H100 `conv2d_v3 #1` 与 A100 `histogram_v3 #1`）；未裁剪原图与调试记录已归档。 | [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels) · [未裁剪截图归档](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15) |
| **4. 大模型预训练优化器与架构实验** | • [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)：基于 128 次单卡 A100-40GB（FineWeb10B）实验，研究 Muon 后输出头瓶颈，提出 3 行 `PreSNR` 与常数内存 `EMA-VocabMuon`（`56/56` 零 `eigh` 单测；1.334B MoE `-5.15 PPL`、400M Dense `-6.45 PPL`、`F.grouped_mm` `1.94×–2.82×`）。<br>• `KellerJordan/modded-nanogpt` Track 3（`#429`，`OPEN`）：16 组 H100 随机种子达 `2,275` 步（`val_ema = 3.2789 < 3.28`，`p = 0.00374`，较基线 `#46` 减少 415 步）。 | [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) · [`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429) |
| **5. 推理框架与异构硬件社区提交（`OPEN`）** | 在 NVIDIA A10、昇腾 910B4、AMD MI308X (`gfx942`) 与沐曦 C550 上复现并提交上游修复与适配：`vllm#77685/#77686`（TurboQuant 非 2 次幂崩溃与 `int32` 步长溢出）、`sgl-kernel-npu#1304/#1308`（910B4 算子优化，`#1308` 17/17 零回归）、`vllm-ascend`（4 枚 PR 已纳入 `#27461` 索引）、`ROCm/aiter#10264/#10266`（MI308X 真机修复）及 `flash-linear-attention#2311`（MetaX C550 后端适配）；同卡 MI308X TileLang 实测 `FusedAddRMSNorm` 达 `1,956.6 GB/s`（`1.09×` vs `torch.compile`，较慢算子亦已公开记录）。 | [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685) · [`#77686`](https://github.com/vllm-project/vllm/pull/77686) · [`sgl-kernel-npu#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308) · [`vllm-ascend#27461`](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) · [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264) · [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311) |

<details>
<summary>📋 <b>完整活跃上游 PR 索引（10 MERGED + 42 OPEN 算力仓 PR + 2 篇 modded-nanogpt PR · 点击展开）</b></summary>

- **`tile-ai` 生态（`8 MERGED` + `6 OPEN`）**：
  - **MERGED**: [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439), [`#440`](https://github.com/tile-ai/TileFoundry/pull/440), [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486), [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488), [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490), [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494), [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497), [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498)
  - **OPEN**: [`tilelang#5428`](https://github.com/tile-ai/tilelang/pull/5428), [`#5429`](https://github.com/tile-ai/tilelang/pull/5429), [`tilelang-ascend#2111`](https://github.com/tile-ai/tilelang-ascend/pull/2111), [`#2112`](https://github.com/tile-ai/tilelang-ascend/pull/2112), [`tilelang-metax#166`](https://github.com/tile-ai/tilelang-metax/pull/166), [`#167`](https://github.com/tile-ai/tilelang-metax/pull/167)
- **华为 CANN 官方社区（`2 MERGED` + `8 OPEN`）**：
  - **MERGED**: [`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691) (`master @ 5f0014c2`), [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)
  - **OPEN**: [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626) (`lgtm 2/2 + activation approve 1/1`), [`ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573), [`ops-transformer#20649`](https://gitcode.com/cann/ops-transformer/pull/20649), [`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481), [`cann-bench#738`](https://gitcode.com/cann/cann-bench/pull/738) ([RFC `#599`](https://gitcode.com/cann/cann-bench/issues/599)), [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268), [`cannbot#756`](https://gitcode.com/cann/cannbot/pull/756), [`cann-recipes-train#495`](https://gitcode.com/cann/cann-recipes-train/pull/495)
- **Triton 与 AMD ROCm（`7 OPEN`）**：
  - [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053), [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057), [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059), [`#4066`](https://github.com/triton-lang/triton-ascend/pull/4066); [`triton#13418`](https://github.com/triton-lang/triton/pull/13418); [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264), [`#10266`](https://github.com/ROCm/aiter/pull/10266)
- **推理与算子库（`21 OPEN`）**：
  - [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685), [`#77686`](https://github.com/vllm-project/vllm/pull/77686); [`sgl-kernel-npu#1304`](https://github.com/sgl-project/sgl-kernel-npu/pull/1304), [`#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308); [`sglang#61170`](https://github.com/sgl-project/sglang/pull/61170); [`vllm-ascend`](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) ([`#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900) [`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982) [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983) [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168) [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215) [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226) [`#28332`](https://github.com/vllm-project/vllm-ascend/pull/28332)); [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311); [`vLLM-metax#407`](https://github.com/MetaX-MACA/vLLM-metax/pull/407), [`#408`](https://github.com/MetaX-MACA/vLLM-metax/pull/408); [`FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946), [`#12968`](https://github.com/flagos-ai/FlagGems/pull/12968); [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514), [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515); [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42), [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)
- **预训练研究（`2 OPEN`）**：
  - [`modded-nanogpt#425`](https://github.com/KellerJordan/modded-nanogpt/pull/425), [`#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)

</details>

---

### 部分实测截图 · Snapshots

| [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) · 跨架构预训练实测（154M–1.334B MoE & 150M–400M Dense） | [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels) · GPU MODE `sort_v3`（Dec 15 峰值快照） |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/01_sort_rank1_h100_a100_l4.png" width="420" /> |

---

### 交流与共建 · Open to Collaborate

非常欢迎前辈与同行交流指正，尤其期待在以下方向共同探索：
- **异构硬件测试环境**：昇腾 910C/950、沐曦、海光、寒武纪、摩尔线程等真机测试资源，用于复现社区 issue 与沉淀公开基准；
- **实际工程瓶颈交流**：推理与训练中的 W8A8 / FP8 / MoE / 线性注意力热路径、评测防作弊规范；
- **开源社区异步共建**：`TileLang` / `TileOPs` / `TileFoundry` / `CANN` / `triton-ascend` / `vLLM` / `SGLang` / `ROCm/aiter` / `FLA` 等项目协作，也欢迎结识认同多 Agent 协同调度 + 严格真机验证范式的工程伙伴。

### 联系方式 · Links

- **Email**: `yulin@yuyuanaigc.com`
- **技术笔记**: [知乎（20 类评测作弊与防作弊实践）](https://zhuanlan.zhihu.com/p/2119811998036801241) · [知乎（MLIR 与 vLLM 实录）](https://zhuanlan.zhihu.com/p/2119774839657517746) · [知乎（昇腾 910B4 实测）](https://zhuanlan.zhihu.com/p/2119447427690280279) · [稀土掘金](https://juejin.cn/post/7722848380545531923) · [CSDN](https://blog.csdn.net/zabr1314/article/details/173050902)
- **GitCode（国内镜像）**: [ascend-kernel-forge](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge) · [DualPolarMuon](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon) · [openkda-multi-backend](https://gitcode.com/gcw_jEmkCup3/openkda-multi-backend)
- **X / Discord**: [@Gprofessor516](https://x.com/Gprofessor516) · `zabr_`
