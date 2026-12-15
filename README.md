<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI 时代探索者 · 高阶认知调度者 · 从零开始的底层与架构破局者
*Explorer in the AI era — breaking the double lock of human priors × AI context inertia through intuition, multi-agent red-blue teaming, and real silicon feedback loops.*

<p>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-13x%20Live%20%231%20(Peak%2015)-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE 13x #1" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/Top--2-21%2F32%20(65.6%25)-10B981?style=for-the-badge" alt="21/32 Top-2" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/H100-8%2F8%20All%20Top--3-3B82F6?style=for-the-badge" alt="H100 8/8 Top-3" /></a>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <img src="https://img.shields.io/badge/WeChat-13266072694-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat" />
  <img src="https://img.shields.io/badge/Discord-zabr__-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
</p>

</div>

---

### 💡 我在做什么，以及为什么从零开始

我不靠手写底层 CUDA，也并非科班出身。但我深信一件事：**AI 时代绝大多数人（哪怕顶级团队）仍被「人类固有思维 × AI 上下文惯性」的双重死锁困住；真正打破旧秩序、摘下王冠的人，往往敢放下旧包袱、回到直觉灵感与高维认知调度。**

深度使用最前沿模型让我切身感受到底层生态与顶级模型能力的贴身肉搏——我真心希望中国大模型能追上并超越前沿，不在这个时代掉队。所以我决定从零开始去研究和学习，直接切入 **100% 客观、只认真实硬件指标** 的硬核战场。

---

### 🏆 实战战绩一：[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)（GPU MODE PMPP v3 · 账号 `zabr_`）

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

### 🚀 当前主线二：大模型训练效率与架构创新（From-Zero Frontier）

- **冲击 Track 3 世界第一**：正用有限的个人算力，全力冲击开源大模型训练效率最硬核的世界纪录竞赛 **Track 3（`modded-nanogpt` 最少训练步数）**；
- **颠覆式大模型架构探索**：拒绝沿旧秩序堆卡内卷，探索从优化器几何、路由机制到新一代基础架构的范式突破。

---

### 📬 欢迎交流 (Connect)

如果你也在探索 **大模型架构创新、Track 3 训练效率极限、AI 认知调度、多智能体实战或底层算子优化**，非常欢迎交流碰撞：
- **微信 (WeChat)**: `13266072694`
- **X (Twitter)**: [@Gprofessor516](https://x.com/Gprofessor516)
- **Discord**: `zabr_`
- **GPU MODE**: `zabr_` ([gpumode.com](https://www.gpumode.com/))
