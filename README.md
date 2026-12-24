<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI-Native Multi-Agent Systems Orchestrator · 多 Agent 协作调度与防作弊真机验证实践者
*Not pretending to be a 10-year hand-written assembly veteran — I orchestrate specialized AI roles against immutable hardware referees, pluggable silicon KBs, and objective third-party benchmarks.*

<p>
  <a href="https://github.com/zabr1314/ascend-kernel-forge"><img src="https://img.shields.io/badge/KernelForge%20v0.5.1-Playbook%20%2B%204%20SKILL.md-CF0A2C?style=for-the-badge&logo=huawei&logoColor=white" alt="KernelForge v0.5.1" /></a>
  <a href="https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832"><img src="https://img.shields.io/badge/5%20Ecosystems-12%20Open%20Upstream%20PRs-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="12 Open Upstream PRs" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-Peak%2016%2F32%20%231%20(H100%20Conv2D%20%231)-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE Peak 16/32 #1" /></a>
  <a href="https://github.com/KellerJordan/modded-nanogpt/pull/429"><img src="https://img.shields.io/badge/Track%203%20PR%20%23429-2%2C275%20steps%20(n%3D16)-EA580C?style=for-the-badge&logo=github&logoColor=white" alt="Track 3 PR #429" /></a>
  <a href="https://github.com/zabr1314/DualPolarMuon"><img src="https://img.shields.io/badge/DualPolarMuon-1.334B%20MoE%20-5.15%20PPL-7C3AED?style=for-the-badge&logo=pytorch&logoColor=white" alt="DualPolarMuon" /></a>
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

### 🔍 30-Second Independently Verifiable Proof Ledger（30 秒可独立核验战绩表）

> Every claim below links directly to **third-party upstream repos, maintainer replies, official CI runs, raw seed logs, or public screenshots** so any skeptical engineer can audit it in 30 seconds — zero trust required.

