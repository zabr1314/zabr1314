### 洪玉麟（`zabr1314`）

现居深圳，AI 系统方向创业中。主要做大模型推理优化、底层算子与编译器排障，覆盖华为昇腾、沐曦、AMD ROCm 与英伟达 GPU。

#### 工作方式（AI-Native 底层系统范式）

我并非传统手写汇编出身，正式切入国产算力与大模型底层 Infra 仅 **7 天**（`2026-12-23` 起）。以下全部跨架构真机成果与 **31 笔一线主仓合入**（含华为 Ascend 950PR / 950DT 双代真机验证合入、Meta PyTorch、智源沐曦 C550 10× 核、H200 TileFoundry 5/5），均由个人搭建并调度的 **多 AI Agent 协同编排 + 结构化硬件约束库 + 独立红队与 Cold-L2 防作弊真机闭环** 产出——用 AI 时代的工程范式，将原本大团队数月的底层排雷与新模型跨芯适配周期压缩至天级。

#### 核心实战：国产新模型 × 国产算力卡端到端推理优化

专注将最新架构开源大模型在国产算力卡（华为昇腾 910B/910C/950、沐曦 C550 等）上推进至接近硬件极限的端到端效率（底层算子融合、显存深度压缩、存量老底座免升级救活与高并发调度）。以下均为真机冷缓存（Cold-L2）防作弊复核实测：

- **存量 `8× 华为昇腾 910B3` × 腾讯 220B `Hy4.1-Flash`（不升老底座 `CANN 9.0` + `64 MiB /dev/shm`）**：同机高并发 `C=128` 端到端吞吐 **`2.96×–3.26×`**、`128K` Prefill **`3.58×`**；`128K` 常规上下文下 JSON / Math 单副本 4 卡达 `128.77 / 101.30 tok/s`，反超公开 `8×910B2` 标杆 **`+14.5% / +11.6%`**（Code 场景与 4 卡 910B2 持平），`GSM8K-12 @ 2048` `12/12` 零截断。
- **单卡 `1× 沐曦 C550 (64 GB)` × 阿里 `Qwen4-35B-A3B`（原版 BF16 需 `105 GiB` 爆单卡）**：单卡压至 **`19.99 GiB`** 稳跑（立省 50% 硬件成本），`128K` 缓存预分配仅 `22.95 GiB`；单流 **`64.58 tok/s`**（`TPOT 15.49 ms`）、`B=16` **`213.6 tok/s`**、`PPL 27.843` 无降质（`GSM8K-12 @ 256` 未截断 `8/8` 全对，4 题触长度上限）。
- **单卡 `华为昇腾 910C` × 12 月新架构模型群**：`Qwen4-35B` 双 Die 零 HCCL `B=256` 轰破 **`3,222.5 tok/s`**；`Qwen3.5-9B` 单流 `150.9` / 峰 `196.4 tok/s`（胜官方 CANN 量化 `1.89×`）；`SenseNova-Loop-9B` 公平 `ACLGraph` 胜原生 CANN **`2.33×–3.21×`**；`Inkling-2-Mini` 显存净省 `22.75 GiB` 且 PPL 更优。

> **算力边界说明**：上述全部 7 天跨芯成果均在**极度受限的社区免费碎片卡时与单机/单卡环境**下完成（尚未获得 Ascend 950 或大规模多机集群真卡权限）；当前针对 **Ascend 950（含 DeepSeek `DeepInfer` / `TileKernels` 核心核）** 与更大参数新模型的下一批优化方案均已离线就绪，仅待真机实测——欢迎掌握 Ascend 950 或多卡国产集群的芯片原厂、智算平台与大模型团队直接开放测试算力合作验真。

---

#### 开源项目

