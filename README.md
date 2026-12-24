<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI 时代探索者 · 多 Agent 协作调度实践者 · 从零切入硬核底层
*Explorer in the AI era — understanding how AI thinks and orchestrating multi-agent teams against real silicon and objective benchmarks.*

<p>
  <a href="https://github.com/zabr1314/ascend-kernel-forge"><img src="https://img.shields.io/badge/KernelForge%20v0.3-Ascend%20%2B%20NVIDIA%20%2B%20MetaX-CF0A2C?style=for-the-badge&logo=huawei&logoColor=white" alt="KernelForge v0.3" /></a>
  <a href="https://github.com/zabr1314/DualPolarMuon"><img src="https://img.shields.io/badge/DualPolarMuon-1.334B%20MoE%20%E2%88%925.15%20PPL-7C3AED?style=for-the-badge&logo=pytorch&logoColor=white" alt="DualPolarMuon" /></a>
  <a href="https://github.com/KellerJordan/modded-nanogpt/pull/429"><img src="https://img.shields.io/badge/Track%203%20PR%20%23429-2%2C275%20steps%20(n%3D16)-EA580C?style=for-the-badge&logo=github&logoColor=white" alt="Track 3 PR #429" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-Peak%2016%2F32%20%231%20(H100%20Conv2D%20%231)-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE Peak 16/32 #1" /></a>
  <a href="https://github.com/zabr1314/ascend-kernel-forge"><img src="https://img.shields.io/badge/CANN%20%2B%20FlagGems%20%2B%20vLLM%20%2B%20SGLang-10%20Open%20PRs-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="10 Open PRs across 5 Ecosystems" /></a>
</p>
<p>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://zhuanlan.zhihu.com/p/2119447427690280279"><img src="https://img.shields.io/badge/Zhihu-910B4%20Deep%20Dive-0066FF?style=for-the-badge&logo=zhihu&logoColor=white" alt="Zhihu" /></a>
  <a href="https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge"><img src="https://img.shields.io/badge/GitCode-%E5%9B%BD%E5%86%85%E5%85%8D%E5%A2%99%E9%95%9C%E5%83%8F-E11D48?style=for-the-badge" alt="GitCode Mirror" /></a>
  <img src="https://img.shields.io/badge/WeChat-13266072694-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat" />
  <img src="https://img.shields.io/badge/Discord-zabr__-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
</p>

</div>

---

### 💡 我在做什么，以及为什么从零开始

我并不是传统科班出身的底层手写工程师，我真正擅长的，是**深度理解 AI、真正会用 AI**——今天的 AI 已经极其强大，但依然离不开真正懂它的人来引领、拆解与发挥。我做的事，就是**把多个 Agent 编排调度成一支有分工、会交叉核验、直连真实硬件持续迭代的协作军团，探索并践行真正意义上的「AI 原生团队 / 公司」范式**。

在外部算力约束持续收紧的当下，我真心希望能为中国 AI 生态的长期突围添几块扎实的砖：从最底层的**国产算力与芯片生态优化**切入，向上延伸到**大语言模型预训练效率与架构创新**，并持续思考和探索 **AI 应用与下一代人机协作形态**。

与其停留在空谈和口号，我选择直接把多 Agent 协作放到 **100% 客观、只认真实硅片与验证集指标** 的硬核战场里去检验，用可一键复现的代码和实卡日志说话：
1. **国产算力底层与跨芯片推理生态**（华为昇腾 910B4 / Ascend 950 `arch35` + 沐曦 MetaX C550 64GB、`AscendKernelForge`、横跨 `CANN (catlass + ops-transformer)` + `FlagGems` + `FlagGems-sglang` + `vllm-ascend` + `SGLang` 共 10 个上游 PR）；
2. **大模型预训练优化器与架构创新**（`DualPolarMuon` 128 场 A100 论文与开源仓、`modded-nanogpt` Track 3 冲榜）；
3. **NVIDIA 硅片算子极限**（零手写 CUDA 拿下 GPU MODE 峰值 16/32 全球 `#1`、H100 `conv2d_v3` `#1`、L4 `8/8` 全部前二、零真机盲打 B200 峰值 `#3`）。

