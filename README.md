# AI & 具身智能大模型架构分析库

本仓库致力于深度拆解和分析当前最前沿的生成式 AI 与物理世界交互（具身智能）模型，从顶层数据流到核心算子维度细节，白盒化梳理前向、推理及系统级芯片架构需求。

---

## 📂 领域模型索引

### 🤖 具身智能 (Embodied AI / VLA / WAM)

| 模型名称 | 发布年月 | 研发机构 | 模型规格/参数量 | 支持的功能/应用场景 | 核心架构特征与技术栈 | 架构分析报告 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **OpenPi (π₀ / π₀.₅)** | 2024年10月 | Physical Intelligence | ~2.9B (2.6B VLM + 311M 专家) | 机械臂闭环轨迹控制、多摄像头RGB图像融合动作采样、Flow-matching 去噪 | Dual-Backbone, Co-Attention, Flow-Matching, adaRMSNorm, ViT, VLA | [👉 架构分析报告](https://raw.githack.com/ChunLLee/multimodal-model-architecture-algorithm-analysis/main/%E5%85%B7%E8%BA%AB%E6%99%BA%E8%83%BD/openpi.html) |

### 🎵 音频生成 (Audio Generation / Music)

| 模型名称 | 发布年月 | 研发机构 | 模型规格/参数量 | 支持的功能/应用场景 | 核心架构特征与技术栈 | 架构分析报告 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **ACE Music V1 Flash** | 2026年12月 | ACE Music Team | ~4B (2B LM + 2B DiT) | 长音频音乐端到端生成、流式立体声渲染、可交互编辑乐谱 | Looped-Transformer, Flow-Matching, DiT, SnakeBeta, Audio-Decoder | [👉 架构分析报告](https://raw.githack.com/ChunLLee/multimodal-model-architecture-algorithm-analysis/main/%E9%9F%B3%E9%A2%91%E7%94%9F%E6%88%90/ace_music_v1_flash.html) |

### 🎬 视频生成 (Video Generation / Diffusion)

| 模型名称 | 发布年月 | 研发机构 | 模型规格/参数量 | 支持的功能/应用场景 | 核心架构特征与技术栈 | 架构分析报告 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **MiniMax H3** | 2024年12月 | MiniMax (名之境) | ~33B (激活 20B) | 全模态上下文联合输入、高保真2K音视频生成、超低延迟无缝立体声重建 | 3D-Causal-CNN, ViT3D-Decoder, MM-RoPE, Flow-Matching, VLA | [👉 架构分析报告](https://raw.githack.com/ChunLLee/multimodal-model-architecture-algorithm-analysis/main/%E8%A7%86%E9%A2%91%E7%94%9F%E6%88%90/minimax_h3.html) |
| **MAGI-2** | 2026年02月 | SandAI | 超大规模稀疏 MoE (256专家) | 全参考时空高维图像生成、流匹配去噪、超大规模视频渲染 | Multi-Head-MoE, MHC-Modulation, Sink-Attention, Snake-Activation | [👉 架构分析报告](https://raw.githack.com/ChunLLee/multimodal-model-architecture-algorithm-analysis/main/%E8%A7%86%E9%A2%91%E7%94%9F%E6%88%90/magi_2.html) |
| **Sora (等效分析)** | 2024年02月 | OpenAI | *待评估* | 高保真物理仿真长视频生成、镜头连贯去噪 | DiT (Diffusion Transformer), Space-Time Latent Patches, VAE | *⌛ 待整理补入* |

### 💬 大语言模型 (Large Language Models)

| 模型名称 | 发布年月 | 研发机构 | 模型规格/参数量 | 支持的功能/应用场景 | 核心架构特征与技术栈 | 架构分析报告 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **DeepSeek-V3** | 2024年12月 | DeepSeek (深度求索) | 671B (激活 37B) | 高吞吐多轮对话推理、代码/逻辑生成、复杂工程解答 | Multi-head Latent Attention (MLA), DeepSeekMoE, DualPipe, FP8, RoPE | *⌛ 待整理补入* |

---

## 🛠️ 项目结构

```bash
.
├── README.md               # 项目大类索引及主导航 (Markdown 格式)
├── index.html              # HTML 格式的静态索引首页
├── 具身智能/
│   └── openpi.html         # OpenPi (π₀ / π₀.₅) 架构拆解报告
├── 音频生成/
│   └── ace_music_v1_flash.html  # ACE Music V1 Flash 架构拆解报告
├── 视频生成/
│   ├── minimax_h3.html     # MiniMax H3 架构拆解报告
│   └── magi_2.html         # MAGI-2-preview 架构拆解报告
├── 量化/
└── 稀疏算子/
```

*点击模型名称对应的超链接，即可直接进入该模型的高级交互折叠式架构拆解大纲，获取伪代码、Mermaid 时序流、参数白盒矩阵维度、以及芯片加速设计分析。*