- **[`npu-truth`](https://github.com/zabr1314/npu-truth)**（`v0.1.0`，纯 Python 标准库零依赖）：面向昇腾、沐曦与 ROCm 大模型推理的诊断 CLI（`env` / `plan` / `serve-audit` / `prof` / `gauntlet`），用于 5 秒排查容器 `/dev/shm` 上限与核数差异、开机前拦截 OOM、审计 SSE 压测 `prefix_cache_hits == 0` 与失效 `no_think`，以及自动去重昇腾 `msprof` `AIV` 展开导致的通信双算（`43.93% → 28.10%`）。
- **[`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)**（`v2.0`，零 `transformers` 依赖）：华为昇腾 910C 上自研 W4A8C8 推理与投机解码引擎。双 Die 零通信并发（`DP=2, B=256, prompt=256, gen=128`）纯 Decode 吞吐 `3,222.5 tok/s`（`TPOT 79.32 ms`，占 `54%` 显存，CANN Profiler 实测 AR 利用率 `82.6%`）；单流 `DFlash2 (K=8)` 均速 `115.0 tok/s`、数学峰 `153.8 tok/s`；内置 MTP 均速 `100.7 tok/s`（`N=2048 PPL=6.6218`）。
- **[`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)**：昇腾 910C 上 Qwen3.5-9B 的 5 个自研底层核与双图 `ACLGraph` 投机解码实现（权重 `6.90 GiB`），12 题均值 `150.9 tok/s`、数学峰 `196.4 tok/s`、16K 长文 `165.3 tok/s`（较官方 CANN 量化 `1.89×`，较原生 BF16 `3.00×`）。配套开源纯标准 ModelSlim AscendV1 量化权重（[ModelScope](https://modelscope.cn/models/zabr1314/Qwen3.5-9B-W8A8-Dynamic-Ascend) / [Hugging Face](https://huggingface.co/zabr/Qwen3.5-9B-W8A8-Dynamic-Ascend)，体积 `17.98 → 11.92 GiB`，单流 `+41.6%`、`B=32` `379.5 tok/s`、`PPL 8.7173`）。
- **[`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)**（`v1.0.0`）：昇腾 910C Triton AST 静态预检器（`akf lint-triton`）、18 条编译器源码检查与 `python -I` 隔离防作弊评测套件（20 类评测作弊 `20/20` 拦截、0 误报；910C 冷 L2 ABBA 实测自主迭代净加速 `1.4407×`、`0` 误差）；配套 910B4 双流研究仓 [`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear)（跨双算子链 `75/75` 胜原生 MIX）。
- **[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)**：面向 AMD ROCm（MI308X `1,956.6 GB/s`）与沐曦 C550 的跨后端 KDA 线性注意力算子与冷缓存评测集。
- **[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)**：GPU MODE PMPP v3 公开赛 CUDA 算子源码、调试笔记与四代卡（H100 / A100 / B200 / L4）未裁剪榜单原图归档。

---

#### 上游开源贡献（`31` 笔已合入）

- **`tile-ai`（18 笔已合入）**
  - [`TileFoundry`](https://github.com/tile-ai/TileFoundry/pulls?q=author%3Azabr1314+is%3Amerged)（5 笔，`#439` / `#440` / `#445` / `#449` / `#469`）：修复 CuTe 规约误编译、CTA 共享内存 32× 越界、TMA 张量映射静默填零、`ops::copy` swizzle 组合布局偏移与 `StoragePlan.view` 运行时组合视图 lowering，均经维护者在 H200 真机复现验证后合入。
  - [`TileOPs`](https://github.com/tile-ai/TileOPs/pulls?q=author%3Azabr1314+is%3Amerged)（13 笔，`#3486`–`#3538`）：覆盖 FP8 注意力、online softmax、logsumexp 规约、采样及 NPU `msprof` 性能分析修复。
- **华为 `CANN` & `Ascend`（5 笔已合入，23 笔评审中）**
  - 已合入：[`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481)（昇腾 C++ GEMM 模板库 MoE 跨核同步前 tile 追踪竞态，经华为工程师在真实 Ascend 950PR 逐字节验证合入）、[`ops-cv#4097`](https://gitcode.com/cann/ops-cv/pull/4097)（Arch35 SIMT `col2im` 64 位索引溢出修复，经真实 Ascend 950DT + CANN 9.3.0 实测清零大张量错读并全过 45 UT / 70 ST 合入）、[`cann-local-lm#397`](https://gitcode.com/cann/cann-local-lm/pull/397)（加固 `torch_delegate` AOT runner 卸载生命周期）、[`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691)（`aclnnQuantizedBatchNorm` 混合类型校验修复）、[`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)（910B4 裸机运行与性能手册）。
  - 重点在途（CI 全绿 / 维护者检视中）：`8× 昇腾 910B3`（老版 CANN 9.0 + `64 MiB /dev/shm`）跑通 220B W4A8 MoE `Hy4.1-flash`（GSM8K `12/12` 零截断、`DP2×TP4` 128 并发稳态 `1,279.7 tok/s`）双仓方案 [`cann-recipes-infer#1615`](https://gitcode.com/cann/cann-recipes-infer/pull/1615) 与 [`cann-recipes-docs#178`](https://gitcode.com/cann/cann-recipes-docs/pull/178)；编译器与图模式修复 [`AscendNPU-IR#6538`](https://gitcode.com/Ascend/AscendNPU-IR/pull/6538)、[`torchair#4390`](https://gitcode.com/Ascend/torchair/pull/4390) / [`#4391`](https://gitcode.com/Ascend/torchair/pull/4391)、[`pytorch#52547`](https://gitcode.com/Ascend/pytorch/pull/52547)；通过新一代 Ascend 950PR 硬件 CI 的 [`triton-ascend-kernels#934`](https://gitcode.com/Ascend/triton-ascend-kernels/pull/934)（6 合 1 GDN Decode）与 [`#935`](https://gitcode.com/Ascend/triton-ascend-kernels/pull/935)（`Sinkhorn-20 mHC` `330 → 1` 核，回路提速 `14.81×`）。
- **智源 `FlagOS`（4 笔已合入）**
  - [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) / [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)：针对沐曦 C550 绕开 64KB 片上缓存溢出重写双核心注意力核，实测核心档较上游通用版提速 `10.27×`（较原生参考均 `20.22×`、峰 `42.47×`）与 `3.12×`（官方基准 `1.59× → 5.37×`）。
  - [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42) / [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)：修复生成代码循环变量命名冲突与 Qwen4 流式输出特殊 token 截断。
- **Meta `PyTorch` / 阿里通义 `QwenLM` / 字节 `verl`（4 笔已合入）**
  - [`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019) / [`#7020`](https://github.com/pytorch/torchtitan/pull/7020)：修复 RL `EngineLoopQueue` 关闭排空阶段遗漏终止消息，以及纯文本 `Qwen35StateDictAdapter.from_hf` 跳过视觉融合 QKV 键。
  - [`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76)：修复多卡 pure-inter 上下文并行边界脏数据污染（修复前 3-rank 前向误差达 `128%`、反向 `84%`、有毒槽位 `100%` NaN 传播，`33/33` 测试全绿）。
  - [`verl#9526`](https://github.com/verl-project/verl/pull/9526)：修复昇腾分布式权重引擎注册。
- **其他已获真机 / 硬件 CI 验证的在途工作**
  - [`ROCm/aiter#10266`](https://github.com/ROCm/aiter/pull/10266)：FlashKDA 分段扫描数值漂移修复，AMD 工程师在真实 `MI325X` 按 `GLM-5.3-Flash` 形状独立复测，512K 链式状态误差从 `10.9%` 降至 `0.24%`（降错 `45.4×`），24 档 Prefill 零降速（`89 passed`）。
  - [`fla#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365)：910C 线性注意力反向核实测 3D 场景提速 `52.6×–81.9×`、峰值显存降 `67%`，通过官方 A2/A5 硬件 CI。
  - [`triton-ascend#4053–#4066`](https://github.com/triton-lang/triton-ascend/pull/4053)（4 笔 C++/MLIR Lowering Pass 修复，通过 A3/950 硬件集成 CI）；[`sglang#61529`](https://github.com/sgl-project/sglang/pull/61529)（910C MoE 融合核，冷 L2 decode 均 `10.47×` 峰 `15.96×`）；[`sglang#62154`](https://github.com/sgl-project/sglang/pull/62154) + [`vllm-ascend#28827`](https://github.com/vllm-project/vllm-ascend/pull/28827) / [`#28842`](https://github.com/vllm-project/vllm-ascend/pull/28842)（`Inkling-2` 昇腾端到端适配，在线 W8A8 省显存 `22.75 GiB`）。

<details>
<summary>全部 112 笔公开上游 PR 索引（31 笔已合入 / 81 笔评审中）</summary>

- **`tile-ai`（18 笔已合入 / 7 笔评审中）**：
  - **MERGED**: [`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439), [`#440`](https://github.com/tile-ai/TileFoundry/pull/440), [`#445`](https://github.com/tile-ai/TileFoundry/pull/445), [`#449`](https://github.com/tile-ai/TileFoundry/pull/449), [`#469`](https://github.com/tile-ai/TileFoundry/pull/469), [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486), [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488), [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490), [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494), [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497), [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498), [`#3505`](https://github.com/tile-ai/TileOPs/pull/3505), [`#3512`](https://github.com/tile-ai/TileOPs/pull/3512), [`#3514`](https://github.com/tile-ai/TileOPs/pull/3514), [`#3516`](https://github.com/tile-ai/TileOPs/pull/3516), [`#3517`](https://github.com/tile-ai/TileOPs/pull/3517), [`#3519`](https://github.com/tile-ai/TileOPs/pull/3519), [`#3538`](https://github.com/tile-ai/TileOPs/pull/3538)
  - **OPEN**: [`tilelang#5428`](https://github.com/tile-ai/tilelang/pull/5428), [`#5429`](https://github.com/tile-ai/tilelang/pull/5429), [`tilelang-ascend#2111`](https://github.com/tile-ai/tilelang-ascend/pull/2111), [`#2112`](https://github.com/tile-ai/tilelang-ascend/pull/2112), [`#2114`](https://github.com/tile-ai/tilelang-ascend/pull/2114), [`tilelang-metax#166`](https://github.com/tile-ai/tilelang-metax/pull/166), [`#167`](https://github.com/tile-ai/tilelang-metax/pull/167)
- **华为 `CANN` & `Ascend`（5 笔已合入 / 23 笔评审中）**：
  - **MERGED**: [`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481), [`ops-cv#4097`](https://gitcode.com/cann/ops-cv/pull/4097), [`cann-local-lm#397`](https://gitcode.com/cann/cann-local-lm/pull/397), [`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691), [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)
  - **OPEN**: [`AscendNPU-IR#6538`](https://gitcode.com/Ascend/AscendNPU-IR/pull/6538), [`triton-ascend-kernels#934`](https://gitcode.com/Ascend/triton-ascend-kernels/pull/934), [`#935`](https://gitcode.com/Ascend/triton-ascend-kernels/pull/935), [`pytorch#52547`](https://gitcode.com/Ascend/pytorch/pull/52547), [`torchair#4390`](https://gitcode.com/Ascend/torchair/pull/4390), [`#4391`](https://gitcode.com/Ascend/torchair/pull/4391), [`msprobe#1349`](https://gitcode.com/Ascend/msprobe/pull/1349), [`ops-nn#21626`](https://gitcode.com/cann/ops-nn/pull/21626), [`#21728`](https://gitcode.com/cann/ops-nn/pull/21728), [`#21739`](https://gitcode.com/cann/ops-nn/pull/21739), [`ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573), [`#20649`](https://gitcode.com/cann/ops-transformer/pull/20649), [`#20678`](https://gitcode.com/cann/ops-transformer/pull/20678), [`#20684`](https://gitcode.com/cann/ops-transformer/pull/20684), [`ge#7202`](https://gitcode.com/cann/ge/pull/7202), [`atb#2588`](https://gitcode.com/cann/ascend-transformer-boost/pull/2588), [`cann-bench#738`](https://gitcode.com/cann/cann-bench/pull/738), [`cannbot-skills#2268`](https://gitcode.com/cann/cannbot-skills/pull/2268), [`cannbot#756`](https://gitcode.com/cann/cannbot/pull/756), [`cannbot-knowledge#423`](https://gitcode.com/cann/cannbot-knowledge/pull/423), [`cann-recipes-train#495`](https://gitcode.com/cann/cann-recipes-train/pull/495), [`cann-recipes-infer#1615`](https://gitcode.com/cann/cann-recipes-infer/pull/1615), [`cann-recipes-docs#178`](https://gitcode.com/cann/cann-recipes-docs/pull/178)
- **智源 `FlagOS`（4 笔已合入 / 11 笔评审中）**：
  - **MERGED**: [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514), [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515), [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42), [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)
  - **OPEN**: [`FlagMega#54`](https://github.com/flagos-ai/FlagMega/pull/54), [`FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946), [`#12968`](https://github.com/flagos-ai/FlagGems/pull/12968), [`#12991`](https://github.com/flagos-ai/FlagGems/pull/12991), [`#13009`](https://github.com/flagos-ai/FlagGems/pull/13009), [`#13028`](https://github.com/flagos-ai/FlagGems/pull/13028), [`FlagTree#2126`](https://github.com/flagos-ai/FlagTree/pull/2126), [`#2127`](https://github.com/flagos-ai/FlagTree/pull/2127), [`FlagScale#1387`](https://github.com/flagos-ai/FlagScale/pull/1387), [`#1388`](https://github.com/flagos-ai/FlagScale/pull/1388), [`FlagCX#805`](https://github.com/flagos-ai/FlagCX/pull/805)
- **Meta `PyTorch` / 阿里通义 `QwenLM` / 字节 `verl`（4 笔已合入）**：
  - **MERGED**: [`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019), [`#7020`](https://github.com/pytorch/torchtitan/pull/7020), [`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76), [`verl#9526`](https://github.com/verl-project/verl/pull/9526)
- **Triton、FLA 与 AMD ROCm（8 笔评审中）**：
  - [`triton-ascend#4053`](https://github.com/triton-lang/triton-ascend/pull/4053), [`#4057`](https://github.com/triton-lang/triton-ascend/pull/4057), [`#4059`](https://github.com/triton-lang/triton-ascend/pull/4059), [`#4066`](https://github.com/triton-lang/triton-ascend/pull/4066), [`fla#2311`](https://github.com/fla-org/flash-linear-attention/pull/2311), [`#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365), [`ROCm/aiter#10264`](https://github.com/ROCm/aiter/pull/10264), [`#10266`](https://github.com/ROCm/aiter/pull/10266)
- **推理与系统基础设施（30 笔评审中）**：
  - [`sglang#61170`](https://github.com/sgl-project/sglang/pull/61170), [`#61529`](https://github.com/sgl-project/sglang/pull/61529), [`#61594`](https://github.com/sgl-project/sglang/pull/61594), [`#62154`](https://github.com/sgl-project/sglang/pull/62154), [`sgl-kernel-npu#1304`](https://github.com/sgl-project/sgl-kernel-npu/pull/1304), [`#1308`](https://github.com/sgl-project/sgl-kernel-npu/pull/1308), [`#1320`](https://github.com/sgl-project/sgl-kernel-npu/pull/1320), [`#1334`](https://github.com/sgl-project/sgl-kernel-npu/pull/1334), [`#1338`](https://github.com/sgl-project/sgl-kernel-npu/pull/1338), [`#1350`](https://github.com/sgl-project/sgl-kernel-npu/pull/1350), [`SpecForge#1445`](https://github.com/sgl-project/SpecForge/pull/1445), [`#1446`](https://github.com/sgl-project/SpecForge/pull/1446), [`vllm#77685`](https://github.com/vllm-project/vllm/pull/77685), [`#77686`](https://github.com/vllm-project/vllm/pull/77686), [`vllm-ascend#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982), [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983), [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168), [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215), [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226), [`#28332`](https://github.com/vllm-project/vllm-ascend/pull/28332), [`#28813`](https://github.com/vllm-project/vllm-ascend/pull/28813), [`#28827`](https://github.com/vllm-project/vllm-ascend/pull/28827), [`#28842`](https://github.com/vllm-project/vllm-ascend/pull/28842), [`vLLM-metax#407`](https://github.com/MetaX-MACA/vLLM-metax/pull/407), [`#408`](https://github.com/MetaX-MACA/vLLM-metax/pull/408), [`#413`](https://github.com/MetaX-MACA/vLLM-metax/pull/413), [`DeepEP#875`](https://github.com/deepseek-ai/DeepEP/pull/875), [`DeepJIT#67`](https://github.com/deepseek-ai/DeepJIT/pull/67), [`3FS#554`](https://github.com/deepseek-ai/3FS/pull/554), [`Mooncake#6912`](https://github.com/kvcache-ai/Mooncake/pull/6912)
- **预训练实验（2 笔评审中）**：
  - [`modded-nanogpt#425`](https://github.com/KellerJordan/modded-nanogpt/pull/425), [`#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)

</details>

---

#### 竞赛与预训练实验

- **GPU MODE PMPP v3 全球公开赛**：横跨英伟达 H100 / A100 / B200 / L4 四代 GPU，8 道底层 CUDA 算子题公私集 `32/32` 全通过、峰值 `16/32` 榜首（含 H100 `conv2d_v3` 与 A100 `histogram_v3`），原始榜单截图与源码归档于 [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)。
- **华为昇腾 S10 算子挑战赛**：5/5 题 Ascend C 算子全部通过 50/50 隐藏测例，总分 `392+`（全国前 40）。
- **预训练优化器研究（[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)）**：基于 128 组 A100 实验，提出 3 行 `PreSNR` 与常数显存零 `eigh` `EMA-VocabMuon`，1.334B MoE PPL 降 `5.15`、400M Dense 降 `6.45`，`F.grouped_mm` 提速 `1.94×–2.82×`。
- **开源预训练竞速（[`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)）**：Track 3 上 16 组 H100 随机种子跑出 `2,275` 步达标（`val_ema = 3.2789 < 3.28`，`p = 0.00374`，较基线少 `415` 步）。

---

#### 想法与开放方向

- **长期探索**：此前在 AI 原生公司一线实践过人与 AI 协作的应用形态，现在把多 Agent 协作与真机防作弊验证打进底层系统工程——希望让 AI 真正参与优化和构建下一代计算基础设施（AI-for-Systems），探索更自主的 AI 工程形态。
- **现实问题**：补齐国产算力生态在前沿新架构适配、底层算子与诊断工具链上的断层，让国产模型与新架构在非 CUDA 硬件上也能稳定跑出接近硬件极限的真实效率。
- **开放合作**：不设固定形式——无论是基础模型与系统核心团队的深度研发机会、AI-for-Systems / 真硅片评测与国产卡推理加速落地交付，还是测试算力共建、同频伙伴联合共创与创业探索，只要事情扎实、方向同频，都欢迎直接邮件或微信交流。

---

#### 笔记与联系

- 邮箱：`yulin@yuyuanaigc.com` · 微信：`Relieved__Nostalgia` · X：[@Gprofessor516](https://x.com/Gprofessor516)
- 技术笔记：[知乎](https://zhuanlan.zhihu.com/p/2120897335303722016) · [华为昇腾社区（Qwen4-35B）](https://www.hiascend.com/developer/blog/details/02241233825475487248) · [华为昇腾社区（Qwen3.5-9B 量化）](https://www.hiascend.com/developer/blog/details/02242233900818075277) · [稀土掘金](https://juejin.cn/post/7723180993548779556) · [GitCode](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
