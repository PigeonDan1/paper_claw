<div align="center">

# 📰 Paper Claw

**2026-12-23**

</div>

---

## 📊 今日速览

| 指标 | 数值 |
|:---|:---|
| ⏰ 时间窗口 | 2026-12-22 15:07:04 CST → 2026-12-23 14:40:05 CST |
| 📄 论文总数 | **8** 篇 |

### 分类统计

- **Speech LLM**: 0 篇
- **ASR**: 2 篇
- **TTS**: 0 篇
- **Enhancement**: 2 篇
- **SLU**: 0 篇
- **Paralinguistics**: 1 篇
- **Audio**: 3 篇

> 💡 今日共收录 8 篇新论文，主要分布在 ASR 2, Enhancement 2, Paralinguistics 1, Audio 3。
> 📈 整体上以方法改进、跨模态建模和系统化评测为主，适合按分类快速筛选当天值得细读的论文。

---

## 🏷️ Speech LLM

> 📭 今日该分类暂无新论文。

---
## 🏷️ ASR

### 1. dots.scribe Technical Report

👤 **作者**: Yufeng Ma, Jing Peng, Junfeng Tian, Da Zheng, Bohan Li, Hankun Wang, Shi Lian, Changtao Li, Chiyang Zeng, Yun Xing, Yun Tian, La Mi, Hongye Luan, Colin Zhang, Shuai Wang, Kai Yu
🔗 **来源**: [https://arxiv.org/abs/2612.37240v1](https://arxiv.org/abs/2612.37240v1)

**摘要**
> Real-world multi-party speech transcription requires jointly determining who spoke, what was said, and when across natural conversations with frequent speaker turns, heavy overlapping speech, and varying durations. We present dots.scribe, a unified end-to-end bilingual (English and Chinese) speaker-attributed ASR (SA-ASR) model fine-tuned from Qwen3-Omni-30B-A3B-Instruct, coupling a 0.65B audio tower with a 30B-parameter (3B active) Mixture-of-Experts (MoE) language model. Primarily targeting 2-8 speaker conversations, dots.scribe processes recordings in a single inference pass without sliding windows and extrapolates to 12+ speakers and an estimated 25-30 minutes within its 64K token context. We introduce interleaved decimal timestamps for accurate temporal grounding without vocabulary expansion, and post-train the MoE language model with GSPO-token stabilized by Rollout Routing Replay (R3) and truncated importance correction (IcePOP). To expose overlap avoidance in evaluation, we pair standard transcription and diarization metrics with frame-level overlap F1 (ovF1) and Sustained Overlap Recall at 0.6 s (SOR@0.6s). Evaluated single-pass on the official blind CHiME-8 NOTSOFAR-1 single-channel test set, dots.scribe reaches 23.25% tcpWER@5s and 5.43% DER@0.25s. Across six standardized bilingual meeting splits covering short (<=60 s) and long (~10 min) sessions on AMI, AliMeeting, and AISHELL-4, it achieves state-of-the-art joint transcription and diarization accuracy over open-weight and proprietary baselines. On a human-annotated out-of-domain test set spanning 18 conversational scenarios, it achieves the lowest diarization error and lowest English cpWER. Across every evaluated suite, dots.scribe obtains the highest suite-level ovF1 and overlap recall, demonstrating reliable resolution of heavy overlapping speech.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音识别」方向，核心任务由题目《dots.scribe Technical Report》所界定。 从摘要看，作者主要围绕 speech transcription 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Across six standardized bilingual meeting splits covering short (<=60 s) and long (~10 min) sessions on AMI, AliMeeting, and AISHELL-4, it achieves state-of-the-art joint transcription and diarization accuracy over open-weight and proprietary baselines. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：speech transcription。 |

---
### 2. TEA: Trusted Evaluation through Attestation for Verifiable Distributed Speech Model Benchmarking

👤 **作者**: Jing Peng, Lizheng Wang, Bowen Wang, Hanqi Li, Ruichen Sun, Yuncong Hu, Kai Yu
🔗 **来源**: [https://arxiv.org/abs/2612.37299v1](https://arxiv.org/abs/2612.37299v1)

**摘要**
> Speech model benchmarking includes model inference and result evaluation; fair comparison requires consistent constraints for both stages. Centralized execution provides strong control at substantial computation and integration cost; distributed execution scales more easily but generally lacks verifiable evidence that the prescribed benchmark procedure was followed. To address this gap, we introduce TEA, Trusted Evaluation through Attestation, a framework for verifiable distributed speech benchmarking. Using trusted execution environments rather than full-pipeline cryptographic proving, TEA binds the benchmark configuration, raw outputs, and score to an attested run covering model inference and result evaluation, providing verifiable execution provenance. Experiments with the Whisper tiny.en prototype demonstrate detection of unauthorized changes and a 17.68% runtime overhead with unchanged WER. Controlled variations on Whisper tiny.en compare agent assessments with full-set impact categories, while experiments on Whisper small and Qwen3-ASR-0.6B examine cross-model sensitivity.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音识别」方向，核心任务由题目《TEA: Trusted Evaluation through Attestation for Verifiable Distributed Speech Model Benchmarking》所界定。 从摘要看，作者主要围绕 whisper 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Experiments with the Whisper tiny.en prototype demonstrate detection of unauthorized changes and a 17.68% runtime overhead with unchanged WER. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：whisper。 |

---
## 🏷️ TTS

> 📭 今日该分类暂无新论文。

---
## 🏷️ Enhancement

### 1. Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech

👤 **作者**: Pritish Chandna, Jordi Janer
🔗 **来源**: [https://arxiv.org/abs/2612.37452v1](https://arxiv.org/abs/2612.37452v1)

**摘要**
> Speech denoising is an active field of research with several data driven models being published in the recent years. Indeed, the field also has high commercial application as well with the increase in online communication in both professional and personal domains. Depending on the domain, the nature of the communication can be more emotive, with spontaneous shouts or laughter, or it could be more narrative as in a business meeting. While the state of the art in speech denoising has seen remarkable leaps in the last few years, the data used for training the models is usually narrative in nature and as such, one of the most common failing point of denoising systems is with spontaenous speech. A common issue is that the denoisers generally remove long bursts of shouting, laughter, singing among other non-speech vocal sounds. To alleviate this problem we propose to leverage an anonymous opt-in user data collection to finetune and train some of the state-of-the-art denosing models and demonstrate that domain specific anonymzed data can be used to improve the performance of generalized data driven models.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音增强」方向，核心任务由题目《Leveraging Anonymized Domain Specific Data To Improve Denoising in Spontaneous Speech》所界定。 从摘要看，作者主要围绕 speech denoising 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：To alleviate this problem we propose to leverage an anonymous opt-in user data collection to finetune and train some of the state-of-the-art denosing models and demonstrate that domain specific anonymzed data can be used to improve the performance of generalized data driven models. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：speech denoising。 |

---
### 2. AnyEnhance2: Controlling Generative Freedom for Faithful and Universal Audio Restoration

👤 **作者**: Junan Zhang, Chong Jing, Jing Yang, Yingda Shen, Yuancheng Wang, Fan Fan, Zhizheng Wu
🔗 **来源**: [https://arxiv.org/abs/2612.37562v1](https://arxiv.org/abs/2612.37562v1)

**摘要**
> Universal audio restoration aims to recover speech, singing, and music from diverse and compounded degradations with a single model. Generative models suit this goal because they synthesize clean content rather than simply filtering the degraded input, but this creative freedom can also produce hallucinations: plausible-sounding output unsupported by the original signal, so controlling how far generation departs from the input is essential. Two standard mechanisms govern this freedom: reward-based post-training refines the model toward perceptual quality targets, and inference-time guidance steers each sample toward the observed condition. As commonly implemented, each has a specific weakness that we address. Uniform reward optimization pushes every audio domain equally hard, so a domain that has saturated continues to receive noisy updates that degrade held-out quality; Headroom-Anchored RL instead tracks each domain on its own and, once reward signals become unreliable, shifts that domain back toward a stable supervised target. Classifier-free guidance (CFG) steers away from a null reference that discards the degraded input, the very evidence that faithful restoration relies on; Condition-Swap Guidance (CSG) replaces that null reference with a permuted copy of the input's own conditioning segments-same content, wrong timing-giving a structurally aware direction that improves perceptual quality and content accuracy together. Combining both mechanisms, AnyEnhance2, a single 500M flow-matching model, raises the mean opinion score of degraded inputs from 2.55 to 4.12 across six test sets and achieves the best spectral-fidelity and aesthetic scores among compared music systems. CSG also transfers to a discrete-token speech enhancement model, showing it is not limited to diffusion guidance. Demo page: https://anyenhance2.netlify.app

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音增强」方向，核心任务由题目《AnyEnhance2: Controlling Generative Freedom for Faithful and Universal Audio Restoration》所界定。 从摘要看，作者主要围绕 speech enhancement 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Classifier-free guidance (CFG) steers away from a null reference that discards the degraded input, the very evidence that faithful restoration relies on; Condition-Swap Guidance (CSG) replaces that null reference with a permuted copy of the input's own conditioning segments-same content, wrong timing-giving a structurally aware direction that improves perceptual quality and content accuracy together. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：speech enhancement。 |

---
## 🏷️ SLU

> 📭 今日该分类暂无新论文。

---
## 🏷️ Paralinguistics

### 1. Cross-corpus prediction collapse in speech emotion recognition: a class-average shift, and what it implies for normalisation

👤 **作者**: Jie Dong, Mahdi Zareei
🔗 **来源**: [https://arxiv.org/abs/2612.37347v1](https://arxiv.org/abs/2612.37347v1)

**摘要**
> Cross-corpus transfer is central to speech emotion recognition: models trained on a few corpora must handle speech from other recording conditions, speakers and languages. A common failure is that models assign most utterances to one class; we call this collapse. Two accounts exist: either the class priors changed, which label-shift correction addresses, or the feature statistics shifted, which normalisation addresses. We split the target-source feature-mean difference exactly into a class-proportion part and a class-average shift. On 306 source-target pairs from 18 corpora in 8 languages and 22 model configurations, collapse is carried by the class-average shift, not by the class proportions. Correcting the priors does not remove it, while subtracting the mean of unlabelled utterances raises UAR in every configuration and nearly removes collapse with linear heads (+0.054 to +0.097 UAR). Added to source data, the mean shift alone recreates most collapses with linear heads.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「副语言学」方向，核心任务由题目《Cross-corpus prediction collapse in speech emotion recognition: a class-average shift, and what it implies for normalisation》所界定。 从摘要看，作者主要围绕 emotion recognition 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：A common failure is that models assign most utterances to one class; we call this collapse. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：emotion recognition。 |

---
## 🏷️ Audio

### 1. An end-to-end speech accent recognition method based on hybrid CTC/attention transformer ASR

👤 **作者**: Qiang Gao, Haiwei Wu, Yanqing Sun, Yitao Duan
🔗 **来源**: [https://arxiv.org/abs/2612.37259v1](https://arxiv.org/abs/2612.37259v1)

**摘要**
> This paper proposes a novel accent recognition system in the framework of a transformer-based end-to-end speech recognition system. To incorporate the pronunciation and linguistic knowledge into the network, we first pre-train an ASR model in a hybrid CTC/attention manner. Then, focusing on accent recognition, we extend the output token list by inserting accent labels to the transcripts and finetune the network parameters with an accented speech dataset. Our work is evaluated on the Interspeech 2020 Accented English Speech Recognition Challenge. Experiments show that our method achieves an accuracy of 72.39% on the test set and 80.98% on the development set, outperforming the baseline system by a very large margin. Our submitted system ranked second in the accent recognition task in the challenge.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《An end-to-end speech accent recognition method based on hybrid CTC/attention transformer ASR》所界定。 从摘要看，作者主要围绕 end-to-end、speech、accent 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Experiments show that our method achieves an accuracy of 72.39% on the test set and 80.98% on the development set, outperforming the baseline system by a very large margin. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性高。摘要结构较直白，问题、方法和结果都比较容易定位。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：end-to-end, speech, accent。 |

---
### 2. Evidence Grounding Without the Global Caution Shortcut

👤 **作者**: Leiyue Chen, Hailun Xu, Kun Xu, Kanchan Sarkar
🔗 **来源**: [https://arxiv.org/abs/2612.37616v1](https://arxiv.org/abs/2612.37616v1)

**摘要**
> Teaching models to answer with evidence and abstain without it should be simple, yet supervised fine-tuning (SFT) on minimal pairs still leaves them refusing answerables while missing omissions. Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines. We introduce WITNESS, factoring step-0 likelihood to preserve answer learning while replacing the pointwise gate with counterfactual and cross-question pooling at $1\times$ memory. Across three seeds against calibrated CE (plus Seed-42 DPO, GRPO, probes, full-FT, and 14B), WITNESS cuts multi-hop refusals $5$--$9\times$ and lifts low-FPR recall (Daily-Unk TPR@5% $35.3\% \to 50.6\%$; 7:1 MuSiQue $+8.2$ pp), trading $0.7$--$1.2$ pp AUROC ($6.3$--$6.5$ pp TPR@10%) on 1:1 SQuAD 2.0 before tying at 15:1.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Evidence Grounding Without the Global Caution Shortcut》所界定。 从摘要看，作者主要围绕 evidence、grounding、without 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Across three 7B backbones, we trace this to a global caution shortcut in cross-entropy (CE) from shared-context gradients; within-pair ranking cancels it by scattering question baselines. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：evidence, grounding, without。 |

---
### 3. LAST: Towards Unifying Voice Conversion and Speaker Anonymization Across Languages

👤 **作者**: Yudong Li, Junwen Qiu, Yingda Shen, Ruixiang Hang, Ruihai Jing, Zhizheng Wu
🔗 **来源**: [https://arxiv.org/abs/2612.37696v1](https://arxiv.org/abs/2612.37696v1)

**摘要**
> Speaker Anonymization (SA) and Voice Conversion (VC) are closely related forms of speaker-identity manipulation with distinct goals: SA makes speech unlinkable to the source speaker, whereas VC converts speech toward a target identity. This distinction matters in practice: although many SA methods are developed by adapting VC systems, a VC model with strong target-speaker similarity can still preserve source-speaker cues and thus provide weak anonymization under attack. To suppress such cues, SA often relies on strong identity-disrupting operations, which may remove linguistic information and overfit models to training languages. Recent work further transfers such anonymization-based mechanisms to VC for reducing source-speaker leakage. However, we find that naively incorporating anonymization into VC introduces a similar overfitting to training languages. These observations reveal a fundamental tension: effective speaker-identity suppression is needed to reduce leakage, yet existing ways of imposing it can compromise generalization to unseen languages. To address this tension, we propose LAST (Language-Agnostic Speaker Transformation), which reformulates SA and VC as a self-supervised speaker-transformation problem. LAST incorporates source-dissimilar transformations into a self-supervised reconstruction objective, encouraging the model to manipulate speaker identity without entangling speaker transformation with language-specific patterns. This formulation exploits the complementary roles of SA and VC, reducing source-speaker leakage while preserving intelligibility on languages absent from training. Experiments across multiple generative paradigms and self-supervised speech representations show that LAST improves both VC and SA while maintaining strong generalization to unseen languages.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《LAST: Towards Unifying Voice Conversion and Speaker Anonymization Across Languages》所界定。 从摘要看，作者主要围绕 last、towards、unifying 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Experiments across multiple generative paradigms and self-supervised speech representations show that LAST improves both VC and SA while maintaining strong generalization to unseen languages. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：last, towards, unifying。 |

---

<div align="center">

*Generated by [Paper Claw](https://github.com/yourusername/paper_claw)*

</div>
