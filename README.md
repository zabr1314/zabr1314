### 洪玉麟（`zabr1314`）

现居深圳，AI 系统方向创业中。主要做大模型推理与训练优化、底层算子与编译器排障，覆盖华为昇腾、沐曦、AMD ROCm 与英伟达 GPU。

#### 工作方式（AI-Native 底层系统范式）

我并非传统手写汇编出身，自 `2026-12-23` 正式切入国产算力与大模型底层 Infra。以下跨架构真机成果、开源模型/数据与 **33 笔一线主仓合入**（含 DeepSeek `3FS`、Meta `PyTorch`、华为 `Ascend 950PR / 950DT` 双代真机验证合入、智源沐曦 `C550` 10× 核、`TileFoundry` H200 5/5、`FLA` 52× 核），均由个人搭建并调度的 **多 AI Agent 协同编排 + 结构化硬件约束库 + 独立红队与 Cold-L2 防作弊真机闭环** 产出——用 AI 时代的工程范式，将底层排雷、裸金属算子编写与跨芯适配周期压缩至天级。

#### 核心实战：国产新模型 × 国产算力卡端到端优化

以下均为真机冷缓存（`384 MiB` Cold-L2）与硬件计数器（`msprof`）复核实测：

- **单卡 `1× 华为昇腾 910C (60.86 GiB)` × `Qwen4-35B-A3B` 1M（`1,048,576` token）长上下文实测**：`19/19` 官方权重 + `2/2` DFlash2 逐位 SHA-256 锁死；1M 三独立深度（10% / 50% / 90%）`3/3` 精确捞针、`30/30` 层 QSA Top-512 满分命中（6 层在 26 万块里排 `#0`）、HBM `0.0000 GiB` 零漂移、`msprof` `11,960` 次算子 **`0 AI_CPU`**；主测英文无损纯 AR `16K 56.82 / 100K 49.66 / 1M 40.61 tok/s`（`M4.1-MoE` 整模实测 `16K +21.2%` / `1M +16.3%`；仅 `100K code` DFlash2 达 `114.72 tok/s` `96/96` 逐位无损）。独立单层裸金属 `M4-Indexer v3.0` 微基准（`s_q=2048, k=512`，真冷 L2，`0 AI_CPU`，尚未接入 1M 端到端）：512K bf16 `11.255 ms/L`（较 PyTorch/CANN `aclnnMatmul+aclnnSort` 组合 `107.2×`、较自研 Triton `7.72×`），1M `19.158 ms/L`。
- **单卡 `1× 华为昇腾 910C` 裸金属预训练优化器（[`PolarNPU-Ascend`](https://github.com/zabr1314/PolarNPU-Ascend)，MIT 开源）**：片上融合 `PreSNR + Nesterov + NS_5 + WD` 与 `480`-slice 满波 3D MoE 打包，将 `1.334B/64E` 单步 `~12,130` 次 Eager ACL 核压至 `9` 次 `MIX_AIC` Cube 发射，`35/35` 采集组 `740,349` 算子行 **`0 AI_CPU`**；`400m_dense` `MuonClip` 达 **`140.2 TF/s`**（`DualPolar F_2x` `127.7 TF/s`，较未融合快 `3.19×`）；真实 `FineWeb10B` 6/6 预训练（`150m_moe`, `seed=42`, `500` 步）`DualPolar F_2x` `10/10` 检查点第一（`val_loss 4.9082`），达标墙钟快于 `AdamW` **`3.638×`**、快于未融合/融合 `MuonClip (1.0x)` **`1.281× / 1.250×`**，优化器状态显存直省 `-32.9%`（`1b_moe` 省 `-45.9%`）；已提交上游 RFC [`Ascend/MindSpeed#447`](https://gitcode.com/Ascend/MindSpeed/issues/447)。
- **存量 `8× 华为昇腾 910B3` × 腾讯 220B `Hy4.1-Flash`（免升级 `CANN 9.0` + `64 MiB /dev/shm`）**：同机 `C=128` 端到端吞吐 **`2.96×–3.26×`**、`128K` Prefill **`3.58×`**；`128K` 常规上下文下 JSON / Math 单副本 4 卡达 `128.77 / 101.30 tok/s`，反超公开 `8×910B2` 标杆 **`+14.5% / +11.6%`**（Code 与 4 卡 910B2 持平），数学推理实测零截断。
- **单卡 `1× 沐曦 C550 (64 GB)` × 阿里 `Qwen4-35B-A3B`（原版 BF16 需 `105 GiB` 爆单卡）**：单卡压至 **`19.80–19.99 GiB`** 稳跑（立省 50% 硬件成本），单流 `64.58 tok/s`（代码 `MTP-K3` `95.92 tok/s` `128/128` 比特一致）、真异构并发 `B=16` CUDAGraph Decode `480.83` / E2E `285.31 tok/s`、`128K` Prefill `680.2 tok/s`（`25.93 GiB` 重复文本系统压测）。

> **算力边界说明**：上述全部跨芯成果均在**极度受限的社区免费碎片卡时与单机/单卡环境**下完成（尚未获得 Ascend 950 或大规模多机集群真卡权限）；欢迎掌握 Ascend 950 或多卡国产集群的芯片原厂、智算平台与大模型团队直接开放测试算力合作验真。

---

#### 开源项目、模型与数据集

- **[`PolarNPU-Ascend`](https://github.com/zabr1314/PolarNPU-Ascend)**（MIT）：华为昇腾 `910B / 910C` 裸金属 Ascend C `BF16` Cube + `40-AIV` 融合优化器后端（`DualPolarMuon` / `MuonClip`，`0 eigh/svd`，`0 AI_CPU`），附 1 分钟无卡 CPU 离线复现套件与完整 910C JSON 原始收据（配套 [HF 数据集 `zabr/PolarNPU-Ascend-910C-Benchmarks`](https://huggingface.co/datasets/zabr/PolarNPU-Ascend-910C-Benchmarks) 及上游算法仓 [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)）。
- **开源昇腾量化模型 `Qwen3.5-9B-W8A8-Dynamic-Ascend`**（[Hugging Face（52+ 下载）](https://huggingface.co/zabr/Qwen3.5-9B-W8A8-Dynamic-Ascend) / [魔搭 ModelScope](https://modelscope.cn/models/zabr1314/Qwen3.5-9B-W8A8-Dynamic-Ascend)）：100% 纯标准 ModelSlim `AscendV1` 量化权重（176 核心层 GDN 保护，零 Hook，完整保留视觉塔与 MTP），体积 `17.98 → 11.92 GiB`，单流 `+41.6%`、`B=32` `379.5 tok/s`、`PPL 8.7173`；配套 910C 双图投机仓 [`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)（12 题均速 `150.9` / 峰 `196.4 tok/s`，胜官方 CANN 量化 `1.89×`）。
- **[`npu-truth`](https://github.com/zabr1314/npu-truth)**（`v0.1.0`，纯 Python 标准库零依赖）：面向昇腾、沐曦与 ROCm 大模型推理的 5 秒诊断 CLI（`env` / `plan` / `serve-audit` / `prof` / `gauntlet`），拦截容器 `/dev/shm`、OOM、前缀缓存注水、失效 `no_think` 与 `msprof` `AIV` 通信双算（`43.93% → 28.10%`）。
- **[`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)**（`v2.0`，零 `transformers` 依赖）：华为昇腾 910C W4A8C8 推理与投机解码引擎，双 Die 零通信 `DP=2, B=256` 纯 Decode `3,222.5 tok/s`（`TPOT 79.32 ms`），单流 `DFlash2` 均速 `115.0` / 峰 `153.8 tok/s`。
- **[`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)**（`v1.0.0`）：昇腾 910C Triton AST 静态预检器（`akf lint-triton`）与 `python -I` 隔离防作弊评测套件（20/20 拦截作弊、0 误报）；配套 910B4 双流研究仓 [`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear)。
- **[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)** & **[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)**：跨 AMD ROCm（`MI308X 1,179.9 GB/s`，`rocprofv3` 严格审计）/ 沐曦 C550 的 KDA 线性注意力评测集，以及 GPU MODE PMPP v3 四代卡（H100/A100/B200/L4）CUDA 算子归档。

---

#### 上游开源贡献（`33` 笔已合入）

- **`tile-ai`（18 笔已合入）**
  - [`TileFoundry`](https://github.com/tile-ai/TileFoundry/pulls?q=author%3Azabr1314+is%3Amerged)（5 笔，`#439` / `#440` / `#445` / `#449` / `#469`）：修复 CuTe 规约误编译、CTA 共享内存 32× 越界、TMA 静默填零、`ops::copy` swizzle 偏移与 `StoragePlan.view` lowering，均经维护者在 H200 真机复验合入。
  - [`TileOPs`](https://github.com/tile-ai/TileOPs/pulls?q=author%3Azabr1314+is%3Amerged)（13 笔，`#3486`–`#3538`）：覆盖 FP8 注意力、online softmax、logsumexp、采样及 NPU `msprof` 修复。
- **华为 `CANN` & `Ascend`（5 笔已合入，重点 RFC 与多笔 CI 全绿在途）**
  - 已合入：[`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481)（真实 Ascend 950PR 逐字节验通）、[`ops-cv#4097`](https://gitcode.com/cann/ops-cv/pull/4097)（真实 Ascend 950DT + CANN 9.3.0 实测 45 UT / 70 ST 全过）、[`cann-local-lm#397`](https://gitcode.com/cann/cann-local-lm/pull/397)、[`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691)、[`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)。
  - 重点 RFC 与在途：[`Ascend/MindSpeed#447`](https://gitcode.com/Ascend/MindSpeed/issues/447)（昇腾 910B/910C 融合 Muon / DualPolarMuon 后端 RFC）、`Hy4.1-flash` `8×910B3` 双仓 [`cann-recipes-infer#1615`](https://gitcode.com/cann/cann-recipes-infer/pull/1615) & [`cann-recipes-docs#178`](https://gitcode.com/cann/cann-recipes-docs/pull/178)、[`torchair#4390`](https://gitcode.com/Ascend/torchair/pull/4390) / [`#4391`](https://gitcode.com/Ascend/torchair/pull/4391)、[`triton-ascend-kernels#934`](https://gitcode.com/Ascend/triton-ascend-kernels/pull/934) / [`#935`](https://gitcode.com/Ascend/triton-ascend-kernels/pull/935)（950PR 硬件 CI 全绿）与 4 支昇腾编译器 P0 缺陷修复。
- **智源 `FlagOS`（4 笔已合入）**
  - [`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) / [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)（沐曦 C550 双核心注意力核提速 `10.27×` 与 `3.12×`）；[`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42) / [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)；在途 [`FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946)（910C 实测 `2.50×` 几何均值）。
- **`DeepSeek` / Meta `PyTorch` / `FLA` / 阿里通义 `QwenLM` / 字节 `verl`（6 笔已合入）**
  - [`deepseek-ai/3FS#554`](https://github.com/deepseek-ai/3FS/pull/554)（由 `@SF-Zhou` 审核合入 `vnext`）。
  - [`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019) / [`#7020`](https://github.com/pytorch/torchtitan/pull/7020)（RL 队列关闭排空与纯文本 Qwen3.5 权重适配修复）。
  - [`fla-org/flash-linear-attention#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365)（910C 线性注意力反向核实测提速 `52.6×–81.9×`、峰值显存降 `67%`，A2/A5 硬件 CI 全绿合入）。
  - [`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76)（多卡上下文并行边界脏数据修复，`33/33` 全绿）与 [`verl#9526`](https://github.com/verl-project/verl/pull/9526)（昇腾分布式权重引擎注册修复）。
- **其他已获真机验证 / 双批准的重点在途工作**
  - [`ROCm/aiter#10266`](https://github.com/ROCm/aiter/pull/10266)（AMD 工程师在真实 `MI325X` 独立复测降错 `45.4×`、`89 passed`）；[`Mooncake#7070`](https://github.com/kvcache-ai/Mooncake/pull/7070)（`13/13` 重载 CI 全绿双批准）；[`verl#9743`](https://github.com/verl-project/verl/pull/9743) + [`vllm-ascend#29683`](https://github.com/vllm-project/vllm-ascend/issues/29683) / [`#29684`](https://github.com/vllm-project/vllm-ascend/pull/29684)（昇腾 GRPO 长尾投机与路由后置低批量 MoE 钩子）。

<details>
<summary>全部 33 笔已合入主线 PR 快速索引</summary>

- **`tile-ai`（18）**：[`TileFoundry#439`](https://github.com/tile-ai/TileFoundry/pull/439), [`#440`](https://github.com/tile-ai/TileFoundry/pull/440), [`#445`](https://github.com/tile-ai/TileFoundry/pull/445), [`#449`](https://github.com/tile-ai/TileFoundry/pull/449), [`#469`](https://github.com/tile-ai/TileFoundry/pull/469), [`TileOPs#3486`](https://github.com/tile-ai/TileOPs/pull/3486), [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488), [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490), [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494), [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497), [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498), [`#3505`](https://github.com/tile-ai/TileOPs/pull/3505), [`#3512`](https://github.com/tile-ai/TileOPs/pull/3512), [`#3514`](https://github.com/tile-ai/TileOPs/pull/3514), [`#3516`](https://github.com/tile-ai/TileOPs/pull/3516), [`#3517`](https://github.com/tile-ai/TileOPs/pull/3517), [`#3519`](https://github.com/tile-ai/TileOPs/pull/3519), [`#3538`](https://github.com/tile-ai/TileOPs/pull/3538)
- **华为 `CANN`（5）**：[`catlass#2481`](https://gitcode.com/cann/catlass/pull/2481), [`ops-cv#4097`](https://gitcode.com/cann/ops-cv/pull/4097), [`cann-local-lm#397`](https://gitcode.com/cann/cann-local-lm/pull/397), [`ops-nn#21691`](https://gitcode.com/cann/ops-nn/pull/21691), [`cannbot-knowledge#420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)
- **智源 `FlagOS`（4）**：[`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514), [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515), [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42), [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)
- **`DeepSeek` / `PyTorch` / `FLA` / `QwenLM` / `verl`（6）**：[`deepseek-ai/3FS#554`](https://github.com/deepseek-ai/3FS/pull/554), [`pytorch/torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019), [`#7020`](https://github.com/pytorch/torchtitan/pull/7020), [`fla#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365), [`QwenLM/FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76), [`verl#9526`](https://github.com/verl-project/verl/pull/9526)

</details>

---

#### 竞赛与预训练实验

- **GPU MODE PMPP v3 全球公开赛**：横跨英伟达 H100 / A100 / B200 / L4 四代 GPU，8 道底层 CUDA 算子题公私集 `32/32` 全通过、峰值 `16/32` 榜首（含 H100 `conv2d_v3` 与 A100 `histogram_v3`），归档于 [`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)。
- **华为昇腾 S10 算子挑战赛**：**`400+` 分（5/5 题全过隐藏测例、全 5 题百强、4 题前 45）**。
- **预训练优化器研究（[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) & [`PolarNPU-Ascend`](https://github.com/zabr1314/PolarNPU-Ascend)）**：128 组 A100 实验提出 3 行 `PreSNR` 与零 `eigh` `EMA-VocabMuon`（1.334B MoE PPL 降 `5.15`、400M Dense 降 `6.45`），并完成华为昇腾 910C 裸金属 Ascend C Cube 后端与 `FineWeb10B` 实测闭环。
- **开源预训练竞速（[`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)）**：Track 3 上 16 组 H100 随机种子跑出 `2,275` 步达标（`val_ema = 3.2789 < 3.28`，`p = 0.00374`，较基线少 `415` 步）。

---

#### 想法与开放方向

- **长期探索**：将多 Agent 协作与真机冷缓存防作弊验证打进底层系统工程（AI-for-Systems），探索下一代软硬协同计算基础设施的工程范式。
- **现实问题**：补齐国产算力生态在前沿新架构适配、底层算子、预训练优化器与诊断工具链上的断层。
- **开放合作**：不设固定形式——无论是基础模型与系统核心团队的深度合作、国产卡推理/训练加速落地，还是测试算力共建与同频伙伴共创，欢迎直接邮件或微信交流。

---

#### 主页、笔记与联系

- 邮箱：`yulin@yuyuanaigc.com` · 微信：`Relieved__Nostalgia` · X：[@Gprofessor516](https://x.com/Gprofessor516)
- 模型与社区：[Hugging Face (`zabr`)](https://huggingface.co/zabr) · [魔搭 ModelScope (`zabr1314`)](https://modelscope.cn/profile/zabr1314) · [GitCode](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
- 近期技术长文：[1×910C 1M 实测（X）](https://x.com/Gprofessor516/status/2138832456690401563) · [PolarNPU-Ascend（X）](https://x.com/Gprofessor516/status/2138843245136556083) · [掘金（1M / PolarNPU）](https://juejin.cn/spost/7725336615183286307) · [CSDN](https://blog.csdn.net/zabr1314/article/details/173373510) · [昇腾社区（npu-truth）](https://www.hiascend.com/developer/blog/details/02242234159069892420) · [昇腾社区（PolarNPU）](https://www.hiascend.com/developer/blog/details/02240234160199341428) · [昇腾社区（Qwen3.5-9B 量化）](https://www.hiascend.com/developer/blog/details/02242233900818075277) · [知乎](https://zhuanlan.zhihu.com/p/2120897335303722016)
