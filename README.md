### 洪玉麟（`zabr1314`）

**深圳铸核科技（KernelForge）创始人**，现居深圳。致力于以 **AI-Native 多智能体工程范式**，攻克国产芯片（华为昇腾、沐曦等）的底层算子、编译器与大模型推理瓶颈，正面应对算力封锁。

> **关于工作方式**：我并非传统手写 C++/CUDA 工程师出身——团队以自研本机 3D 多智能体协同工作室 **「开工岛」（闭源内部使用）** 为底座，打通多模型常驻合伙人工位、总部任务编排与冷缓存 / 硬件计数器自动复核闭环，在极短时间内驱动产出以下国产芯片底层算子、整机推理引擎、编译器缺陷定位与 **`33` 笔**顶流开源主线合入。

---

#### 核心闭源真卡实绩（仅披露实测口径 · 支持限流 API 复测）

- **华为昇腾 `1×910C` 裸金属 Cube 与 MoE 算子**：`W4A8_PC` 在 `384 MiB` 冷 L2 下 **`45/45`** 胜官方 CANN `W4A8`（`1.19×–1.88×`），`M≤64` 访存区 **`30/30`** 胜 `W8A8_NZ` 且权重显存 `-50%`；256 专家融合 MoE 核冷 L2 `M=8` 达 CANN 9.0 **`6.40×`**（`M=1` `2.80×–3.59×`，`msprof 384` 次 `0 AI_CPU`），40 层 `35B` 整网零重装净提速 **`+16.55%`**。
- **华为昇腾 `8×910B3` `220B` 整机推理优化（免升级老底座 `CANN 9.0`）**：`4×910B3 (TP=4)` JSON / Math 单流反超公开 `8×910B2` 标杆 **`+14.5%` / `+11.6%`**（Code 与 4 卡持平）；`TP=8` 单流提速 **`+37.9%–39.2%`**、同拓扑高并发 E2E `2.00×`（`203→405 tok/s`）；`DP=2×TP=4` 高并发稳态 **`1,279–1,317 tok/s`**（严格区分 `TP=8` 与 `DP2×TP4` 拓扑口径）。
- **沐曦 `1×C550 (64 GB)` `Qwen4-35B-A3B` 单卡引擎**：将原版 `105 GiB` 爆卡模型压进单卡（`19.8–23.1 GiB`），16 域真异构 `B=16` 静态 `CUDAGraph` 实测 Decode **`480.83 tok/s`**（含首字 E2E **`285.31 tok/s`**）+ 单卡 `128K` 长上下文实测（重复文本系统压测，非 NIAH）。
- **华为昇腾 S10 算子开发大赛（官方公开榜）**：纯 AI 军团数天打至 **`400.28` 分 · 全国 `#31`**（5 个裸金属 Ascend C 算子）。

---

#### 开源代表作（双推理引擎 + 评测诊断工具链）

- **[`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)**：面向华为昇腾 910C 的独立 `W4A8C8` 推理与投机解码引擎（单卡 `16K / 100K` `10/10` 精确 NIAH 召回，长上下文持续推至 `327K` 恒定显存）。
- **[`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)**：昇腾 910C 上 `Qwen3.5-9B` 自研底层算子与双图 `ACLGraph` 投机解码引擎（较官方 CANN `W4A16_G128_NZ` 提速 `1.89×`），配套标准 ModelSlim 量化权重（[ModelScope](https://modelscope.cn/models/zabr1314/Qwen3.5-9B-W8A8-Dynamic-Ascend) / [Hugging Face](https://huggingface.co/zabr/Qwen3.5-9B-W8A8-Dynamic-Ascend)）。
- **冷缓存防作弊与多芯诊断**：[`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)（Triton AST 预检 + 隔离冷 L2 评测台，`20/20` 反作弊用例）· [`npu-truth`](https://github.com/zabr1314/npu-truth)（零依赖昇腾 / 沐曦 / ROCm 预检、SSE 审计与 `msprof` 通信去重 CLI）。
- **跨后端算子评测与参考实现**：[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)（ROCm / 沐曦 C550 KDA 线性注意力评测集）· [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)（GPU MODE PMPP v3 CUDA 算子与架构实验笔记）。

---

#### 精选上游贡献（共 `33` 笔已合入，按类别透明拆分）

- **最新重点合入**：[`deepseek-ai/3FS#554`](https://github.com/deepseek-ai/3FS/pull/554)（DeepSeek 核心维护者 `@SF-Zhou` 亲审重开并合入 `vnext`）。
- **核心性能算子与新一代硬件使能（6 笔已合入）**：[`fla-org/flash-linear-attention#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365)（昇腾线性注意力反向融合核 3D 实测 `52.6×–81.9×`，A2/A3/A5 CI 通过）、[`flagos-ai/FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) / [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)（沐曦 C550 SRAM 感知双注意力核）、[`cann/catlass!2481`](https://gitcode.com/cann/catlass/pull/2481)（Ascend 950PR 实测合入）、[`cann/ops-cv!4097`](https://gitcode.com/cann/ops-cv/pull/4097)（Ascend 950DT 实测合入）、[`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76)（`33/33` 单测通过）。
- **编译器 Lowering、运行时正确性与工程边界修复（27 笔已合入）**：含上述 `deepseek-ai/3FS#554` 及 [`tile-ai/TileFoundry`](https://github.com/tile-ai/TileFoundry/pulls?q=author%3Azabr1314+is%3Amerged)（5 笔 H200 复现合入）、[`tile-ai/TileOPs`](https://github.com/tile-ai/TileOPs/pulls?q=author%3Azabr1314+is%3Amerged)（13 笔）、[`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019) / [`#7020`](https://github.com/pytorch/torchtitan/pull/7020)、[`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42) / [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)、华为 `CANN`（3 笔）与 [`verl#9526`](https://github.com/verl-project/verl/pull/9526)。
- **代表性社区复现与编译器缺陷报告**：[`ROCm/aiter#10266`](https://github.com/ROCm/aiter/pull/10266)（AMD `MI325X` 独立复测将 512K 链式误差从 `10.9%` 降至 `0.24%`）；[`Ascend/AscendNPU-IR#1503`](https://gitcode.com/Ascend/AscendNPU-IR/issues/1503)（`[32, 32]` 纯 Triton 独立最小复现）、[`#1505`](https://gitcode.com/Ascend/AscendNPU-IR/issues/1505)（`DecomposeOperation.cpp:76` 源码级定位 `dav-c220 EZ9999`）与 [`triton-lang/triton-ascend#4184`](https://github.com/triton-lang/triton-ascend/issues/4184)（32B 对齐缺陷）。

---

#### 评测原则与联系

- **评测纪律**：公开与内部基准一律坚持冷 L2 冲刷、同拓扑/同并发对照、Decode/E2E 双口径同步披露与硬件计数器复核（`0 AI_CPU`）。
- **结果交付与合作**：专注国产异构算力的整机推理结果交付、真实生产负载联合验证与算力共建，欢迎芯片原厂、智算平台、大模型团队及同行直接联系。
- 微信：`Relieved__Nostalgia` · X：[@Gprofessor516](https://x.com/Gprofessor516) · [知乎](https://zhuanlan.zhihu.com/p/2120897335303722016) · [GitCode](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
