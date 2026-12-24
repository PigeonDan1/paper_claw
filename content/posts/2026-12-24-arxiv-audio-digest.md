<div align="center">

# 📰 Paper Claw

**2026-12-24**

</div>

---

## 📊 今日速览

| 指标 | 数值 |
|:---|:---|
| ⏰ 时间窗口 | 2026-12-23 14:40:05 CST → 2026-12-24 14:51:02 CST |
| 📄 论文总数 | **3** 篇 |

### 分类统计

- **Speech LLM**: 0 篇
- **ASR**: 2 篇
- **TTS**: 0 篇
- **Enhancement**: 0 篇
- **SLU**: 0 篇
- **Paralinguistics**: 1 篇
- **Audio**: 0 篇

> 💡 今日共收录 3 篇新论文，主要分布在 ASR 2, Paralinguistics 1。
> 📈 整体上以方法改进、跨模态建模和系统化评测为主，适合按分类快速筛选当天值得细读的论文。

---

## 🏷️ Speech LLM

> 📭 今日该分类暂无新论文。

---
## 🏷️ ASR

### 1. NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents

👤 **作者**: NextDuplex Team, Zheqian Chen, Jiaqiang Hong, Zhicheng Huang, Xinghua Jiang, Yuanyang Jin, Dongsen Liu, Qing Sun, Sitao Tan, Chenye Wang, Zetian Wang, Xi Wu, Luyao Yin, Yue Yuan, Zheyu Zhang, Wangda Zhu
🔗 **来源**: [https://arxiv.org/abs/2612.39541v1](https://arxiv.org/abs/2612.39541v1)

**摘要**
> Telephone customer-service agents operate over narrowband channels with background bystander speech, mid-utterance pauses, overlapping turns, and strict real-time latency budgets. Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulations diverge once two agents respond differently, preventing matched turn-level comparisons. We present NextDuplex, a three-tier benchmark for Chinese contact-center voice agents. Tier P1 benchmarks nine standalone tasks spanning target-speaker voice activity detection (VAD), automatic speech recognition (ASR), causal stereo turn control, audio and reference-text knowledge-base (KB) retrieval, text-based tool calling, and post-call form extraction and disposition classification. Tier P2 uses 300 fixed-prefix, two-track audio probes across Pause & Turn-End, Overlap & Barge-In, and Tool & KB Grounding suites under a unified 1.5 s real-time telephony budget to compare live decisions under identical context. Tier P3 evaluates 120 multi-turn episodes (five domains x six archetypes x four controlled stress variants) in a three-view sandbox pairing an empirical caller simulator, a virtual user phone, and four-gate verification (State, Safety, Stream, and Speech gates) across cascaded (P1-P3), end-to-end speech (P2-P3), and specialized full-duplex voice agents. Across 30+ P1 models and 3,240 live P2/P3 trials, we release de-identified P1 splits and standardized, oracle-verified P2/P3 suites that expose the telephony latency-reliability-duplex trade-off.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音识别」方向，核心任务由题目《NextDuplex: A Three-Tier Benchmark for Real-World Chinese Contact-Center Voice Agents》所界定。 从摘要看，作者主要围绕 automatic speech recognition 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Isolated module tests miss real-time cross-module interactions, while adaptive multi-turn simulations diverge once two agents respond differently, preventing matched turn-level comparisons. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：automatic speech recognition。 |

---
### 2. Improving Speech Recognition with Deep Cross-Layer Attention and Encoder Looping

👤 **作者**: Amit Kumar Singh Yadav, Kratika Bhagtani, Robert Xu
🔗 **来源**: [https://arxiv.org/abs/2612.39586v1](https://arxiv.org/abs/2612.39586v1)

**摘要**
> In Transformer- and Conformer-based speech recognition models, each encoder block processes the output of the preceding block. When a speaker is far from the microphone, or speaking in a noisy environment, subtle acoustic features are important for recognizing the speech. We show that these frame-level acoustic features are, on average, harder to predict from the last encoder block than from the first. To address this, we propose Deep Cross-Layer Attention (DCA) to give later blocks access to speech features from earlier blocks. We also introduce Looping to repeat the last few encoder blocks when the model is uncertain about its predictions. We apply our method to eight open-weight speech recognition models: Whisper-v3-Turbo, Distil-Whisper-3.5, Parakeet-TDT-0.6B, Qwen3-ASR-0.6B, Cohere-Transcribe-2.0, Musci-Qwen-2B, TheStageAI's Whisper-Turbo and Oruk-Fourier-2B. We evaluate these models on ten public test sets from the Hugging Face OpenASR benchmark. On the seven standard test sets, our selected configurations reduce the average word error rate (WER) by 0.14 to 2.66 percentage points for six of the eight models. On far-field speech from Treble10 with added background noise at a signal-to-noise ratio of 5 dB, WER decreases for all eight models, with an average reduction of 2.72 percentage points.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音识别」方向，核心任务由题目《Improving Speech Recognition with Deep Cross-Layer Attention and Encoder Looping》所界定。 从摘要看，作者主要围绕 conformer、whisper 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：We show that these frame-level acoustic features are, on average, harder to predict from the last encoder block than from the first. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：conformer, whisper。 |

---
## 🏷️ TTS

> 📭 今日该分类暂无新论文。

---
## 🏷️ Enhancement

> 📭 今日该分类暂无新论文。

---
## 🏷️ SLU

> 📭 今日该分类暂无新论文。

---
## 🏷️ Paralinguistics

### 1. Interpretable Speaker Verification via a Structured Speaker World Model

👤 **作者**: Yang Liu, Florian Pinel, Li Wan, Ming Sun, Ankur Bansal, Surya Appini, Yiteng Huang, Yong Xu, Yangyang Shi, Saurabh Adya, Florian Metze, Ahmed Aly
🔗 **来源**: [https://arxiv.org/abs/2612.39660v1](https://arxiv.org/abs/2612.39660v1)

**摘要**
> Speaker verification (SV) typically compresses an utterance into a discriminative embedding, providing limited access to the speech factors and temporal structure underlying the representation. We instead formulate SV through a structured speaker world model, where frozen self-supervised speech observations are mapped to speaker-, content-, and environment-oriented latent states whose temporal evolution is explicitly predicted. To promote factor selectivity without directly supervising latent semantics, we introduce a controlled-pair objective that varies speaker, linguistic content, or acoustic condition while holding the other factors fixed. A layer-wise analysis of WavLM-large first reveals substantial variation in speaker discriminability, with layer 2 yielding 4.04% EER compared with 13.50% at the final layer. Post-hoc probes show particularly strong speaker separation: the speaker state achieves 99.9% speaker-probe accuracy with nearly zero probe-accessible phonetic and environment information, while content and environment remain partially entangled. Controlled-pair regularization reduces LibriSpeech EER from 1.18% to 0.55%. Moreover, the learned speaker-state prediction residual transfers to zero-shot speaker change detection (SCD), achieving 0.451 F1 on the AMI test set with a 0.5 s collar, compared with 0.340 for a matched embedding-based signal. These results show that structured predictive modeling with controlled factor variation can expose differentiated latent structure, improve speaker verification, and provide reusable speaker dynamics.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「副语言学」方向，核心任务由题目《Interpretable Speaker Verification via a Structured Speaker World Model》所界定。 从摘要看，作者主要围绕 speaker verification 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Post-hoc probes show particularly strong speaker separation: the speaker state achieves 99.9% speaker-probe accuracy with nearly zero probe-accessible phonetic and environment information, while content and environment remain partially entangled. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：speaker verification。 |

---
## 🏷️ Audio

> 📭 今日该分类暂无新论文。

---

<div align="center">

*Generated by [Paper Claw](https://github.com/yourusername/paper_claw)*

</div>