#### 🎯 开放协作与资源对接（Open to Collaborate）
我的长板是用深度 AI 理解与多 Agent 协作调度做极速 0→1 突破；为了让这套范式真正落地到国产算力与大模型一线，非常欢迎以下 4 类伙伴交流合作：
- **下一代国产真机测试算力**：昇腾 910C / 950（`arch35`）、多卡超节点，或其他国产 GPU（海光 / 沐曦 / 寒武纪 / 摩尔线程等）远程测试环境 —— 同步反哺公开基准、上游开源 PR 与底层算子提速；
- **一线生产级性能瓶颈（POC 共建）**：大模型厂商、智算中心或推理云团队线上真实卡脖子的 W8A8 / FP8 / MoE / 线性注意力热路径；
- **强互补的底层工程与产业伙伴**：有芯片原厂编译器、AI Infra 大集群稳定性或 B 端交付经验、且认同「以人引领多 Agent 协作、打造 AI 原生团队/公司加速国产算力软件栈演进」的工程师 / 潜在联创；
- **开源社区与硬科技早期生态**：`vllm-ascend` / `SGLang` / `CANN SIG` / `FlagGems` 异步深度共建，以及关注 AI Infra 的早期孵化器与同行交流。

---

### 🔥 主线一（国产算力前线）：华为昇腾 910B4 / Ascend 950 自动算子演进与上游贡献

> **全部基于真实华为昇腾 910B4 硅片（CANN 9.2.1 / PyTorch 2.9.0 / `torch_npu` 2.9.0 / `triton-ascend` 3.6.0 / `NPUGraph` P50）硬校验，同步对比预分配输出 `aclnnOut`、生产级 `FRACTAL_NZ` 基线 `aclnnNZ` 及华为官方融合算子，零作弊、全量原始日志公开可复现（提供 [GitCode 国内免墙镜像](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)）：**

