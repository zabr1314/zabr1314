<div align="center">

# 洪玉麟 · `zabr1314`

**AI-Native 全栈探索者**  
*以人类直觉 + 多智能体协同，打穿大模型训练、芯片底层算子与整机推理的边界*

<p>
  <a href="mailto:yulin@yuyuanaigc.com">yulin@yuyuanaigc.com</a> &nbsp;·&nbsp;
  微信 <code>Relieved__Nostalgia</code> &nbsp;·&nbsp;
  <a href="https://x.com/Gprofessor516">X @Gprofessor516</a> &nbsp;·&nbsp;
  <a href="https://zhuanlan.zhihu.com/p/2120897335303722016">知乎</a> &nbsp;·&nbsp;
  <a href="https://gitcode.com/gcw_jEmkCup3/ascend-kernel-forge">GitCode</a>
</p>

</div>

---

### 我的理念

我不是传统意义上逐行手写底层代码的工程师。我相信在 AI 时代，真正的壁垒不再是单点手写有多深，而是**你有多懂 AI 的能力边界，并能把它组织成一支高纪律的工程团队**。

我以自研的本机 3D 多智能体工作室 **「开工岛」**（内部闭源）为底座，把多个前沿模型编排成固定分工、互相挑刺的协作流水线：我负责**选真问题、定架构、凭直觉识别 AI 何时在敷衍**，所有结果一律交给**真芯片实测和客观验证指标**当唯一裁判，绝不自嗨。

我横跨大模型训练、推理引擎、四大芯片底层算子与顶流开源主线，并不是精力分散——我想用真实战绩证明 **AI 时代一个人的全栈上限**，并把这套能力直接打在最硬的骨头上：**正面应对算力封锁，从芯片最底层一直打通到上层大模型，把国产算力的真实效能一点点打出来。**

---

### 全栈一览

