<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI 时代探索者 · 高阶认知调度者 · 从零开始的底层与架构破局者
*Explorer in the AI era — breaking the double lock of human priors × AI context inertia through intuition, multi-agent red-blue teaming, and real silicon feedback loops.*

<p>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-13x%20Live%20%231%20(Peak%2015)-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE 13x #1" /></a>
  <a href="https://github.com/zabr1314/ascend-kernel-forge"><img src="https://img.shields.io/badge/Ascend%20910B4%20%2F%20950-AscendKernelForge-CF0A2C?style=for-the-badge&logo=huawei&logoColor=white" alt="AscendKernelForge" /></a>
  <a href="https://github.com/vllm-project/vllm-ascend/pulls?q=is%3Apr+author%3Azabr1314"><img src="https://img.shields.io/badge/vllm--ascend-4%20Open%20Kernel%20PRs-2563EB?style=for-the-badge&logo=github&logoColor=white" alt="vllm-ascend 4 Open PRs" /></a>
  <a href="https://github.com/sgl-project/sglang/pull/61170"><img src="https://img.shields.io/badge/SGLang%20NPU-PR%20%2361170%20(2.00x)-7C3AED?style=for-the-badge&logo=github&logoColor=white" alt="SGLang NPU PR #61170" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/Top--2-21%2F32%20(65.6%25)-10B981?style=for-the-badge" alt="21/32 Top-2" /></a>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <img src="https://img.shields.io/badge/WeChat-13266072694-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat" />
  <img src="https://img.shields.io/badge/Discord-zabr__-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
</p>

</div>

---

### 💡 我在做什么，以及为什么从零开始

我不靠传统科班路径，也拒绝被固有范式束缚。我深信一件事：**AI 时代绝大多数人（哪怕顶级团队）仍被「人类固有思维 × AI 上下文惯性」的双重死锁困住；真正打破旧秩序、摘下王冠的人，往往敢放下旧包袱、回到直觉灵感与高维认知调度。**

深度使用最前沿模型让我切身感受到底层生态与顶级模型能力的贴身肉搏——我真心希望中国算力生态与大模型能追上并超越前沿，不在这个时代掉队。所以我直接切入 **100% 客观、只认真实硅片指标** 的硬核战场：先在 NVIDIA（A100 / H100 / L4 / B200）打穿全球榜单，再把整套硬件在环方法论直接压进 **华为昇腾（Ascend 910B4 / 910C / 950 `arch35`）** 底层生态。

---

### 🔥 实战战绩一（国产算力前线）：华为昇腾 910B4 / Ascend 950 底层算子与自动化演进

> **全部基于真实华为昇腾 910B4 硅片（CANN 9.2.1 / PyTorch 2.9.0 / `torch_npu` 2.9.0 / `triton-ascend` 3.6.0 / `NPUGraph` P50）硬校验，同步对比预分配输出 `aclnnOut` 与生产级 `FRACTAL_NZ` 基线 `aclnnNZ`，零作弊、全量原始日志公开可复现：**