1. **[`KernelForge v0.3` (`ascend-kernel-forge`)](https://github.com/zabr1314/ascend-kernel-forge)** — **内网离线（`airgap_strict=True`）、防作弊、多后端插件化 AI-for-Systems 算子与训练进化引擎**（`akf` CLI，统一覆盖 `ascend` 910B4/950 + `nvidia` + `ml_training` 实跑 8 种子统计检验，支持笔记本一键 `akf evolve --plugin ml_training --offline-demo` 零 Mock 复现），已在昇腾 910B4 跑通 **4 条生产级 Transformer 算子链**：
   - **Warhead #4（完整 W8A8 Transformer MLP Block）**：AI 硬件在环演进的 1-Pass UB `gamma` 预载 `aiv_add_rmsnorm_dynamic_quant` 单算子 **15/17 胜 + 1 平华为官方融合 `torch_npu.npu_add_rms_norm_dynamic_quant`**（最高 **`1.17×`**，覆盖 DeepSeek-V3 `K=7168` `1.12×` 与 Llama-3 70B `K=8192` `1.11×`）；完整端到端 W8A8 MLP Block 对比官方全融合基线 `StockFusMLP` **L2-Hot 13/15 胜（最高 `1.15×` / `+12.7%`）**、**L2-Cold >320 MB 11/15 胜（`4096×4096` 5/5 全胜最高 `1.11×`）**。
   - **Warhead #3（生产 W8A8 `SwiGLU + Dynamic INT8 Quant + FRACTAL_NZ npu_quant_matmul`）**：Bit-Exact `q_diff=0`，单算子打赢官方 2-op `aclnn` **15/16（`1.29×–2.01×`）**；端到端直连华为 `FRACTAL_NZ` INT8 `npu_quant_matmul` 实现 **20/20 全胜**（L2-Hot 最高 **`1.31×` / `+24.0%`**，L2-Cold >320 MB 最高 **`1.22×` / `+17.8%`**）。
   - **Warhead #2（FP16 `SwiGLU + DownProj` 3 代真机自动演进 `Gen 0 → Gen 2`）**：单算子 2D Ping-Pong `SwiGLU` 打赢 `torch_npu.npu_swiglu` **10/10（`1.15×–1.51×`）**；端到端 L2-Hot **18/18 全胜** `aclnnOut`（最高 **`1.44×`**）与 `aclnnNZ`（最高 **`1.37×`**）；L2-Cold **16/18 胜 `aclnnOut`**（`K=4096/5120` 12/12 全胜，最高 **`1.13×`**）。
   - **Warhead #1（[`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear) V6）**：纯 ND FP16 权重不重排，**L2-Cold（>320 MB）18/18 全胜 `aclnnOut`（最高 `1.10×`）与 `FRACTAL_NZ aclnnNZ`（最高 `1.09×`）**，纯 PDL 跨核重叠净收益 `+1.7%` 至 `+10.3%`。
2. **揭示 910B4 跨核调度架构分水岭（[`vllm-ascend` RFC `#27200`](https://github.com/vllm-project/vllm-ascend/issues/27200#issuecomment-8018385987) · [知乎深度拆解](https://zhuanlan.zhihu.com/p/2119447427690280279) · [昇腾社区连载](https://www.hiascend.com/developer/blog/details/02240233475852095131)）**：
   - 跨 `RMSNorm+Linear`（`39/39`）与 `SwiGLU+DownProj`（`36/36`），零 Epoch 双流 PDL 在 **75 / 75 组形状** 上端到端完胜单算子原生 FFTS+ `MIX_AIC_1_2`（`CrossCoreSetFlag<0x2>`），并用异构空核探针定位根因：`MIX` 虽在核内更快（`0.28–0.30 µs` 交接），但固定背负 `+4.60–7.53 µs` FFTS+ 发射税。
3. **横跨华为 CANN + 智源 FlagGems / FlagGems-sglang（沐曦 C550）+ SGLang + vLLM-Ascend 的 10 个上游开源 PR** *(均严格按实测/CI 边界公开，当前 Open 待 Review/Merge)*：
   - **[`cann/catlass#2481`](https://gitcode.com/cann/catlass/pull/2481)**（**华为 CANN 官方本部 · `ci-pipeline-passed` 全绿待审**）：修复 Ascend 950 MoE `GroupedMxMatmulFinalizeRoutingTla` 跨核同步死锁（[`#1610`](https://gitcode.com/cann/catlass/issues/1610)），已进入 Committer `/lgtm` + `/approve` 审阅阶段；
   - **[`cann/ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573)**（**华为 CANN 官方本部 · `ci-pipeline-passed` 47 项全绿待审**）：修复 `#10316`，涵盖 `arch22`/`arch35`/`arch92` 共 9 份 Host Tiling 修复与负向单元测试（`api-check-pass` + `cann-cla/yes`）；
   - **[`flagos-ai/FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514)**（**沐曦 MetaX C550 64GB 实卡首枪**）：21/21 测试全绿、修复 `D=256` 共享内存溢出崩溃，官方 comprehensive 7 题几何平均 **`20.22×`**、ABBA **`10.27×`**；
   - **[`flagos-ai/FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946)**（**智源全栈国产算力库**）：Ascend `vector_norm` 优化，910B4 实卡 **150/150 正确性全过 + 22/22 全形状零回退提速 `1.04×–4.12×`**（3D `(200,40999,3)` `3.03×` 且反超原生 `torch_npu` `1.61×`）；
   - **[`sgl-project/sglang#61170`](https://github.com/sgl-project/sglang/pull/61170)**（**SGLang NPU 后端**）：KDA Prefill Q/K 零拷贝 `l2norm_fwd` 融合优化，实卡 **7/7 全胜，最高 `2.00×`**；
   - **[`vllm-project/vllm-ascend#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900)**：4 算子 Softplus 数值稳定性与 `D=256/512` UB 溢出修复（**已获维护者 `@Hao-Yuan-He` 正式收录进 RFC `#27461` 官方进度表**）；
   - **[`vllm-project/vllm-ascend#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168)**：`swiglu_quant` **22/22 形状全胜（`1.07×–1.88×`，零回退）** + 修复 `K > 8192`（`12288`）UB 崩溃 + 显式零缩放保护；
   - **[`vllm-project/vllm-ascend#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983)**：`fused_recurrent_kda` **14/14 形状全胜（`1.77×–3.40×`）**；
   - **[`vllm-project/vllm-ascend#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982)**：`fused_qkvzba_split_reshape_cat` Qwen3-GDN-10B **最高 `3.39×`** *(2 极小/奇数形状小幅回退已披露)*；
   - **[`vllm-project/vllm-ascend#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215)**：修复 RFC `#27461 §3` 批处理 `[B, H, T]` decay/beta 索引错位（覆盖 `chunk_delta_h` 及 3 个同源 FLA chunk 核）。

---

### 🧠 主线二（大模型预训练与架构创新）：[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) & `modded-nanogpt` Track 3

#### 1. [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) *(国内免墙镜像：[GitCode](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon))* — Post-Muon 预训练输出头瓶颈、零 `eigh` 极分解前调理与反事实机制实证
> **完整顶会级论文源码（Overleaf/arXiv 就绪）+ 56/56 单测通过（AST 验证零 `eigh`/零 `svd`）+ 128 场严格单卡 A100-SXM4-40GB 实验（含 68 场 CPU 诊断共 196 跑，FineWeb10B，覆盖 `154M / 432M / 1.334B (64E)` MoE 及匹配 `150M / 400M` Dense Transformer）：**

- **揭示「输出头瓶颈遮蔽效应（Output-Head Bottleneck Masking）」**：标准等学习率（$\eta_{\text{head}}=\eta_{\text{muon}}$）下 `lm_head` 严重欠步进；仅将 `lm_head` 步长解耦放大至 `2.0×`（恒定 WD、零额外 FLOPs），即可直接压低 MuonClip 全架构验证损失（432M MoE `-0.0405`、154M MoE `-0.0328`、150M Dense `-0.0322`、1.334B MoE `-0.0154` 并削减 64 专家末步低载专家 `41%`）并消除 1× 强正向遮蔽交互。
- **零 `eigh` / 零 `svd` 的 `DualPolarMuon`（3 行 `PreSNR` + 常数 $O(d^2)$ 显存 `EMA-VocabMuon`）**：
  - **1.334B MoE / 64E**：较调优 `2.0×` MuonClip 再降 **`-0.0417`**（100-batch **`-0.0394` / `-5.15 PPL`**，无插值等墙钟同步胜出 `-0.0355`，额外开销仅 `+1.42%`）；纯 96% 主干 `PreSNR`（0% 白化）即净胜 `-0.0151`。
  - **Dense 对照收益放大 `2.5×–3.0×`**：150M Dense 100-batch 降 **`-0.0592`（`-6.40 PPL`）**，400M Dense 降 **`-0.0638`（`-6.45 PPL`）**，彻底证伪“仅限 MoE 路由副效应”。
- **严格科研证伪与工程实证**：
  - **432M 精确范数匹配反事实探针（FP32 误差 $\le 2.2\times 10^{-7}$）**：12/12 证伪隐式分块学习率放大，12/12 胜过同能量桶内置换；
  - **首次暴露 Polar Express 长程 7/7 翻转陷阱**（600 步后相对 $\mathrm{NS}_5$ 全面反转）、完整公开 **10 条证伪负结果**，并发现修复静默 `RMSNorm` FP32 升精度坑，打通 CUTLASS `F.grouped_mm` 实测提速 **`1.94×`（432M）至 `2.82×`（1.334B/64E）**。

| `DualPolarMuon` 跨架构实测总览（154M–1.334B MoE & 150M–400M Dense） | Dense vs MoE 收益放大与精度–路由 Pareto 前沿 |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig4_dense_vs_moe_and_pareto.png" width="420" /> |

#### 2. `KellerJordan/modded-nanogpt` Track 3（最少训练步数世界纪录冲榜）
- **[PR `#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)** *(Open)* — **`2,275` 优化器步数**（`n = 16` 连续独立种子 `seeds 5..20`，`1× NVIDIA H100 80GB`，`val_ema = 3.2789 < 3.28`，严格 25 整数倍，单向 $t = -3.089, p = 0.00374$）：
  - 较官方已收录纪录 `#46`（`2,690` 步）减少 **`415` 步（`-15.43%`）**；
  - 较调优 Muon 基线 `#36`（`3,250` 步）减少 **`975` 步（`-30.00%`）**；
  - 较同期最低开放提交 `#424`（`2,280` 步）再降 **`5` 步**，同时凭借更轻量的 `4/2` 特征分解频率将 `1× H100` Cooldown 速度加快 **`21.8%`**。
- 前序探索提交：**[PR `#425`](https://github.com/KellerJordan/modded-nanogpt/pull/425)**（`2,300 steps`, `n = 4`, Minimal RowNorm-EmbedEig + D-space K-FAC / exact-eigh SOAP）。

---

### 🏆 主线三（NVIDIA 硅片前线）：[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)（GPU MODE PMPP v3 · 账号 `zabr_`）

> **零手写底层 CUDA，纯靠多 AI 红蓝对抗 + 真实硅片反馈闭环，在 [gpumode.com](https://www.gpumode.com/) 8 算子 × 4 卡（A100 / H100 / L4 / B200）32 榜全通过 6/6 公私集硬校验（核验至 `2026-12-20 07:27 UTC`）：**
> - 🥇 **峰值 16 / 32 全球第一（50.0%）**（`2026-12-20` 实时 11 项 `#1`）· **17 / 32 全球前二** · **非 B200 24 榜 22 / 24 全球前三（91.7%）**
> - ⚡ **H100 & A100 世界纪录突破**：2026-12-19/20 战役凭原生 G8 + `1×4` 宽块 + `MATCH.ANY` 并行调度器将 **H100 `conv2d_v3`** 一刀暴砍 `-1.99 ms`（`-31.3%`）至 **`4,374.155 μs` 强夺 H100 世界第一**，将 **A100 `histogram_v3`** 砸穿 **`15.811 μs` 全球第一**，并实现 **L4 6/8 第一 & 8/8 全部前二**
> - 🎯 **零本地真机盲打 B200（Blackwell 旗舰）**：手里没有一张本地 B200，纯盲打 8 榜全上榜，直方图曾杀进 **全球第 3（距榜首仅差 `32 ns`）**、`sort_v3` / `histogram_v3` 双双稳居 `#4`

| 底层算子 | NVIDIA A100 | NVIDIA H100 | NVIDIA L4 | NVIDIA B200 *(零本地真机盲打)* |
|---|---|---|---|---|
| **`conv2d_v3`** | 🥈 **#2** (`1,614.507 μs`) | 🥇 **#1** (`4,374.155 μs`, **领先 109.1 μs**) | 🥇 **#1** (`50,234.031 μs`, **领先 2.21 ms**) | #9 (`12,834.867 μs`) |
| **`sort_v3`** | 🥇 **#1** (`1,530.583 μs`, **领先 383.2 μs**) | 🥉 **#3** (`825.582 μs`) | 🥇 **#1** (`5,351.424 μs`, **领先 21.1 μs**) | #4 (`619.443 μs`) |
| **`histogram_v3`** | 🥇 **#1** (`15.811 μs`, **领先 0.133 μs**) | 🥉 **#3** (`11.715 μs`) | 🥇 **#1** (`62.464 μs`, **领先 1.05 μs**) | #4 (`10.235 μs`) |
| **`prefixsum_v3`** | 🥇 **#1** (`1,269.187 μs`, **领先 34.5 μs**) | 🥉 **#3** (`716.981 μs`) | 🥇 **#1** (`8,408.747 μs`, **领先 194.6 μs**) | #6 (`319.613 μs`) |
| **`vectoradd_v3`** | 🥇 **#1** (`894.293 μs`, **领先 0.43 μs**) | 🥉 **#3** (`529.333 μs`, **新 PB**) | 🥇 **#1** (`6,258.688 μs`, **领先 41.5 μs**) | #10 (`232.218 μs`) |
| **`vectorsum_v3`** | 🥈 **#2** (`129.229 μs`, **新 PB**) | 🥈 **#2** (`75.899 μs`, **新 PB**, 差 `0.94 μs`) | 🥇 **#1** (`856.064 μs`, **领先 3.86 μs**) | #13 (`41.023 μs`) |
| **`matmul_v3`** | #4 (`626.688 μs`) | #5 (`214.836 μs`) | 🥈 **#2** (`2,179.755 μs`) | #9 (`98.506 μs`) |
| **`grayscale_v3`** | 🥈 **#2** (`2,369.280 μs`, 差 `9.98 μs`) | 🥉 **#3** (`1,378.496 μs`) | 🥈 **#2** (`16,222.549 μs`, 差 `0.04%`) | #9 (`596.064 μs`) |
| **汇总** | **4 第一 / 7 前二** | **1 第一 / 2 前二 / 7 前三** | **6 第一 / 8 全前二** | **8 全上榜（2 项 `#4`）** |

| `sort_v3` — H100 / A100 / L4 三卡全 `#1` | `histogram_v3` — H100 / A100 / L4 三卡全 `#1` |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/01_sort_rank1_h100_a100_l4.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/02_histogram_rank1_h100_a100_l4.png" width="420" /> |

| `conv2d_v3` — A100 `#1`（甩开 `#2` 863 μs） | `histogram_v3` — 零真机盲打 B200 `#3`（距第一仅差 32 ns） |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/03_conv2d_rank1_a100.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/08_histogram_b200_rank3_32ns.png" width="420" /> |

👉 全部 9 张官网实时原图、反直觉硅片发现（16-bit 低位排序、64×64 FFT 卷积、TDP 功耗墙降频定律、`cuDNN 9.20` 精度漂移复现）与公开基线代码见：**[zabr1314/gpumode-ai-kernels](https://github.com/zabr1314/gpumode-ai-kernels)**

---

### 📬 欢迎交流 (Connect)

如果你也在探索 **华为昇腾底层算子自动化演进（910B/910C/950）、大模型预训练优化器与架构创新（DualPolarMuon / Track 3）、AI 认知调度与防作弊实验闭环**，非常欢迎交流碰撞：
- **微信 (WeChat)**: `13266072694`
- **知乎 (Zhihu)**: [910B4 深度实测专栏](https://zhuanlan.zhihu.com/p/2119447427690280279)
- **GitCode（国内免墙）**: [gcw_jEmkCup3/ascend-kernel-forge](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
- **X (Twitter)**: [@Gprofessor516](https://x.com/Gprofessor516)
- **Discord / GPU MODE**: `zabr_` ([gpumode.com](https://www.gpumode.com/))