| 阵地 | 攻克什么问题 | 核心战绩与直达链接 |
|---|---|---|
| **多智能体底座与评测**<br><sub>AI-Native 工程系统</sub> | 把多模型编排成高纪律工程团队，并堵死底层性能评测里的一切虚假提速 | · 自研本机 3D 多智能体协同工作室 **「开工岛」**（内部闭源），驱动以下全部跨领域产出<br>· [`ascend-kernel-forge`](https://github.com/zabr1314/ascend-kernel-forge)：昇腾代码静态预检 + 隔离防作弊评测台（20 类评测作弊全拦截）<br>· [`npu-truth`](https://github.com/zabr1314/npu-truth)：零依赖多芯片部署排雷与性能审计 CLI |
| **大语言模型训练**<br><sub>预训练优化器 · 训练框架</sub> | 不靠硬堆算力，从优化器算法与底层精度切入，压低训练损失、砍掉多余步数 | · [`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)：128 场 A100 实测，1.3B MoE / 400M Dense 困惑度大降 **`5.15` / `6.45`**，训练提速最高 **`2.82×`**<br>· `modded-nanogpt` Track 3：H100 跑出 **`2,275` 步**（[`#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)，比官方纪录少 **`415` 步**；前序 [`#425`](https://github.com/KellerJordan/modded-nanogpt/pull/425) `2,300` 步）<br>· 向 Meta [`PyTorch TorchTitan`](https://github.com/pytorch/torchtitan/pull/7019)（2 笔）、字节 [`verl`](https://github.com/verl-project/verl/pull/9526) 与阿里 [`QwenLM`](https://github.com/QwenLM/FlashQLA/pull/76) 主线合入核心修复 |
| **四大芯片底层算子**<br><sub>英伟达 · 昇腾 · 沐曦 · AMD</sub> | 贴着不同芯片的硬件物理极限重写底层算子，打破跨架构性能壁垒 | · 英伟达 **GPU MODE**：横跨四代 GPU，**峰值 `16/32` 全球榜首**（[`gpumode-ai-kernels`](https://github.com/zabr1314/gpumode-ai-kernels)）<br>· 华为昇腾：**S10 大赛 `400.28` 分 · 全国 `#31`**；910C 核心 MoE 算子达官方库 **`6.40×`**（35B 整网 **`+16.5%`**）；910B4 双流调度 **`75/75`** 胜官方方案（[`ascend-pdl-rmsnorm-linear`](https://github.com/zabr1314/ascend-pdl-rmsnorm-linear)）<br>· 沐曦 & AMD：沐曦 C550 注意力核提速 **`10.27×`**；AMD `MI325X` 长文数值误差大降 **`45×`**（[`openkda-multi-backend`](https://github.com/zabr1314/openkda-multi-backend)） |
| **国产芯片推理引擎**<br><sub>单卡极限 · 老卡救活</sub> | 把最新旗舰大模型塞进受限国产卡，把并发吞吐和单流速度压榨到极致 | · **单卡昇腾 910C**：`Qwen4-35B` 高并发纯解码 **`3,222.5 tok/s`** / 投机解码峰 **`153.8 tok/s`**（[`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)）；`Qwen3.5-9B` 峰 **`196.4 tok/s`**，快过官方量化 **`1.89×`**（[`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)）；`SenseNova-Loop-9B` **`2.3×–3.2×`**、`Inkling-2-Mini` 省显存 **`22.75 GB`**<br>· **存量 8×昇腾 910B3**：不升老底座，220B 大模型 **4 卡** JSON/数学单流反超公开 8 卡标杆 **`+14.5% / +11.6%`**，同配置高并发 **`2.00×`**，多副本稳态 **`1,317 tok/s`**<br>· **单卡沐曦 C550（64 GB）**：将 105 GB 爆卡 35B 压进单卡（~20 GB），16 路并发纯解码 **`480.8 tok/s`**（含首字端到端 **`285.3 tok/s`**） |
| **顶流开源基础设施**<br><sub>存储 · 框架 · 新芯 · 编译器</sub> | 直接给头部大模型与国产芯片核心主仓排雷、补性能短板、打通新一代硬件 | · 累计 **`33` 笔主线合入**：覆盖 **DeepSeek [`3FS`](https://github.com/deepseek-ai/3FS/pull/554)**、**华为 `CANN`**（含新一代 Ascend 950 双代真机合入 [`catlass`](https://gitcode.com/cann/catlass/pull/2481) / [`ops-cv`](https://gitcode.com/cann/ops-cv/pull/4097)）、**`tile-ai`**（18 笔）、**智源 `FlagOS`**（4 笔）、**`fla-org`**（融合核实测 **`52×–81×`**）等<br>· 向昇腾编译器主线提交多项底层崩溃与硬件异常的独立源码级复现 |

---

### 核心拆解

#### 01 · 大模型预训练：算法机理 + 步数极限

- **定位并打穿输出头瓶颈（[`DualPolarMuon`](https://github.com/zabr1314/DualPolarMuon)）**：通过 128 场 A100 控制变量实验与精确反事实探针，发现新一代优化器 Muon 在标准训练设置下存在严重的输出头欠步进问题；提出无需昂贵矩阵分解的双极前调理方案，在 1.3B MoE 与 400M Dense 模型上均取得大幅收益，并顺手揪出导致底层矩阵乘法退化的隐蔽精度坑，将训练吞吐最高拉升 **`2.82×`**。
- **冲击开源预训练步数纪录（`modded-nanogpt`）**：在公开基准 Track 3 上，经过多代二阶优化与调度迭代，从 [`#425`](https://github.com/KellerJordan/modded-nanogpt/pull/425)（`2,300` 步）推进至 [`#429`](https://github.com/KellerJordan/modded-nanogpt/pull/429)（16 组 H100 随机种子稳定 **`2,275` 步**达标，较官方纪录少跑 **`415` 步**，收尾阶段提速 **`21.8%`**）。

<details>
<summary>展开查看：DualPolarMuon 跨架构实测图（154M–1.334B MoE & 150M–400M Dense）</summary>

| 跨架构实测总览 | Dense vs MoE 收益放大 |
|---|---|
| <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig1_head_bottleneck_and_scaling.png" width="420" /> | <img src="https://raw.githubusercontent.com/zabr1314/DualPolarMuon/main/assets/fig4_dense_vs_moe_and_pareto.png" width="420" /> |

</details>

---

#### 02 · 跨芯片底层算子：从英伟达全球榜首到国产卡裸金属突破

- **不挑芯片，只认硬件物理**：用同一套多智能体闭环，先在英伟达四代 GPU 公开赛拿下 **GPU MODE 峰值 `16/32` 全球榜首**，再把方法直接搬到国产芯片战场——几天内带 AI 军团打上 **华为昇腾 S10 算子大赛全国 `#31`（`400.28` 分）**。
- **挖到官方库没挖透的底层潜能**：在昇腾 910C 上重写底层矩阵与 256 专家 MoE 融合核（核心场景达官方库 **`6.40×`**，硬件计数器确认零 CPU 回退，带动 35B 整网实测净提速 **`+16.5%`**）；在 910B4 上用双流调度 **`75/75`** 完胜官方原生融合路径，定位出硬件融合的固定发射开销；在沐曦 C550 与 AMD 显卡上同样靠贴近片上缓存与数值稳定性重写，分别打出 **`10.27×`** 提速与 **`45×`** 误差压降。

---

#### 03 · 国产芯片极限推理：单卡装大模型、老卡跑出新卡速度

<p align="center">
  <img src="assets/domestic_chip_inference_overview.png" alt="国产芯片极限推理实测总览" width="100%" />
</p>

- **榨干单卡显存与吞吐**：在 64 GB 沐曦 C550 单卡上塞进原版需要 105 GB 的 Qwen4-35B，16 路并发纯解码 **`480.8 tok/s`**（含首字端到端 **`285.3 tok/s`**），立省一半硬件；在单卡昇腾 910C 上自研双开源引擎 [`qwen4-35b-a3b-ascend`](https://github.com/zabr1314/qwen4-35b-a3b-ascend)（`3,222.5 tok/s`）与 [`ascend-spec-gdn`](https://github.com/zabr1314/ascend-spec-gdn)（`196.4 tok/s`，配套发布 [ModelScope](https://modelscope.cn/models/zabr1314/Qwen3.5-9B-W8A8-Dynamic-Ascend) / [Hugging Face](https://huggingface.co/zabr/Qwen3.5-9B-W8A8-Dynamic-Ascend) 量化权重），并同步跑通 `SenseNova-Loop-9B` 与 `Inkling-2-Mini`。
- **救活存量老算力**：在不升级旧软件底座的 8×昇腾 910B3 上跑 220B 大模型，仅用 **4 卡**就在 JSON 与数学单流场景反超公开 8 卡标杆（**`+14.5% / +11.6%`**），8 卡同配置高并发翻倍（**`2.00×`**），多副本稳态吞吐达 **`1,317 tok/s`**。

---

#### 04 · 33 笔顶流开源主线合入

已向 **DeepSeek、Meta PyTorch、华为 CANN（含新一代 Ascend 950 双代真机）、阿里 QwenLM、字节 verl、智源 FlagOS、`tile-ai`、`fla-org`** 等一线开源项目合入 **`33` 笔**主线代码，覆盖分布式存储、大模型训练框架、跨芯片算子库与编译器底层修复。

<details>
<summary>展开查看：全部 33 笔主线合入完整链接</summary>

- **DeepSeek（1）**：[`3FS#554`](https://github.com/deepseek-ai/3FS/pull/554)
- **华为 CANN（5）**：[`catlass!2481`](https://gitcode.com/cann/catlass/pull/2481), [`ops-cv!4097`](https://gitcode.com/cann/ops-cv/pull/4097), [`cann-local-lm!397`](https://gitcode.com/cann/cann-local-lm/pull/397), [`ops-nn!21691`](https://gitcode.com/cann/ops-nn/pull/21691), [`cannbot-knowledge!420`](https://gitcode.com/cann/cannbot-knowledge/pull/420)
- **tile-ai（18）**：`TileFoundry`（[`#439`](https://github.com/tile-ai/TileFoundry/pull/439), [`#440`](https://github.com/tile-ai/TileFoundry/pull/440), [`#445`](https://github.com/tile-ai/TileFoundry/pull/445), [`#449`](https://github.com/tile-ai/TileFoundry/pull/449), [`#469`](https://github.com/tile-ai/TileFoundry/pull/469)）· `TileOPs`（[`#3486`](https://github.com/tile-ai/TileOPs/pull/3486), [`#3488`](https://github.com/tile-ai/TileOPs/pull/3488), [`#3490`](https://github.com/tile-ai/TileOPs/pull/3490), [`#3494`](https://github.com/tile-ai/TileOPs/pull/3494), [`#3497`](https://github.com/tile-ai/TileOPs/pull/3497), [`#3498`](https://github.com/tile-ai/TileOPs/pull/3498), [`#3505`](https://github.com/tile-ai/TileOPs/pull/3505), [`#3512`](https://github.com/tile-ai/TileOPs/pull/3512), [`#3514`](https://github.com/tile-ai/TileOPs/pull/3514), [`#3516`](https://github.com/tile-ai/TileOPs/pull/3516), [`#3517`](https://github.com/tile-ai/TileOPs/pull/3517), [`#3519`](https://github.com/tile-ai/TileOPs/pull/3519), [`#3538`](https://github.com/tile-ai/TileOPs/pull/3538)）
- **智源 FlagOS（4）**：[`FlagGems-sglang#514`](https://github.com/flagos-ai/FlagGems-sglang/pull/514), [`#515`](https://github.com/flagos-ai/FlagGems-sglang/pull/515), [`FlagMega#42`](https://github.com/flagos-ai/FlagMega/pull/42), [`#43`](https://github.com/flagos-ai/FlagMega/pull/43)
- **PyTorch / FLA / QwenLM / verl（5）**：[`torchtitan#7019`](https://github.com/pytorch/torchtitan/pull/7019), [`#7020`](https://github.com/pytorch/torchtitan/pull/7020), [`fla#2365`](https://github.com/fla-org/flash-linear-attention/pull/2365), [`FlashQLA#76`](https://github.com/QwenLM/FlashQLA/pull/76), [`verl#9526`](https://github.com/verl-project/verl/pull/9526)

</details>

---

### 文章与联系

- **技术笔记**：知乎（[国产算力实战](https://zhuanlan.zhihu.com/p/2120897335303722016) · [昇腾 910B4 深挖](https://zhuanlan.zhihu.com/p/2119447427690280279)）· 昇腾社区（[Qwen4-35B 推理](https://www.hiascend.com/developer/blog/details/02241233825475487248) · [Qwen3.5-9B 量化](https://www.hiascend.com/developer/blog/details/02242233900818075277)）· [稀土掘金](https://juejin.cn/post/7723180993548779556)
- **直接交流**：[`yulin@yuyuanaigc.com`](mailto:yulin@yuyuanaigc.com) · 微信 `Relieved__Nostalgia` · X [@Gprofessor516](https://x.com/Gprofessor516)