| Battlefield / Ecosystem | Verifiable Claim (Real Silicon / CI Boundary) | Direct Primary Proof Links (Click to Audit) |
|---|---|---|
| **Huawei CANN Official (`catlass`)** | Ascend 950 MoE cross-core sync deadlock fix (`#1610`), **18/18 CI green (`ci-pipeline-passed`)**, awaiting `/lgtm` + `/approve` | [`cann/catlass#2481`](https://gitcode.com/cann/catlass/pull/2481) · [Issue `#1610`](https://gitcode.com/cann/catlass/issues/1610) |
| **Huawei CANN Official (`ops-transformer`)** | 9 Host Tiling fixes (`arch22`/`arch35`/`arch92`) + negative UTs (`#10316`), **47/47 CI green (`ci-pipeline-passed` + `api-check-pass`)**, awaiting `/lgtm` + `/approve` | [`cann/ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573) |
| **MetaX C550 64GB (`FlagGems-sglang`, 2 Flagship Attention PRs)** | **`#514`** (`21/21` green, **`20.22×`** 7-task geomean / **`10.27×`** ABBA) + **`#515`** (`context_attention`, `37/37` green, core 6-shape **`5.37×`** beating MTT S5000 `3.28×` / all 10-shape **`9.45×`**, CLA green) — **both shipped in 51 min total, ¥5.22 voucher, ¥0 cash** | [`#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514) · [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515) · [32MB Cold-L2 Ledger](https://github.com/zabr1314/ascend-kernel-forge/blob/main/evidence/metax_c550_ledger.jsonl) · [`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend) |
| **BAAI `FlagGems` (Ascend 910B4)** | Ascend `vector_norm`: **150/150 correctness + 22/22 shapes `1.04×–4.12×`** zero regressions (3D beats `torch_npu` `1.61×`) | [`flagos-ai/FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946) |
| **`vllm-project/vllm-ascend` (6 Open PRs)** | **4 PRs officially indexed into RFC `#27461` tracker** by maintainer `@Hao-Yuan-He` + 910B4 `75/75` PDL vs MIX study (`#27200`); `swiglu_quant` `22/22` (`1.88×`), `recurrent_kda` `14/14` (`3.40×`), `split_reshape_cat` (`3.39×`) | [Maintainer Reply 1](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8023164679) · [Reply 2](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) · [RFC `#27200`](https://github.com/vllm-project/vllm-ascend/issues/27200#issuecomment-8018385987) · [`#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900) [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168) [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983) [`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982) [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215) [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226) |
| **`sgl-project/sglang` (NPU Backend)** | KDA Prefill Q/K zero-copy `l2norm_fwd` on 910B4: **7/7 shapes `1.15×–2.00×`** zero regressions | [`sgl-project/sglang#61170`](https://github.com/sgl-project/sglang/pull/61170) |
| **Ascend S10 Operator Contest (`cannjudge.cn`)** | Black-box Atlas A2 online judge: **5/5 Ascend C operators all-case `Pass`**, overall leaderboard **`#106`** & climbing (handle `gcw_jEmkCup3`) | [Official Judge (`cannjudge.cn`)](https://www.cannjudge.cn/) |
| **NVIDIA GPU MODE (4 GPUs × 8 Ops)** | Zero hand-written CUDA: **Peak 16/32 Global `#1` (50.0%)** (`H100 conv2d_v3 #1`, `A100 histogram_v3 #1`, `L4 8/8 Top-2`, blind `B200 #3` 32 ns from `#1`) | [gpumode.com (`zabr_`)](https://www.gpumode.com/) · [9 Uncropped Screenshots](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15) · [Public Baselines](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions) |
| **LLM Pretraining (`modded-nanogpt` & `DualPolarMuon`)** | Track 3 **`2,275 steps`** (`n=16` H100 seeds, `p=0.00374`); `DualPolarMuon` **128 A100 runs** (`1.334B MoE -5.15 PPL`, `56/56` pytest, AST zero-`eigh`) | [`modded-nanogpt#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429) · [16 Raw H100 Logs + Stats](https://github.com/KellerJordan/modded-nanogpt/pull/429/files) · [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) ([GitCode](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon)) |
| **Lightweight `KernelForge v0.5.1` (Drop-in for Claude Code / Cursor / Codex)** | **Immutable referee + 5-role adversarial `playbook/` + 4 drop-in `skills/` (`SKILL.md`) + 4 `case_studies/` with Human Decision Notes** + 4 live 910B4 chains (`15/17` vs Huawei fused op, `20/20` `FRACTAL_NZ`, `75/75` PDL vs MIX) | [`playbook/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/playbook) · [`skills/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/skills) · [`case_studies/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/case_studies) · [`kernels/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/kernels) · [GitCode Mirror](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge) |

---

### 💡 我在做什么：AI-Native Multi-Agent Systems Orchestrator

我并不是传统科班出身、靠肉身背汇编手搓底层指令集的老兵。我真正擅长的，是**深度理解 AI 的边界与失效模式，把多个 AI 角色编排成有分工、会红蓝对抗、直连「不可篡改真机裁判台」持续迭代的协作军团（AI 原生团队 / 公司范式）**。

在外部算力约束持续收紧的当下，我希望为中国 AI 生态的长期突围添几块扎实的砖：从最底层的**多芯片国产算力软件栈（华为昇腾 910B/950、沐曦 C550 等）**切入，向上延伸到**大语言模型预训练优化器与架构创新**，并持续探索下一代人机协作形态。

与其空谈“AI 很强”，我选择把多 Agent 协作放到 **100% 客观、只认真实硅片、上游 CI 与公开榜单** 的硬核战场里去验收——这也是为什么上面那张 **30 秒可核验战绩表** 里的每一项都直接附带第三方开源链接、维护者实名回复或原始实机日志。

#### 🎯 开放协作与资源对接（Open to Collaborate）
- **下一代国产真机测试算力**：昇腾 910C / 950（`arch35`）、多卡超节点，或其他国产 GPU（沐曦 / 海光 / 寒武纪 / 摩尔线程等）远程测试环境 —— 同步反哺公开基准、上游开源 PR 与底层算子提速；
- **一线生产级性能瓶颈（POC 共建）**：大模型厂商、智算中心或推理云团队线上真实卡脖子的 W8A8 / FP8 / MoE / 线性注意力热路径；
- **强互补的底层工程与产业伙伴**：有芯片原厂编译器、AI Infra 大集群稳定性或 B 端交付经验、认同「以人引领多 Agent 协作 + 不可篡改真机裁判，加速国产算力软件栈演进」的工程师 / 潜在联创；
- **开源社区与硬科技早期生态**：`CANN` / `vllm-ascend` / `SGLang` / `FlagGems` 异步深度共建，以及关注 AI Infra 的早期孵化器与同行交流。

---

### 🔥 主线一（多芯国产算力前线）：[`KernelForge v0.5.1`](https://github.com/zabr1314/ascend-kernel-forge) & 5 大生态 12 个上游 PR

> **全部昇腾实测基于真实华为昇腾 910B4 硅片（CANN 9.2.1 / PyTorch 2.9.0 / `torch_npu` 2.9.0 / `triton-ascend` 3.6.0 / `NPUGraph` P50）硬校验；沐曦实测基于真实 MetaX C550 64GB 整卡验证（32MB 冷 L2 ABBA 账本公开，提供 [GitCode 国内免墙镜像](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)）：**

1. **[`KernelForge v0.5.1` (`ascend-kernel-forge`)](https://github.com/zabr1314/ascend-kernel-forge)** — **极轻不可篡改真机裁判台 + [`playbook/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/playbook)（5 角色多 Agent 分工对抗协议）+ 4 套跨工具即插即用 [`skills/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/skills)（`ascend-dav-c220` / `ascend-s10-ascendc` / `metax-c550-maca` / `nvidia-gpu-mode`）+ 4 篇带《人类决策笔记》真实 [`case_studies/`](https://github.com/zabr1314/ascend-kernel-forge/tree/main/case_studies) + 内网离线闭环（`airgap_strict=True`）**，并在昇腾 910B4 跑通 **4 条生产级 Transformer 算子链**：
   - **Warhead #4（完整 W8A8 Transformer MLP Block）**：1-Pass UB `gamma` 预载 `aiv_add_rmsnorm_dynamic_quant` 单算子 **15/17 胜 + 1 平华为官方融合 `torch_npu.npu_add_rms_norm_dynamic_quant`**（最高 **`1.17×`**，覆盖 DeepSeek-V3 `K=7168` `1.12×` 与 Llama-3 70B `K=8192` `1.11×`）；完整端到端 W8A8 MLP 对比官方全融合基线 `StockFusMLP` **L2-Hot 13/15 胜（最高 `1.15×`）**、**L2-Cold >320 MB 11/15 胜（`4096×4096` 5/5 全胜最高 `1.11×`）**。
   - **Warhead #3（生产 W8A8 `SwiGLU + Dynamic INT8 Quant + FRACTAL_NZ npu_quant_matmul`）**：Bit-Exact `q_diff=0`，单算子打赢官方 2-op `aclnn` **15/16（`1.29×–2.01×`）**；端到端直连 `FRACTAL_NZ` INT8 `npu_quant_matmul` **20/20 全胜**（L2-Hot 最高 **`1.31×`**，L2-Cold 最高 **`1.22×`**）。
   - **Warhead #2（FP16 `SwiGLU + DownProj` 3 代自动演进 `Gen 0 → Gen 2`）**：单算子 `SwiGLU` 打赢 `npu_swiglu` **10/10（`1.15×–1.51×`）**；端到端 L2-Hot **18/18 全胜** `aclnnOut`（最高 **`1.44×`**）与 `aclnnNZ`（最高 **`1.37×`**）；L2-Cold **16/18 胜 `aclnnOut`**。
   - **Warhead #1（[`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear) V6）**：纯 ND FP16 权重不重排，**L2-Cold（>320 MB）18/18 全胜 `aclnnOut`（`1.10×`）与 `FRACTAL_NZ aclnnNZ`（`1.09×`）**，跨两大算子链 **75/75 完胜单核原生 FFTS+ `MIX_AIC_1_2`**（[`RFC #27200`](https://github.com/vllm-project/vllm-ascend/issues/27200#issuecomment-8018385987) · [知乎拆解](https://zhuanlan.zhihu.com/p/2119447427690280279) · [昇腾连载](https://www.hiascend.com/developer/blog/details/02240233475852095131)）。
2. **[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)**（魔搭 2027 AI Hackathon Track 1.1，Apache-2.0）：跨 AMD ROCm & 沐曦 C550 多后端 Kernel Design Agent，已跑通 C550 6/6 真机测试 + 32MB 冷 L2 ABBA 账本 + 实测屋顶线 `SKILL.md`。
3. **横跨 5 大核心开源生态的 12 个上游 PR** *(均严格按实测/CI 边界公开，当前 Open 待 Review/Merge)*：
   - **沐曦 MetaX C550 双旗舰 Attention PR（累计仅 51 分钟、¥5.22 算力券、¥0 现金！）**：[`flagos-ai/FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514)（`extend_attention`，**21/21 全绿，官方 7 题几何平均 `20.22×` / ABBA `10.27×`**）· [`flagos-ai/FlagGems-sglang#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515)（`context_attention`，**37/37 全绿，官方核心 6-shape `5.37×` 正面反超 MTT S5000 `3.28×`、全 10-shape `9.45×`，CLA 绿**）
   - **华为 CANN 官方本部**：[`cann/catlass#2481`](https://gitcode.com/cann/catlass/pull/2481)（Ascend 950 MoE 死锁修复 `#1610`，**18/18 `ci-pipeline-passed`**）· [`cann/ops-transformer#20573`](https://gitcode.com/cann/ops-transformer/pull/20573)（9 份 Host Tiling 修复 `#10316`，**47/47 `ci-pipeline-passed` + `api-check-pass`**）
   - **智源全栈国产算力库**：[`flagos-ai/FlagGems#12946`](https://github.com/flagos-ai/FlagGems/pull/12946)（910B4 `vector_norm` **150/150 + 22/22 零回退 `1.04×–4.12×`**）
   - **`SGLang` NPU 后端**：[`sgl-project/sglang#61170`](https://github.com/sgl-project/sglang/pull/61170)（KDA Prefill Q/K 零拷贝 `l2norm_fwd`，**7/7 全胜 `1.15×–2.00×`**）
   - **`vllm-project/vllm-ascend`（6 PR）**：[`#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900) · [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168)（`22/22` `1.07×–1.88×`）· [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983)（`14/14` `1.77×–3.40×`）· [`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982)（最高 `3.39×`）· [`#28215`](https://github.com/vllm-project/vllm-ascend/pull/28215) · [`#28226`](https://github.com/vllm-project/vllm-ascend/pull/28226) —— 其中 `#27900 / #28168 / #28215 / #28226` 均已获维护者 `@Hao-Yuan-He` 收录进官方 [RFC `#27461`](https://github.com/vllm-project/vllm-ascend/issues/27461#issuecomment-8028798832) 进度表。

---

### 🧠 主线二（大模型预训练与架构创新）：[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) & `modded-nanogpt` Track 3

#### 1. [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon) *(国内免墙镜像：[GitCode](https://gitcode.com/gcw_jEmkCup3/DualPolarMuon))* — Post-Muon 预训练输出头瓶颈、零 `eigh` 极分解前调理与反事实机制实证
> **完整顶会级论文源码（Overleaf/arXiv 就绪）+ 56/56 单测通过（AST 验证零 `eigh`/零 `svd`）+ 128 场严格单卡 A100-SXM4-40GB 实验（含 68 场 CPU 诊断共 196 跑，FineWeb10B，覆盖 `154M / 432M / 1.334B (64E)` MoE 及匹配 `150M / 400M` Dense Transformer）：**

- **揭示「输出头瓶颈遮蔽效应（Output-Head Bottleneck Masking）」**：仅将 `lm_head` 步长解耦放大至 `2.0×`（恒定 WD、零额外 FLOPs），即可直接压低 MuonClip 全架构验证损失（432M MoE `-0.0405`、154M MoE `-0.0328`、150M Dense `-0.0322`、1.334B MoE `-0.0154` 并削减 64 专家末步低载专家 `41%`）。
- **零 `eigh` / 零 `svd` 的 `DualPolarMuon`（3 行 `PreSNR` + 常数 $O(d^2)$ 显存 `EMA-VocabMuon`）**：
  - **1.334B MoE / 64E**：较调优 `2.0×` MuonClip 再降 **`-0.0417`**（100-batch **`-0.0394` / `-5.15 PPL`**，等墙钟同步胜出 `-0.0355`，额外开销仅 `+1.42%`）；
  - **Dense 对照收益放大 `2.5×–3.0×`**：150M Dense 100-batch 降 **`-0.0592`（`-6.40 PPL`）**，400M Dense 降 **`-0.0638`（`-6.45 PPL`）**。
- **严格证伪与工程实证**：432M 精确范数匹配反事实探针（12/12 证伪隐式学习率放大）、首次暴露 Polar Express 长程 7/7 翻转陷阱、公开 10 条负结果，并打通 CUTLASS `F.grouped_mm` 实测提速 **`1.94×`（432M）至 `2.82×`（1.334B/64E）**。

| `DualPolarMuon` 跨架构实测总览（154M–1.334B MoE & 150M–400M Dense） | Dense vs MoE 收益放大与精度–路由 Pareto 前沿 |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig4_dense_vs_moe_and_pareto.png" width="420" /> |

#### 2. `KellerJordan/modded-nanogpt` Track 3（最少训练步数冲榜）
- **[PR `#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)** *(Open · [16 份原始 H100 日志与检验脚本](https://github.com/KellerJordan/modded-nanogpt/pull/429/files))* — **`2,275` 优化器步数**（`n = 16` 连续独立种子 `seeds 5..20`，`1× NVIDIA H100 80GB`，`val_ema = 3.2789 < 3.28`，单向 $t = -3.089, p = 0.00374$）：较官方纪录 `#46`（`2,690` 步）减少 **`415` 步（`-15.43%`）**，较调优 Muon `#36`（`3,250` 步）减少 **`975` 步（`-30.00%`）**，同时 `1× H100` Cooldown 速度加快 **`21.8%`**。

---

### 🏆 主线三（NVIDIA 硅片前线）：[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)（GPU MODE PMPP v3 · 账号 `zabr_`）

> **零手写底层 CUDA，纯靠多 AI 红蓝对抗 + 真实硅片反馈闭环，在 [gpumode.com](https://www.gpumode.com/) 8 算子 × 4 卡（A100 / H100 / L4 / B200）32 榜全通过 6/6 公私集硬校验（核验至 `2026-12-20 07:27 UTC`，9 张未裁剪原图见 [`assets/dec15/`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/assets/dec15)）：**
> - 🥇 **峰值 16 / 32 全球第一（50.0%）**（`2026-12-20` 实时 11 项 `#1`）· **17 / 32 全球前二** · **非 B200 24 榜 22 / 24 全球前三（91.7%）**
> - ⚡ **H100 & A100 突破**：H100 `conv2d_v3` 一刀砍 `-1.99 ms` 至 **`4,374.155 μs` 强夺世界第一**；A100 `histogram_v3` **`15.811 μs` 全球第一**；L4 **6/8 第一 & 8/8 全前二**
> - 🎯 **零本地真机盲打 B200（Blackwell 旗舰）**：8 榜全上榜，直方图曾杀进 **全球第 3（距榜首仅差 `32 ns`）**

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

---

### 📬 欢迎交流 (Connect)

- **微信 (WeChat)**: `13266072694`
- **知乎 (Zhihu)**: [910B4 深度实测专栏](https://zhuanlan.zhihu.com/p/2119447427690280279)
- **掘金 / CSDN**: [稀土掘金（首页推荐）](https://juejin.cn/post/7722692404391198771) · [CSDN（93 分高质量）](https://blog.csdn.net/zabr1314/article/details/173002209)
- **GitCode（国内免墙）**: [gcw_jEmkCup3/ascend-kernel-forge](https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge)
- **X (Twitter)**: [@Gprofessor516](https://x.com/Gprofessor516)
- **Discord / GPU MODE**: `zabr_` ([gpumode.com](https://www.gpumode.com/))
