<div align="center">

# 📰 Paper Claw

**2026-12-17**

</div>

---

## 📊 今日速览

| 指标 | 数值 |
|:---|:---|
| ⏰ 时间窗口 | 2026-12-16 03:52:48 CST → 2026-12-17 14:42:54 CST |
| 📄 论文总数 | **11** 篇 |

### 分类统计

- **Speech LLM**: 1 篇
- **ASR**: 0 篇
- **TTS**: 0 篇
- **Enhancement**: 1 篇
- **SLU**: 0 篇
- **Paralinguistics**: 0 篇
- **Audio**: 9 篇

> 💡 今日共收录 11 篇新论文，主要分布在 Speech LLM 1, Enhancement 1, Audio 9。
> 📈 整体上以方法改进、跨模态建模和系统化评测为主，适合按分类快速筛选当天值得细读的论文。

---

## 🏷️ Speech LLM

### 1. How Synthetic Sounds Steer Chain-of-Thought in Large Audio-Language Models

👤 **作者**: Xiutian Zhao, Fengtong Du, Ismail Rasim Ulgen, Aurosweta Mahapatra, Philipp Koehn, Berrak Sisman
🔗 **来源**: [https://arxiv.org/abs/2612.25904v1](https://arxiv.org/abs/2612.25904v1)

**摘要**
> Unrelated audio is widely viewed as a disturbance that degrades textual reasoning in large audio-language models (LALMs); we show that non-speech audio can instead steer and even improve reasoning by eliciting chain-of-thought (CoT) generation. Across 10 open-weight LALMs, prepending one second of silence often suppresses CoT, whereas a selected one-second synthetic sound can restore or further encourage CoT without a text reasoning instruction in most evaluated settings and frequently improves accuracy. This effect operates largely through the first response token. Hidden-state analysis points to a partly shared cross-modal mechanism: effective sounds shift late-layer representations along a direction elicited by a text CoT instruction, and intervening along this direction reproduces or removes much of the effect. Scored by forward passes along this direction alone, a gradient-free evolution strategy stably discovers sounds that elicit CoT in every searched setting where a selected sound does. These findings show that cross-modal input in LALMs can steer explicit reasoning in both directions, reframing unrelated non-speech audio from solely a failure mode into an interpretable channel for targeting internal reasoning representations.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音大模型」方向，核心任务由题目《How Synthetic Sounds Steer Chain-of-Thought in Large Audio-Language Models》所界定。 从摘要看，作者主要围绕 audio-language model 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Unrelated audio is widely viewed as a disturbance that degrades textual reasoning in large audio-language models (LALMs); we show that non-speech audio can instead steer and even improve reasoning by eliciting chain-of-thought (CoT) generation. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：audio-language model。 |

---
## 🏷️ ASR

> 📭 今日该分类暂无新论文。

---
## 🏷️ TTS

> 📭 今日该分类暂无新论文。

---
## 🏷️ Enhancement

### 1. DeFormer: Latent-Based Music Source Separation Beyond Four Stems

👤 **作者**: Or Tal, Yossi Adi
🔗 **来源**: [https://arxiv.org/abs/2612.27220v1](https://arxiv.org/abs/2612.27220v1)

**摘要**
> In music source separation, we aim to decompose a stereo music recording into a set of individual audio tracks, each isolating a specific instrument or group of instruments. Currently, most systems separate a given mixture considering a four-stem convention: drums, bass, vocals and a residual other that absorbs every other instrument. In this work, we introduce DeFormer, a music source separation model capable of separating a given mixture to 12 instrument group tracks (stems). Expanding the task from 4 to 12 demands greater sensitivity to instrument-specific cues due to finer distinctions in the target distribution, e.g., sparsity, spectral (or timbral) entanglement, etc. DeFormer addresses these challenges by combining an architecture that extends cross-source interaction during separation with a training recipe adapted to sparse and skewed supervision. On our held-out set, DeFormer reaches 6.59 dB mean cSDR over 12 targets, 1.06 dB ahead of the closest of four baselines we retrain at the same target count. DeFormer also demonstrates a notable gap in subjective performance on both general audio quality and adjacent source bleeding, measured in a conducted human study involving domain-expert annotators with professional music production backgrounds.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「语音增强」方向，核心任务由题目《DeFormer: Latent-Based Music Source Separation Beyond Four Stems》所界定。 从摘要看，作者主要围绕 source separation 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：DeFormer also demonstrates a notable gap in subjective performance on both general audio quality and adjacent source bleeding, measured in a conducted human study involving domain-expert annotators with professional music production backgrounds. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：source separation。 |

---
## 🏷️ SLU

> 📭 今日该分类暂无新论文。

---
## 🏷️ Paralinguistics

> 📭 今日该分类暂无新论文。

---
## 🏷️ Audio

### 1. Structured Cross-Modal Bottleneck for Robust Active Speaker Detection

👤 **作者**: Jisoo Park, Jin Hong, Junseok Kwon
🔗 **来源**: [https://arxiv.org/abs/2612.26002v1](https://arxiv.org/abs/2612.26002v1)

**摘要**
> Active Speaker Detection (ASD) aims to determine if a visible person in a video is speaking by analyzing audio-visual cues. Existing approaches predominantly rely on lip motion as the primary visual feature, leading to a shortcut bias that makes them vulnerable to occlusion, blur, or side-view scenarios. Instead of introducing additional input modalities or increasing model complexity to mitigate this issue, we propose an Information Bottleneck based disentanglement framework that decomposes visual representations into speaker-relevant and speaker-irrelevant components. Our method employs three mutual information objectives specifically designed to align with the multi-modal structure of ASD. Furthermore, a random masking strategy is incorporated to suppress spatially localized shortcut including lips during training. Without requiring additional supervision or input modalities, our method learns robust and generalizable representations. Extensive experiments on AVA-ActiveSpeaker, Columbia, Talkies, WASD, and real-world corruptions show consistent improvements in both standard and occlusion-challenged settings.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Structured Cross-Modal Bottleneck for Robust Active Speaker Detection》所界定。 从摘要看，作者主要围绕 structured、cross-modal、bottleneck 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Extensive experiments on AVA-ActiveSpeaker, Columbia, Talkies, WASD, and real-world corruptions show consistent improvements in both standard and occlusion-challenged settings. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：structured, cross-modal, bottleneck。 |

---
### 2. Better Selection, Worse Recognition? Joint Relative and Absolute Supervision for N-Best ASR Distillation

👤 **作者**: Yuanzhong Zheng, An Zhu, Mingjie Chen, Youhai Jiang
🔗 **来源**: [https://arxiv.org/abs/2612.26096v1](https://arxiv.org/abs/2612.26096v1)

**摘要**
> A transducer can select the correct transcript from an N-best list yet omit most of it in free decoding. On 1,299 diagnostic utterances, listwise Kullback--Leibler (KL) distillation improved selection but raised free-decoding character error rate from 6.16% to 8.60%. Two KL models trained with different seeds produced distinct short outputs on 25 shared failures. Each preferred the other's output to the target chosen by fusing teacher and generator scores. A target likelihood loss reversed these preferences. In two runs on five sets, we counted 1,995 severe deletion events with our KL baseline, 23 with the target loss alone, and 16 with both. With severe cases excluded, retaining KL reduced errors on every set in both runs. For a second student, the list oracle beat ASR-only decoding overall but fell short on 58 of 259 meeting utterances. Those 58 accounted for 99 of the 114 net additional errors under joint training. We recommend checking list coverage per utterance in each domain.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Better Selection, Worse Recognition? Joint Relative and Absolute Supervision for N-Best ASR Distillation》所界定。 从摘要看，作者主要围绕 better、selection、worse 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：On 1,299 diagnostic utterances, listwise Kullback--Leibler (KL) distillation improved selection but raised free-decoding character error rate from 6.16% to 8.60%. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：better, selection, worse。 |

---
### 3. One Gate, Two Channels: Separating Prefix Support from Word Rewards in Acoustic Hotword Filtering

👤 **作者**: Yuanzhong Zheng, An Zhu, Mingjie Chen, Youhai Jiang
🔗 **来源**: [https://arxiv.org/abs/2612.26099v1](https://arxiv.org/abs/2612.26099v1)

**摘要**
> In graph-based beam search, acoustic hotword filters control both prefix support and completed-word rewards. We vary support while preserving every complete path's final score. On 17,786 GigaSpeech requests with no eligible rewards, support alone changed 35.4\% of transcripts and added 4.68 errors per 1,000 words. As bias rises from $s_1$ to $s_2$, we predict that new recoveries peak in the acoustic deficit band $(-s_2, -s_1)$. With same-model CTC scores and linear per-token rewards, the band endpoints need no calibration. The peak shifted by one unit as predicted on Mandarin speech. Across six settings, new recovery rates in this band exceeded those in both neighboring bins by at least 24 percentage points. Reward eligibility alone did not ensure recovery. On LibriSpeech, extending support at fixed rewards raised hits from 172 to 375 among 516 newly eligible targets. We recommend testing reward eligibility and search support separately.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《One Gate, Two Channels: Separating Prefix Support from Word Rewards in Acoustic Hotword Filtering》所界定。 从摘要看，作者主要围绕 gate、channels、separating 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：We vary support while preserving every complete path's final score. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：gate, channels, separating。 |

---
### 4. AcousticCompass: Matched Representations Reveal Gain Direction in Audio Language Models

👤 **作者**: Jiaming Li, Zilu Zong, Xin Deng
🔗 **来源**: [https://arxiv.org/abs/2612.26262v1](https://arxiv.org/abs/2612.26262v1)

**摘要**
> Gain direction is defined relative to a source recording, yet acoustic probes often use a single hidden state. We introduce AcousticCompass, which compares matched recordings through independent state differences or order-sensitive paired representations. Across two frozen Audio Language Models and two speech corpora, matched probes achieve 82.79--97.71% accuracy versus 53.36--64.05% for single-state probes. The order-sensitive component has a scale-corrected within-class variance ratio of 0.80--1.07%. Despite high probe accuracy, the models' native A/B loudness judgments remain near chance.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《AcousticCompass: Matched Representations Reveal Gain Direction in Audio Language Models》所界定。 从摘要看，作者主要围绕 acousticcompass、matched、representations 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Across two frozen Audio Language Models and two speech corpora, matched probes achieve 82.79--97.71% accuracy versus 53.36--64.05% for single-state probes. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性高。摘要结构较直白，问题、方法和结果都比较容易定位。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：acousticcompass, matched, representations。 |

---
### 5. SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans

👤 **作者**: Dinh Nam Pham, Alexander Wißmann, Jasmin Riegel, Tobias Reichenbach, Dorothea Kolossa
🔗 **来源**: [https://arxiv.org/abs/2612.26353v1](https://arxiv.org/abs/2612.26353v1)

**摘要**
> Virtual humans are increasingly deployed across different platforms in several domains, yet little is known about how they influence the perception of audiovisual speech. We introduce SyDH, a large-scale corpus of audio-driven digital humans designed to address this gap. Our pipeline follows industry-standard workflows for 3D character creation, using Character Creator, facial animation with NVIDIA's Audio2Face, and real-time rendering in Unity, ensuring compatibility with practical deployment scenarios. The corpus comprises 27,200 video clips (22.6+ hours) from 12 digital humans, with a subset varying lighting, expressiveness, facial symmetry, and temporal smoothing. Quality metrics confirm high fidelity, and automatic audiovisual speech recognition experiments demonstrate audiovisual benefit under noise. SyDH enables researchers to investigate how talking digital humans shape human perception and communication, informing the design of more effective and naturalistic virtual avatars across multimedia applications. The complete Unity project and the SyDH corpus are released for non-commercial use.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《SyDH: An Audiovisual Speech Corpus of Audio-Driven Digital Humans》所界定。 从摘要看，作者主要围绕 sydh、audiovisual、speech 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Quality metrics confirm high fidelity, and automatic audiovisual speech recognition experiments demonstrate audiovisual benefit under noise. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：sydh, audiovisual, speech。 |

---
### 6. Hearing the Vehicle's Shadow: Vehicle-Related Transfer Functions for Acoustic Digital Twins

👤 **作者**: Marvin Seegert, Johannes Betz
🔗 **来源**: [https://arxiv.org/abs/2612.26433v1](https://arxiv.org/abs/2612.26433v1)

**摘要**
> Microphones on autonomous vehicles can detect sirens and occluded road users, and road-acoustics simulators increasingly supply training and test data for these functions. Yet these acoustic digital twins model microphones as points above ground, whereas sound from the far side reaches body-mounted microphones only around the vehicle, weaker and later. We introduce the Vehicle-Related Transfer Function (VRTF), which describes this change in level and arrival time per microphone and direction, and estimate it between 315 Hz and 8 kHz from balloon bursts around the vehicle. Referencing each burst to its line-of-sight microphones cancels its unknown level and spectrum, so no calibrated source or reference microphone is needed. A compact model over source azimuth is integrated into a simulator as a receiver response. Against independent loudspeaker measurements, the level error at shadowed microphones above 1 kHz is 20 to 27 dB without the VRTF and about 5 dB with it, and the inter-microphone level-difference error drops to about a third. A moving source confirms this within about 5 m, while beyond 8 m on a pass-by the measured shadow is shallower than predicted. The vehicle body thus becomes part of the simulated receiver instead of an unmodeled sim-to-real gap.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Hearing the Vehicle's Shadow: Vehicle-Related Transfer Functions for Acoustic Digital Twins》所界定。 从摘要看，作者主要围绕 hearing、vehicle、shadow 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：Yet these acoustic digital twins model microphones as points above ground, whereas sound from the far side reaches body-mounted microphones only around the vehicle, weaker and later. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：hearing, vehicle, shadow。 |

---
### 7. A Solar-Powered TinyML Node for Multi-Species Bird Call Classification over LoRaWAN

👤 **作者**: Bert Pyck, Jona Cappelle, Lieven De Strycker, Liesbet Van der Perre
🔗 **来源**: [https://arxiv.org/abs/2612.26533v1](https://arxiv.org/abs/2612.26533v1)

**摘要**
> Bird populations are a key indicator of environmental health, yet they are usually monitored with smartphones or autonomous recorders whose audio is analysed only days or weeks later. This approach delays insight, produces large volumes of data and can capture human speech, which raises privacy concerns. Low-power wide-area networks could report detections in near real time, but their limited throughput rules out sending audio. This paper therefore presents a solar-powered acoustic sensor node that classifies bird vocalisations on an ESP32-S3 microcontroller and transmits only a 2 B result over LoRaWAN, so that no audio is stored or sent. A 74.8 kB INT8 depthwise-separable convolutional neural network with a per-channel energy normalisation (PCEN) mel front-end that mirrors the training pipeline distinguishes 18 common species and a noise class. On a recording-level test split, it classifies 89.3% of 3 s frames and 96.1% of the bird recordings correctly. A measured detection cycle costs 0.60 J, dominated by the recording rather than the classification. With a wake-on-sound trigger, the node would use about 495 J per day at 500 detections, and a 1.2 W solar panel supplies twice that on average even in a dark December, which keeps the node energy-neutral year-round.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《A Solar-Powered TinyML Node for Multi-Species Bird Call Classification over LoRaWAN》所界定。 从摘要看，作者主要围绕 solar-powered、tinyml、node 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：This approach delays insight, produces large volumes of data and can capture human speech, which raises privacy concerns. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：solar-powered, tinyml, node。 |

---
### 8. RSC-Toolkit: Toward Unified and Reproducible Evaluation of Respiratory Sound Classification

👤 **作者**: Doyoung Kwon, Miika Toikkanen, Jaesin Ahn, Taewon Park, Kyunghoon Kim, June-Woo Kim
🔗 **来源**: [https://arxiv.org/abs/2612.26571v1](https://arxiv.org/abs/2612.26571v1)

**摘要**
> Respiratory sound classification (RSC) has continued to evolve through advances in methods and models. However, inconsistencies across experimental protocols make it difficult to accurately assess research progress and limit the reproducibility of reported results. To address this issue, we introduce RSC-Toolkit, which aims to standardize model training, evaluation, and cross-dataset comparison under a unified experimental framework. Using the toolkit, we benchmark 35 model configurations on ICBHI and SPRSound, including zero-shot transfer from ICBHI to SPRSound. For directly comparable published results, the median absolute reproduction gap is 0.85 percentage points. Relative method rankings change under cross-dataset evaluation, suggesting that stronger ICBHI performance does not consistently imply better transfer. We release the source code, experimental configurations, and usage examples to support reproducible evaluation on public benchmarks and researchers' own datasets.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《RSC-Toolkit: Toward Unified and Reproducible Evaluation of Respiratory Sound Classification》所界定。 从摘要看，作者主要围绕 rsc-toolkit、toward、unified 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：However, inconsistencies across experimental protocols make it difficult to accurately assess research progress and limit the reproducibility of reported results. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性中。需要一定领域背景，但主线仍然清楚。 摘要更偏方法描述，建议点开原文确认实验细节。 优先看这些信号词：rsc-toolkit, toward, unified。 |

---
### 9. Perceived vs. self-reported gender and age from voice: a study on 886k consumer app recordings

👤 **作者**: Mikalai Karaliou
🔗 **来源**: [https://arxiv.org/abs/2612.26855v1](https://arxiv.org/abs/2612.26855v1)

**摘要**
> A consumer voice-training app wants to tell users how their voice sounds, but at scale it has only self-reported gender and age, which describe the person rather than the voice. We study the gap between the two on 886k recordings of 170k app users. A blind perceptual gold set of 300 recordings rated by three listeners (Fleiss kappa = 0.929 for gender, Krippendorff alpha = 0.723 for age) is the reference for perceived gender. An end-to-end WavLM-Base+ model trained on self-report and calibrated with an explicit ambiguous zone reaches a gender ROC-AUC of 0.992 against self-report. The gold set is enriched with recordings on which self-report and a third-party detector disagree, so it is not a random sample. On the 226 unambiguous gold voices with a self-reported gender the model agrees with the listeners on 0.973 and self-report on 0.912 (McNemar p = 0.001); the difference comes from the enriched quota, and weighted to the population the two estimates are 0.984 and 0.974. For age in four buckets it reaches 0.590 exact and 0.955 within-one accuracy against self-report, and against the listeners it is not worse than self-report (0.429 vs. 0.382 on the 275 gold recordings with a determined age, intervals overlap). On a benchmark server with two vCPUs it processes 0.52 recordings per second; in production one serving task holds 0.33. Over three weeks in production, first in shadow mode and then live, it answered 98.7% of 59,724 recordings at a median request latency of 3.6 s. We report the data, the protocol, the failure modes and the ethical framing; data, code and model are not released.

**综合评价**
| 项目 | 内容 |
|:---|:---|
| 📝 总结 | 这篇工作归入「通用音频」方向，核心任务由题目《Perceived vs. self-reported gender and age from voice: a study on 886k consumer app recordings》所界定。 从摘要看，作者主要围绕 perceived、self-reported、gender 展开方法设计、训练策略或系统建模。 结果部分最值得注意的是：We study the gap between the two on 886k recordings of 170k app users. 如果你想快速判断这篇论文是否值得细读，这份摘要已经能帮助你抓住问题、方法和结果主线。 |
| 📖 可读性 | 可读性偏低。缩写、设定或实验细节较多，首次浏览成本偏高。 摘要中给出了明确指标，适合快速判断效果。 优先看这些信号词：perceived, self-reported, gender。 |

---

<div align="center">

*Generated by [Paper Claw](https://github.com/yourusername/paper_claw)*

</div>
