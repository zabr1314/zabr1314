### 洪玉麟（`zabr1314`）

**深圳铸核科技（KernelForge）创始人**，现居深圳。致力于以 **AI-Native 多智能体工程范式**，攻克国产芯片（华为昇腾、沐曦等）的底层算子、编译器与大模型推理瓶颈，正面应对算力封锁。

> **关于工作方式**：我并非传统手写 C++/CUDA 工程师出身——以下国产卡底层算子、推理引擎、编译器缺陷定位与 `32` 笔顶流开源合入，均是在极短时间内通过自建的多智能体编排与真硅片冷缓存 / 硬件计数器防作弊闭环（Harness Engineering）驱动产出。

---

#### 开源代表作

- **底层算子、推理与冷缓存验证工具链**
  - [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)：昇腾 NPU Triton AST 静态预检器、编译器源码检查规则与 `python -I` 隔离冷 L2 评测套件（内置 `20/20` 防评测作弊测试用例）。
  - [`npu-truth`](https://github.com/zabr1314/npu-truth)：零外部依赖的昇腾 / 沐曦 / ROCm 推理诊断 CLI，覆盖容器 `/dev/shm` 与核数拓扑预检、SSE 压测 `prefix_cache_hits == 0` 审计，以及昇腾 `msprof` 通信统计去重。
  - [`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)：面向华为昇腾 910C 的独立 `W4A8C8` 推理与投机解码实现（单卡完成 `16K / 100K` `10/10` 精确 NIAH 召回，长上下文持续推至 `327K` 恒定显存）。
  - [`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)：昇腾 910C 上 `Qwen3.5-9B` 的自研底层算子与双图 `ACLGraph` 投机解码实现（实测较官方 CANN `W4A16_G128_NZ` 提速 `1.89×`），配套开源标准 ModelSlim 量化权重（[ModelScope](https://modelscope.cn/models/zabr1314/Qwen3.5-9B-W8A8-Dynamic-Ascend) / [Hugging Face](https://huggingface.co/zabr/Qwen3.5-9B-W8A8-Dynamic-Ascend)）。
  - [`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend) · [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)：面向 AMD ROCm / 沐曦 C550 的 KDA 线性注意力算子冷缓存评测集，以及 GPU MODE PMPP v3 公开赛 CUDA 算子与架构验证笔记。
- **多智能体与 Harness Engineering 方法论底座**
  - [`Hermes-Engineering-ai-agent-`](https://github.com/zabr1314/Hermes-Engineering-ai-agent-) · [`Syntropy`](https://github.com/zabr1314/Syntropy)：围绕 Harness Engineering、上下文工程与多智能体协同编排的系统化实践沉淀。

---

#### 精选上游贡献（共 `32` 笔已合入，按类别透明拆分）

- **核心性能算子与新一代硬件使能（6 笔已合入）**
  - [`fla-org/flash-linear-attention#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365)：昇腾线性注意力反向融合算子（3D 标量门控实测 `52.6×–81.9×` 提速，A2/A3/A5 硬件 CI 通过）。
  - [`flagos-ai/FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) · [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)：针对沐曦 C550 64 KB 片上存储约束重写的解耦 KV 注意力与 GQA 核。
  - [`cann/catlass!2481`](https://gitcode.com/cann/catlass/pull/2481) · [`cann/ops-cv!4097`](https://gitcode.com/cann/ops-cv/pull/4097)：C++ GEMM 模板库 MoE 跨核同步修复（Ascend 950PR 实测合入）与 Arch35 SIMT `col2im` 64 位索引溢出修复（Ascend 950DT 实测合入）。
  - [`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76)：多卡上下文并行边界脏状态污染修复（`33/33` 单测通过）。
- **编译器 Lowering、运行时正确性与工程边界修复（26 笔已合入）**
  - [`tile-ai/TileFoundry`](https://github.com/tile-ai/TileFoundry/pulls?q=author%3Azabr1314+is%3Amerged)（5 笔，H200 真机复现合入：CuTe 规约、CTA 共享内存越界、TMA 步长、swizzle 布局与组合视图 lowering）、[`tile-ai/TileOPs`](https://github.com/tile-ai/TileOPs/pulls?q=author%3Azabr1314+is%3Amerged)（13 笔）、[`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019) / [`#7020`](https://github.com/pytorch/torchtitan/pull/7020)、[`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42) / [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)、华为 `CANN`（3 笔）及 [`verl#9526`](https://github.com/verl-project/verl/pull/9526)。
- **代表性社区复现与编译器缺陷报告**
  - [`ROCm/aiter#10266`](https://github.com/ROCm/aiter/pull/10266)：FlashKDA 数值漂移修复，经 AMD 工程师在真实 `MI325X` 独立复测将 512K 链式误差从 `10.9%` 降至 `0.24%`。
  - [`Ascend/AscendNPU-IR#1503`](https://gitcode.com/Ascend/AscendNPU-IR/issues/1503) · [`#1505`](https://gitcode.com/Ascend/AscendNPU-IR/issues/1505) · [`triton-lang/triton-ascend#4184`](https://github.com/triton-lang/triton-ascend/issues/4184)：`bishengir-compile` 段错误（`[32, 32]` 纯 Triton 独立最小复现）、`DecomposeOperation.cpp:76` 源码级定位 `dav-c220 EZ9999` 及 32B 对齐缺陷报告。

---

#### 评测原则与联系

- **评测纪律**：公开与内部基准一律坚持冷 L2 冲刷、同拓扑/同并发对照、硬件计数器复核（`0 AI_CPU`）及独立复现脚本，明确区分单算子、拓扑调整与整网端到端收益边界。
- **合作与交流**：专注国产异构算力的整机推理结果交付、真实生产负载联合验证与算力共建，欢迎芯片原厂、智算平台、大模型团队及同行直接联系。
- 微信：`Relieved__Nostalgia` · X：[@Gprofessor516](https://x.com/Gprofessor516) · [知乎](https://zhuanlan.zhihu.com/p/2120897335303722016) · [GitCode](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
