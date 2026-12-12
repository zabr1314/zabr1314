<div align="center">

# Hi, I'm Relax (`zabr1314`) 👋

### AI 时代探索者 · 高阶 AI 调度者
*Explorer in the AI era — breaking through technical ceilings with human intuition, real-world feedback loops, and high-level AI agent orchestration.*

<p>
  <a href="https://x.com/Gprofessor516"><img src="https://img.shields.io/badge/X-@Gprofessor516-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/GPU%20MODE-8x%20Live%20%231-FFD700?style=for-the-badge&logo=nvidia&logoColor=black" alt="GPU MODE 8x #1" /></a>
  <a href="https://github.com/zabr1314/gpumode-ai-kernels"><img src="https://img.shields.io/badge/PMPP%20v3-32%2F32%20Grand%20Slam-10B981?style=for-the-badge" alt="32/32 Grand Slam" /></a>
  <img src="https://img.shields.io/badge/WeChat-13266072694-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat" />
  <img src="https://img.shields.io/badge/Discord-zabr__-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" />
</p>

</div>

---

### 💡 我在探索什么 (What I Focus On)

我不靠手写底层代码，我更专注探索 **AI 时代个人的真实杠杆上限**：
- **切入 100% 客观的真战场**：不玩概念，直接用真实硬件、真实线上排行榜作为唯一裁判；
- **搭建 AI 闭环系统**：把 AI Agent 接进真实编译、实测、误差诊断与迭代验证回路，而不是停留在「一问一答」；
- **用直觉与高阶认知调度 AI**：识别 AI 何时在偷懒、何时陷入局部最优，用正确的问题和约束不断把它推向极限。

---

### 🏆 当前主线实战：[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)

> **零手写底层 CUDA，纯靠调度 AI Agent 在 [GPU MODE](https://www.gpumode.com/) 真实 NVIDIA A100 / H100 / B200 / L4 官方评测榜达成 32/32 全满贯，实时拿下 8 项全网 `#1`（账号 `zabr_`）！**

| 官方榜单 | GPU | 官方排名 | Public 耗时 | 领先 `#2` | 完整复现代码 |
|---|---|---:|---:|---:|---|
| **`matmul_v3`** | **NVIDIA A100** | **🥇 `#1`** | **`651.365 μs`** | **`-69.41 μs`** | [`submissions/matmul_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/matmul_v3) |
| **`matmul_v3`** | **NVIDIA L4** | **🥇 `#1`** | **`2,252.718 μs`** | **`-29.44 μs`** | [`submissions/matmul_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/matmul_v3) |
| **`conv2d_v3`** | **NVIDIA A100** | **🥇 `#1`** | **`3,102.415 μs`** | **`-88.37 μs`** | [`submissions/conv2d_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/conv2d_v3) |
| **`histogram_v3`** | **NVIDIA A100** | **🥇 `#1`** | **`18.063 μs`** | **`-1.38 μs`** | [`submissions/histogram_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/histogram_v3) |
| **`histogram_v3`** | **NVIDIA L4** | **🥇 `#1`** | **`62.464 μs`** | **`-1.05 μs`** | [`submissions/histogram_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/histogram_v3) |
| **`grayscale_v3`** | **NVIDIA H100** | **🥇 `#1`** | **`1,380.555 μs`** | **`-0.19 μs`** | [`submissions/grayscale_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/grayscale_v3) |
| **`vectoradd_v3`** | **NVIDIA A100** | **🥇 `#1`** | **`895.317 μs`** | **`-2.39 μs`** | [`submissions/vectoradd_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/vectoradd_v3) |
| **`sort_v3`** | **NVIDIA L4** | **🥇 `#1`** | **`11,301.195 μs`** | **`-1,406.85 μs`** | [`submissions/sort_v3`](https://github.com/zabr1314/gpumode-ai-kernels/tree/main/submissions/sort_v3) |

| `matmul_v3` — A100 `#1` (`651.4 μs`) & L4 `#1` | `sort_v3` — L4 `#1` (`11301.2 μs`) & A100 `#2` |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/6_matmul_a100_l4_rank1.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/gpumode-ai-kernels/main/assets/8_sort_l4_rank1.png" width="420" /> |

👉 完整 8 算子代码（含 Blackwell `sm_100` 自研 5-Squad Warpspeed TMA 内核）、32/32 全卡成绩、全部实拍截图及 `cuDNN 9.20` FP64 精度漂移复现脚本见：**[zabr1314/gpumode-ai-kernels](https://github.com/zabr1314/gpumode-ai-kernels)**

---

### 📬 欢迎交流 (Connect)

如果你也在探索 **AI Agent 调度、AI-for-Systems，或 AI 时代下的超级个体实验**，欢迎随时找我聊：
- **微信 (WeChat)**: `13266072694`
- **X (Twitter)**: [@Gprofessor516](https://x.com/Gprofessor516)
- **Discord**: `zabr_`
