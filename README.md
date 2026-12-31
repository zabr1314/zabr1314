### 洪玉麟（`zabr1314`）

现居深圳，AI 系统与底层算力基础设施创业中。专注非 CUDA 异构加速器（华为昇腾、沐曦、AMD ROCm）上的底层算子、推理引擎、编译器排障与冷缓存防作弊评测工具链。

---

#### 开源代表作

- **[`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)**：昇腾 NPU Triton AST 静态预检器、编译器源码检查规则与 `python -I` 隔离冷 L2 评测套件（内置 `20/20` 防评测作弊测试用例）。
- **[`npu-truth`](https://github.com/zabr1314/npu-truth)**：零外部依赖的昇腾 / 沐曦 / ROCm 推理诊断 CLI，覆盖容器 `/dev/shm` 与核数拓扑预检、SSE 压测 `prefix_cache_hits == 0` 审计，以及昇腾 `msprof` 通信统计去重。
- **[`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)**：面向华为昇腾 910C 的独立 `W4A8C8` 推理与投机解码实现（单卡完成 `16K / 100K` `10/10` 精确 NIAH 召回，长上下文持续推至 `327K` 恒定显存）。
- **[`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)**：昇腾 910C 上 `Qwen3.5-9B` 的自研底层算子与双图 `ACLGraph` 投机解码实现（实测较官方 CANN `W4A16_G128_NZ` 提速 `1.89×`），配套开源标准 ModelSlim 量化权重（[ModelScope](https://modelscope.cn/models/zabr1314/Qwen3.5-9B-W8A8-Dynamic-Ascend) / [Hugging Face](https://huggingface.co/zabr/Qwen3.5-9B-W8A8-Dynamic-Ascend)）。
- **[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)**：面向 AMD ROCm 与沐曦 C550 的跨后端 KDA 线性注意力算子与冷缓存评测集。
- **[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)**：GPU MODE PMPP v3 公开赛 CUDA 算子源码、验证脚本与四代 GPU 架构实验笔记。

---

#### 精选上游贡献（共 `32` 笔已合入，按类别透明拆分）

- **核心性能算子与新一代硬件使能（6 笔已合入）**
  - [`fla-org/flash-linear-attention#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365)：昇腾线性注意力反向融合算子（3D 标量门控实测 `52.6×–81.9×` 提速，A2/A3/A5 硬件 CI 通过）。
  - [`flagos-ai/FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) · [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)：针对沐曦 C550 64 KB 片上存储约束重写的解耦 KV 注意力与 GQA 核。
  - [`cann/catlass!2481`](https://gitcode.com/cann/catlass/pull/2481) · [`cann/ops-cv!4097`](https://gitcode.com/cann/ops-cv/pull/4097)：C++ GEMM 模板库 MoE 跨核同步修复（Ascend 950PR 实测合入）与 Arch35 SIMT `col2im` 64 位索引溢出修复（Ascend 950DT 实测合入）。
  - [`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76)：多卡上下文并行边界脏状态污染修复（`33/33` 单测通过）。
- **编译器 Lowering、运行时正确性与工程边界修复（26 笔已合入）**
  - [`tile-ai/TileFoundry`](https://github.com/tile-ai/TileFoundry/pulls?q=author%3Azabr1314+is%3Amerged)（5 笔，H200 真机复现合入：CuTe 规约、CTA 共享内存越界、TMA 步长、swizzle 布局与组合视图 lowering）、[`tile-ai/TileOPs`](https://github.com/tile-ai/TileOPs/pulls?q=author%3Azabr1314+is%3Amerged)（13 笔）、[`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019) / [`#7020`](https://github.com/pytorch/torchtitan/pull/7020)、[`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42) / [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)、华为 `CANN`（3 笔）及 [`verl#9526`](https://github.com/verl-project/verl/pull/9526)。
- **代表性社区复现与在途验证**
  - [`ROCm/aiter#10266`](https://github.com/ROCm/aiter/pull/10266)：FlashKDA 数值漂移修复，经 AMD 工程师在真实 `MI325X` 独立复测将 512K 链式误差从 `10.9%` 降至 `0.24%`。
  - [`Ascend/AscendNPU-IR#1503`](https://gitcode.com/Ascend/AscendNPU-IR/issues/1503)：自动化模糊测试捕获并最小化至 9 行的 `bishengir-compile` 段错误复现报告。

---

#### 评测原则与联系

- **评测纪律**：公开与内部基准一律坚持冷 L2 冲刷、同拓扑/同并发对照、硬件计数器复核（`0 AI_CPU`）及独立复现脚本，明确区分单算子、拓扑调整与整网端到端收益边界。
- **技术交流与算力共建**：欢迎芯片原厂、智算平台与大模型系统团队围绕真实生产负载验证、算力共建与底层系统技术直接交流。
- 微信：`Relieved__Nostalgia` · X：[@Gprofessor516](https://x.com/Gprofessor516) · [知乎](https://zhuanlan.zhihu.com/p/2120897335303722016) · [GitCode](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