1. **[`AscendKernelForge`](https://github.com/zabr1314/ascend-kernel-forge)** — 面向昇腾 `dav-c220`（910B/910C）与 `arch35`（Ascend 950PR/950DT）的 **硬件在环算子自动综合、硅片知识库、诊断引擎与反作弊校验框架**（`akf` CLI），已在真机上验证四大 Transformer 生产算子链：
   - **Warhead #4（完整 W8A8 Transformer MLP Block：`Add+RMSNorm+Quant -> GateUp QMM_NZ -> SwiGLU+Quant -> Down QMM_NZ`）**：手写 1-Pass UB 预载 `gamma` Ping-Pong Ascend C `aiv_add_rmsnorm_dynamic_quant` 正面击败华为官方融合算子 **`torch_npu.npu_add_rms_norm_dynamic_quant` 15/17 形状（最高 `1.17×`，含 DeepSeek-V3 `K=7168` `1.12×` 与 Llama-70B `K=8192` `1.11×`）**；端到端全链 W8A8 MLP 在 L2-Hot 最高 **`1.15×`（`+12.7%`）**、L2-Cold >320 MB 最高 **`1.11×`（`+10.2%`）**。
   - **Warhead #3（生产 W8A8 `SwiGLU + Dynamic INT8 Quant + FRACTAL_NZ npu_quant_matmul`）**：手写 1-Pass Ping-Pong Ascend C 算子（Bit-Exact `q_diff=0`）单算子打赢官方 2-op `aclnn` **15/16 形状（`1.29×–2.01×`）**；端到端接入华为 `FRACTAL_NZ` INT8 `npu_quant_matmul` 实现 **20/20 全胜**（L2-Hot 最高 **`1.31×` / `+24.0%`**，L2-Cold >320 MB 最高 **`1.22×` / `+17.8%`**）。
   - **Warhead #2（FP16 `SwiGLU + DownProj` 3 代真机自动演进 `Gen 0 → Gen 2`）**：单算子 2D Ping-Pong `SwiGLU` 打赢 `torch_npu.npu_swiglu` **10/10（`1.15×–1.51×`）**；端到端 L2-Hot **18/18 全胜** `aclnnOut`（最高 **`1.44×`**）与 `aclnnNZ`（最高 **`1.37×`**）；L2-Cold **16/18 胜 `aclnnOut`**（`K=4096/5120` 12/12 全胜，最高 **`1.13×`**）。
   - **Warhead #1（[`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear) V6）**：纯 ND FP16 权重不重排，**L2-Cold（>320 MB）18/18 全胜 `aclnnOut`（最高 `1.10×`）与 `FRACTAL_NZ aclnnNZ`（最高 `1.09×`）**，纯 PDL 跨核重叠净收益 `+1.7%` 至 `+10.3%`。
2. **揭示 910B4 跨核调度架构分水岭（提交至 [`vllm-ascend` RFC `#27200`](https://github.com/vllm-project/vllm-ascend/issues/27200#issuecomment-8018385987)）**：
   - 跨 `RMSNorm+Linear`（`39/39`）与 `SwiGLU+DownProj`（`36/36`）两大算子链，零 Epoch 双流 PDL 在 **75 / 75 组形状** 上端到端完胜单算子原生 FFTS+ `MIX_AIC_1_2`（`CrossCoreSetFlag<0x2>`），并用真实异构空核探针定位根因：`MIX` 虽在核内更快（`0.28–0.30 µs` 交接），但固定背负 `+4.60–7.53 µs` FFTS+ 调度税。
3. **5 个跨双大推理框架的上游昇腾算子 PR** *(当前均为 **Open**，待社区 Maintainer Review；`vllm-ascend` 4 个 PR 的 `ci-basic` + `DCO` 均已全绿)*：
   - **SGLang [`sgl-project/sglang#61170`](https://github.com/sgl-project/sglang/pull/61170)**：`AscendKDAAttnBackend` + `l2norm_fwd` 融合步长零拷贝 Q/K L2-Norm（消除 Kimi-K3 / GLM-5-Next Prefill 两次全张量 `.contiguous()` 拷贝 + `tl.rsqrt` + UB 感知 `BT=64`），**7/7 形状全胜（`1.15×–2.00×`，零回退）**；
   - **vLLM-Ascend [`#28168`](https://github.com/vllm-project/vllm-ascend/pull/28168)**：`swiglu_quant` **22/22 形状全胜（`1.07×–1.88×`，零回退）** + 修复 `K > 8192`（如 `12288`）UB 崩溃 + 显式零缩放保护；
   - **vLLM-Ascend [`#27983`](https://github.com/vllm-project/vllm-ascend/pull/27983)**：`fused_recurrent_kda` **14/14 形状全胜（`1.77×–3.40×`）**；
   - **vLLM-Ascend [`#27982`](https://github.com/vllm-project/vllm-ascend/pull/27982)**：`fused_qkvzba_split_reshape_cat` Qwen3-GDN-10B **最高 `3.39×`** *(注：2 个极小/奇数形状有小幅回退 `0.92×`/`0.86×`)*；
   - **vLLM-Ascend [`#27900`](https://github.com/vllm-project/vllm-ascend/pull/27900)**：Softplus 数值稳定性与 `D=256/512` UB 溢出修复。

---

### 🏆 实战战绩二（NVIDIA 硅片前线）：[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)（GPU MODE PMPP v3 · 账号 `zabr_`）

> **零手写底层 CUDA，纯靠多 AI 红蓝对抗 + 真实硅片反馈闭环，在 [gpumode.com](https://www.gpumode.com/) 8 算子 × 4 卡（A100 / H100 / L4 / B200）32 榜全通过 6/6 公私集硬校验：**
> - 🥇 **13 / 32 全球第一**（峰值 15 / 32）· **21 / 32 全球前二（65.6%）** · **23 / 32 全球前三（71.9%）**
> - ⚡ **H100 全员无短板**：**8 / 8 全部全球前三、7 / 8 全球前二**，其中 4 个非第一榜单全部咬在 **1 微秒以内**贴脸第一（`grayscale` 仅差 `0.235 μs` / `0.02%`）
> - 🎯 **零本地真机盲打 B200（Blackwell 旗舰）**：手里没有一张本地 B200，纯盲写直方图照样杀进 **全球第 3**，距榜首 `Nebius Applied AI Team` 仅差 **32 纳秒（`0.032 μs`）**

| 底层算子 | A100 | H100 | L4 | B200 *(零本地真机盲打)* |
|---|---|---|---|---|
| **`sort_v3`** | 🥇 **#1** (`1,942.2 μs`) | 🥇 **#1** (`901.5 μs`) | 🥇 **#1** (`5,438.1 μs`) | #5 (`752.4 μs`) |
| **`histogram_v3`** | 🥇 **#1** (`18.06 μs`) | 🥇 **#1** (`11.74 μs`) | 🥇 **#1** (`62.46 μs`) | 🥉 **#3** (`10.25 μs`, 差 32 ns) |
| **`prefixsum_v3`** | 🥇 **#1** (`1,269.2 μs`) | 🥇 **#1** (`718.1 μs`) | 🥈 **#2** (`8,895.5 μs`) | #6 (`319.6 μs`) |
| **`matmul_v3`** | 🥇 **#1** (`651.4 μs`) | 🥈 **#2** (`215.0 μs`, 差 0.37%) | 🥇 **#1** (`2,252.7 μs`) | #7 (`98.5 μs`) |
| **`vectoradd_v3`** | 🥇 **#1** (`895.3 μs`) | 🥈 **#2** (`529.8 μs`, 差 0.06%) | 🥈 **#2** (`6,534.1 μs`) | #12 (`234.5 μs`) |
| **`conv2d_v3`** | 🥇 **#1** (`2,040.6 μs`) | 🥈 **#2** (`15,634 μs`) | #4 (`131.7 ms`) | #6 (`13,445 μs`) |
| **`vectorsum_v3`** | #4 (`135.1 μs`) | 🥉 **#3** (`81.21 μs`, 差 0.86%) | 🥇 **#1** (`856.1 μs`) | #12 (`41.02 μs`) |
| **`grayscale_v3`** | 🥈 **#2** (`2,369.3 μs`, 差 0.42%) | 🥈 **#2** (`1,379.9 μs`, 差 0.02%) | 🥈 **#2** (`16,495 μs`) | #8 (`596.1 μs`, 差 1.36%) |
| **汇总** | **6 第一 / 7 前二** | **3 第一 / 7 前二 / 8 全前三** | **4 第一 / 7 前二** | **1 前三 / 6 前八 / 8 全上榜** |

| `sort_v3` — H100 / A100 / L4 三卡全 `#1` | `histogram_v3` — H100 / A100 / L4 三卡全 `#1` |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/01_sort_rank1_h100_a100_l4.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/02_histogram_rank1_h100_a100_l4.png" width="420" /> |

| `conv2d_v3` — A100 `#1`（甩开 `#2` 863 μs） | `histogram_v3` — 零真机盲打 B200 `#3`（距第一仅差 32 ns） |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/03_conv2d_rank1_a100.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/dec15/08_histogram_b200_rank3_32ns.png" width="420" /> |

👉 全部 9 张官网实时原图、反直觉硅片发现（16-bit 低位排序、64×64 FFT 卷积、TDP 功耗墙降频定律、`cuDNN 9.20` 精度漂移复现）与公开基线代码见：**[zabr1314/gpumode-ai-kernels](https://github.com/zabr1314/gpumode-ai-kernels)**

---

### 🚀 当前主线三：大模型训练效率与架构创新（From-Zero Frontier）

- **冲击 Track 3 世界第一**：正用有限的个人算力，全力冲击开源大模型训练效率最硬核的世界纪录竞赛 **Track 3（`modded-nanogpt` 最少训练步数）**；
- **颠覆式大模型架构探索**：拒绝沿旧秩序堆卡内卷，探索从优化器几何、路由机制到新一代基础架构的范式突破。

---

### 📬 欢迎交流 (Connect)

如果你也在探索 **华为昇腾底层算子与自动化演进（910B/910C/950）、大模型架构创新、Track 3 训练效率极限、AI 认知调度或多智能体实战**，非常欢迎交流碰撞：
- **微信 (WeChat)**: `13266072694`
- **X (Twitter)**: [@Gprofessor516](https://x.com/Gprofessor516)
- **Discord**: `zabr_`
- **GPU MODE**: `zabr_` ([gpumode.com](https://www.gpumode.com/))
