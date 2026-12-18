<div align="center">

# 📰 Paper Claw

**2026-12-18**

</div>

---

## 📊 今日速览

| 指标 | 数值 |
|:---|:---|
| ⏰ 时间窗口 | 2026-12-17 14:42:54 CST → 2026-12-18 13:58:57 CST |
| 📄 论文总数 | **5** 篇 |

### 分类统计

- **Speech LLM**: 1 篇
- **ASR**: 0 篇
- **TTS**: 0 篇
- **Enhancement**: 0 篇
- **SLU**: 0 篇
- **Paralinguistics**: 0 篇
- **Audio**: 4 篇

> 💡 今日共收录 5 篇新论文，主要分布在 Speech LLM 1, Audio 4。
> 📈 整体上以方法改进、跨模态建模和系统化评测为主，适合按分类快速筛选当天值得细读的论文。

---

## 🏷️ Speech LLM

### 1. DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models

👤 **作者**: Jungwon Choi, Saehoon Kim, Byungseok Roh, Juho Lee
🔗 **来源**: [https://arxiv.org/abs/2612.29415v1](https://arxiv.org/abs/2612.29415v1)

**摘要**
> Full-duplex spoken dialogue models listen and speak at once, and every audio frame of both speakers appends key-value states to the cache, so its memory grows with elapsed session time, even during silence, rather than only with the amount of speech exchanged. We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. The cost of losing a token depends not only on its recency and accumulated attention but also on its content and on whether the token belongs to the user or to the agent. Eviction under a budget can also leave the model taking the turn while the reply loses its content, a failure that the next-token loss tracks poorly because the loss scores a given reply token by token rather than the reply that the model generates under eviction. We propose DuplexKV, a lightweight $L_0$-Gate trained jointly with the backbone under a fixed cache budget with an $L_0$-regularized objective and combined with attention and recency at inference, together with Judged Eviction Tuning (JET), which tunes the gate on an LLM judge's verdicts about the replies the model generates. On the user interruption task of Full-Duplex-Bench, DuplexKV with JET attains the highest judge score among prior eviction policies on both backbones even at small budgets, responding to almost every interruption, and its advantage grows as conversations become longer.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音大模型」方向，核心任务由题目《DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models》所界定。 从摘要看，作者主要围绕 spoken dialogue 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：We first analyze what this cache holds on two full-duplex models, MiniCPM-o 4.5 and Raon-SpeechChat. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：spoken dialogue。 |

---
## 🏷️ ASR

> 📭 今日该分类暂无新论文。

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

> 📭 今日该分类暂无新论文。

---
## 🏷️ Audio

### 1. Chao Phraya ASR: Open Thai and Isan Speech Recognition from Public Data

👤 **作者**: Phurinat Polasa, Thanapon Thanadunpremdet, Pattarapol Vanitchayakitpaiboon, Phatthanasak Kraiduang, Kritpawit Soongswang, Narabodee Rodjananant, Saksorn Ruangtanusak
🔗 **来源**: [https://arxiv.org/abs/2612.28904v1](https://arxiv.org/abs/2612.28904v1)

**摘要**
> We describe Chao Phraya ASR, a 618M-parameter speech recogniser for Thai. It is obtained by fine-tuning Pathumma ASR RNNT 0.6B, an open Thai transducer, on 15,074 hours of public speech, most of which comes without a human transcript. Web and machine labels are kept when they agree with a teacher model or replaced when two teachers agree, and the spelling of a few frequent colloquial words is unified. The released weights interpolate between the starting and the fine-tuned model, with the interpolation weight chosen on development data. With greedy decoding the model reaches a weighted character error rate (CER) of 12.80% on six public Thai test sets, against 14.55% for the starting model and 13.47% for VISAI OpenSpeech with beam search under the same scoring. Most of the improvement is on meeting speech and Isan dialect. On Isan, whose test speakers also appear in the training split we use, the CER falls from 7.44% to 4.83%; our Isan training labels use standard Thai spelling, and scored against that spelling the CER would be 2.33%. Human-labelled recordings alone (2,354 hours, 885 of them Thai) already bring the weighted CER down to 13.03%; the machine-labelled ones help mainly on online video, and unifying the spelling has no measurable effect on the weighted CER. A second run of the full recipe gives 12.82%. Fine-tuning took 16 GPU-hours on H200 GPUs, whereas an earlier model that we trained from a multilingual checkpoint without Thai used about 130 GPU-hours and reached 13.93%. The Thai ASR Leaderboard has since evaluated the model, including its private lecture set, and ranks it 11th of 62 systems and third among the open ones. Far-field meetings remain difficult at 44.11% CER. A 110M-parameter version for CPUs reaches 14.77%. We also document our search for test-set overlap and the test results that were known to us during development.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Chao Phraya ASR: Open Thai and Isan Speech Recognition from Public Data》所界定。 从摘要看，作者主要围绕 chao、phraya、open 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Most of the improvement is on meeting speech and Isan dialect. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：chao, phraya, open。 |

---
### 2. Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech

👤 **作者**: Project Alicization Team, Xiangxiang Ji, Chang Zeng, Xuan Shi, Junqing Ma, Chuanbo Hua, Xuehao Yang, Jun Liu, Xiaolong Lin
🔗 **来源**: [https://arxiv.org/abs/2612.28911v1](https://arxiv.org/abs/2612.28911v1)

**摘要**
> Full-duplex voice agents need sub-second interruption handling alongside multi-second reasoning and tool use. Project Alicization implements ALICE, a modular voice runtime that drafts speech speculatively, holds external writes until the user yields the floor, and delegates longer jobs to Claude Code or Codex over the Agent Client Protocol (ACP). On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest reported scores on interruption response (90.5%), disfluent tool pass@1 (72.0%), and live dialogue (4.212/5, official Gemini-2.5-Flash judge), with 0.589 s p50 first audio on answered turns. With thinking on, it scores 96.4% on Big-Bench Audio. Swapping in the DeepSeek API for one submitted trial averages 83.4% across domains on all 278 $τ$-Voice v1 tasks. Offline, adding a Qwen3-Omni-30B-A3B-Instruct branch (ALICE-Omni) averages 74.3% across MMAU, MMAR, and MMSU and reaches 52.2% on AudioMC. ALICE Memory Fast runs on CPU with zero online LLM calls (26.5 ms p50), reaching 77.08% on LoCoMo10 with GPT-4o-mini and 81.23% with GPT-4.1-mini. In live trials, ALICE passes all 40 proactive cases compared with 45.0% for a matched ablation. ALICE TTS raises trilingual emotion2vec+ accuracy from 5.0-17.9% to 68.1-82.1% and lifts Chinese and English CV3-Eval Omni emotion accuracy by 12.7 and 8.7 pp, keeping untagged cloning similarity within 0.005 of stock. The Apache-2.0 runtime is on GitHub (https://github.com/kkcc-1/Alicization) and non-commercial speech weights are on Hugging Face (https://huggingface.co/kkcc-x/Alice-Live).

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Project Alicization Technical Report: Building ALICE, a Modular Full-Duplex AI Companion with Long-Term Memory and Expressive Speech》所界定。 从摘要看，作者主要围绕 project、alicization、technical 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：On Full-Duplex-Bench (FDB v1-v3), ALICE-Live achieves the highest reported scores on interruption response (90.5%), disfluent tool pass@1 (72.0%), and live dialogue (4.212/5, official Gemini-2.5-Flash judge), with 0.589 s p50 first audio on answered turns. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：project, alicization, technical。 |

---
### 3. SelFoley: Turning Audio-Conditioned Video-to-Audio Models into Text-Guided Source Selectors

👤 **作者**: HaeJun Yoo, Danni Shen, Gwangwoong Park, Doeun Jeong, Insung Lee, Taeyoung Jeong, Myoung-Wan Koo, Du-Seong Chang
🔗 **来源**: [https://arxiv.org/abs/2612.28992v1](https://arxiv.org/abs/2612.28992v1)

**摘要**
> A silent video of a basketball game suggests several sounds. How can a generator produce the whistle without the crowd or the bouncing ball? We find that ControlFoley already makes this choice when given an isolated audio reference. Swapping the content and timbre inputs independently shows that the content input controls which source dominates. We train a 1.31M-parameter adapter, the Clean Source Isolation Operator (CSIO), to predict that input from a caption using human-audited stems from StemFoleyDB-3.3K. The generator stays frozen. At inference, SelFoley needs only a silent video and a caption, and strengthens visual guidance early in sampling to improve timing. On 113 targets in 50 natural scenes, SelFoley selects the requested source in 78.76% of cases under M2D-CLAP TargetSel, compared with 51.33% for official SelVA. On 20 separate scenes, 18 listeners rate SelFoley higher for suppressing other sounds (3.30 vs. 1.98 out of 5), but lower for synchronization and naturalness. Predicting the native reference condition also improves selection on two other frozen generators, although the extra isolation losses show a clear benefit only on ControlFoley.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《SelFoley: Turning Audio-Conditioned Video-to-Audio Models into Text-Guided Source Selectors》所界定。 从摘要看，作者主要围绕 selfoley、turning、audio-conditioned 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Swapping the content and timbre inputs independently shows that the content input controls which source dominates. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：selfoley, turning, audio-conditioned。 |

---
### 4. Muguet: Precise Audio Editing - Change What You Want, Preserve the Rest

👤 **作者**: Hao Liang, Shangyue Jia, Xu Shen, Shiyu Lou, Siyu Chen, Jingru Ma, Enze Zhao, Wenhao Li, Lijian Yang, Yike Zhu, Jingbin Hu, Huakang Chen, Xupeng Liu, Yunxiang Chen, Houdun Liu, Su Feng, Lei Xie, Liumeng Xue
🔗 **来源**: [https://arxiv.org/abs/2612.29252v1](https://arxiv.org/abs/2612.29252v1)

**摘要**
> A key challenge in audio editing is to accurately follow natural-language instructions while preserving the content and acoustic attributes of non-target audio. To address this challenge, we propose Muguet, an audio editing system that combines supervised fine-tuning with reinforcement learning guided by fine-grained rubrics. In the ICASSP 2027 Audio Editing Challenge, Muguet achieves an exact match rate of 21.13%, ranking second in the single-model track. Demos are available at https://muguet-audio.github.io/.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Muguet: Precise Audio Editing - Change What You Want, Preserve the Rest》所界定。 从摘要看，作者主要围绕 muguet、precise、audio 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：In the ICASSP 2027 Audio Editing Challenge, Muguet achieves an exact match rate of 21.13%, ranking second in the single-model track. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性高。摘要结构较直白，问题、方法和结果都比较容易定位。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：muguet, precise, audio。 |

---

<div align="center">

*Generated by [Paper Claw](https://github.com/yourusername/paper_claw)*

</div>
