# Awesome-Video-Agent (Think-with-Videos)

This repository collects research on **multimodal video agents** — systems that *think with videos* to perceive, reason, and act. Concretely, we focus on works that:

- **Agentic video understanding systems** that go beyond passive perception, such as:
  - Tool-using agents (e.g., retrieval, external planners, simulators, search engines) for complex video exploration and decision-making.
  - Video understanding with temporal zoom-in / search, frame- or shot-level CoT, cross-video reasoning, and streaming token selection.
  - Multi-agent or multi-round collaboration, uncertainty-aware CoT, and task divide-and-conquer for robust video understanding.

- **Connect video reasoning with generation**, including:
  - Video generation models evaluated for reasoning ability, and unified benchmarks that treat generation as a reasoning paradigm.

<p align="center">
  <img src="illustration.png" alt="A unified framework for multimodal video agents" />
  <br />
  <em>A Unified Framework for Multimodal Video Agents</em>
</p>
 
## Table of Contents
- [Updates](#updates): Current progress.
- [Papers](#papers): Novel architectures, training strategies, or agent designs centered on video understanding.
- [Evaluation and Benchmarks](#benchmarks): Public leaderboards or evaluation suites targeting temporal reasoning or agent capabilities.
- [Datasets](#datasets): Curated video corpora for supervised, self-supervised, or reinforcement learning.
- [Contributing](#contributing): How to add related works.
- [License](#license)

## Updates
- **2025-11-25**: Repository released.

## Papers
_Organize papers chronologically (newest first) with links to code if available._

- [Understanding-based](#understanding-based)
  - [Training-Based](#training-based)
  - [Training-Free](#training-free)
- [Generation-based](#generation-based)

### Understanding-based

#### Training-Based

| Paper | Release Date | Github |
| --- | --- | --- |
| [Native Active Perception as Reasoning for Omni-Modal Understanding](https://arxiv.org/pdf/2606.19341) (ICML 2026) | 2026-06 | [HarryHsing/OmniAgent](https://github.com/HarryHsing/OmniAgent) ![GitHub Repo stars](https://img.shields.io/github/stars/HarryHsing/OmniAgent?style=social) |
| [VideoSEAL: Mitigating Evidence Misalignment in Agentic Long Video Understanding by Decoupling Answer Authority](https://arxiv.org/pdf/2605.12571) (ICML 2026) | 2026-05 | [Echochef/VideoSEAL](https://github.com/Echochef/VideoSEAL) ![GitHub Repo stars](https://img.shields.io/github/stars/Echochef/VideoSEAL?style=social) |
| [VideoTemp-o3: Harmonizing Temporal Grounding and Video Understanding in Agentic Thinking-with-Videos](https://arxiv.org/pdf/2602.07801) (ICML 2026) | 2026-02 | [Liuwq-bit/VideoTemp-o3](https://github.com/Liuwq-bit/VideoTemp-o3) ![GitHub Repo stars](https://img.shields.io/github/stars/Liuwq-bit/VideoTemp-o3?style=social) |
| [LongVT: Incentivizing “Thinking with Long Videos” via Native Tool Calling](https://arxiv.org/pdf/2511.20785) | 2025-11 | [EvolvingLMMs-Lab/LongVT](https://github.com/EvolvingLMMs-Lab/LongVT) ![GitHub Repo stars](https://img.shields.io/github/stars/EvolvingLMMs-Lab/LongVT?style=social) |
| [VideoChat-M1: Collaborative Policy Planning for Video Understanding via Multi-Agent Reinforcement Learning](https://arxiv.org/pdf/2511.19524) | 2025-11 |  |
| [VIDEO-THINKER: SPARKING “THINKING WITH VIDEOS” VIA REINFORCEMENT LEARNING](https://arxiv.org/pdf/2510.23473) | 2025-10 | [shijian2001/Video-Thinker](https://github.com/shijian2001/Video-Thinker) ![GitHub Repo stars](https://img.shields.io/github/stars/shijian2001/Video-Thinker?style=social) |
| [EgoThinker: Unveiling Egocentric Reasoning with Spatio-Temporal CoT](https://arxiv.org/pdf/2510.23569) | 2025-10 | [InternRobotics/EgoThinker](https://github.com/InternRobotics/EgoThinker) ![GitHub Repo stars](https://img.shields.io/github/stars/InternRobotics/EgoThinker?style=social) |
| [OPEN-O3 VIDEO: GROUNDED VIDEO REASONING WITH EXPLICIT SPATIO-TEMPORAL EVIDENCE](https://arxiv.org/pdf/2510.20579) | 2025-10 | [marinero4972/Open-o3-Video](https://github.com/marinero4972/Open-o3-Video) ![GitHub Repo stars](https://img.shields.io/github/stars/marinero4972/Open-o3-Video?style=social) |
| [ZOOMV: TEMPORAL ZOOM-IN FOR EFFICIENT LONG VIDEO UNDERSTANDING](https://openreview.net/pdf?id=Spg6FCsmyc) | 2025-10 | N/A |
| [TIMESEARCH-R: ADAPTIVE TEMPORAL SEARCH FOR LONG-FORM VIDEO UNDERSTANDING VIA SELF-VERIFICATION REINFORCEMENT LEARNING](https://openreview.net/pdf/4eab1126e5732a5c9fb392076359d4afb5965c69) | 2025-10 | [Time-Search/TimeSearch-R](https://github.com/Time-Search/TimeSearch-R) ![GitHub Repo stars](https://img.shields.io/github/stars/Time-Search/TimeSearch-R?style=social) |
| [VIDEOZOOMER: REINFORCEMENT-LEARNED TEMPORAL FOCUSING FOR LONG VIDEO REASONING](https://openreview.net/pdf?id=ARHCFvgx6G) | 2025-10 | N/A |
| [Conan: Progressive Learning to Reason Like a Detective over Multi-Scale Visual Evidence](https://arxiv.org/pdf/2510.20470) | 2025-10 | [OuyangKun10/Conan](https://github.com/OuyangKun10/Conan) ![GitHub Repo stars](https://img.shields.io/github/stars/OuyangKun10/Conan?style=social) |
| [LOVE-R1: Advancing Long Video Understanding with an Adaptive Zoom-in Mechanism via Multi-Step Reasoning](https://arxiv.org/pdf/2509.24786)      | 2025-09      | [HumanMLLM/LOVE-R1](https://github.com/HumanMLLM/LOVE-R1) ![GitHub Repo stars](https://img.shields.io/github/stars/HumanMLLM/LOVE-R1?style=social)                                                                  |
| [FrameThinker: Learning to Think with Long Videos via Multi-Turn Frame Spotlighting](https://arxiv.org/pdf/2509.24304) | 2025-09 | [lcqysl/FrameThinker-RL](https://github.com/lcqysl/FrameThinker-RL) ![GitHub Repo stars](https://img.shields.io/github/stars/lcqysl/FrameThinker-RL?style=social) |
| [REWATCH-R1: BOOSTING COMPLEX VIDEO REASONING IN LARGE VISION-LANGUAGE MODELS THROUGH AGENTIC DATA SYNTHESIS](https://arxiv.org/pdf/2509.23652) | 2025-09 | [alibaba/ReWatch-R1](https://github.com/alibaba/ReWatch-R1) ![GitHub Repo stars](https://img.shields.io/github/stars/alibaba/ReWatch-R1?style=social) |
| [FrameMind: Frame-Interleaved Chain-of-Thought for Video Reasoning via Reinforcement Learning](https://arxiv.org/pdf/2509.24008) | 2025-09 | N/A |
| [Video-MTR: Reinforced Multi-Turn Reasoning for Long Video Understanding](https://arxiv.org/pdf/2508.20478) | 2025-08 | N/A |
| [Thinking With Videos: Multimodal Tool-Augmented Reinforcement Learning for Long Video Reasoning](https://arxiv.org/pdf/2508.04416) | 2025-08 | [zhang9302002/ThinkingWithVideos](https://github.com/zhang9302002/ThinkingWithVideos) ![GitHub Repo stars](https://img.shields.io/github/stars/zhang9302002/ThinkingWithVideos?style=social) |
| [Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory](https://arxiv.org/pdf/2508.09736) (ICLR 2026) | 2025-08 | [ByteDance-Seed/m3-agent](https://github.com/ByteDance-Seed/m3-agent) ![GitHub Repo stars](https://img.shields.io/github/stars/ByteDance-Seed/m3-agent?style=social) |
| [Temporal Chain of Thought: Long-Video Understanding by Thinking in Frames](https://arxiv.org/pdf/2507.02001) | 2025-07 | N/A |
| [Iterative Zoom-In: Temporal Interval Exploration for Long Video Understanding](https://arxiv.org/pdf/2507.02946) | 2025-06 | N/A |
| [VideoExplorer: Boosting Long Video Understanding with Dynamic Temporal Grounding](https://openreview.net/pdf?id=mPxHWZl9bs) | 2025-06 | [yhy-2000/VideoDeepResearch](https://github.com/yhy-2000/VideoDeepResearch) ![GitHub Repo stars](https://img.shields.io/github/stars/yhy-2000/VideoDeepResearch?style=social) |
| [Think With Videos For Agentic Long-Video Understanding](https://arxiv.org/pdf/2506.10821) | 2025-06 | [yhy-2000/VideoDeepResearch](https://github.com/yhy-2000/VideoDeepResearch) ![GitHub Repo stars](https://img.shields.io/github/stars/yhy-2000/VideoDeepResearch?style=social) |
| [VideoChat-A1: Thinking with Long Videos by Chain-of-Shot Reasoning](https://arxiv.org/pdf/2506.06097) | 2025-06 | N/A |
| [Pixel Reasoner: Incentivizing Pixel-Space Reasoning with Curiosity-Driven Reinforcement Learning](https://arxiv.org/pdf/2505.15966) | 2025-05 | [TIGER-AI-Lab/Pixel-Reasoner](https://github.com/TIGER-AI-Lab/Pixel-Reasoner) ![GitHub Repo stars](https://img.shields.io/github/stars/TIGER-AI-Lab/Pixel-Reasoner?style=social) |
| [VideoExpert: Augmented LLM for Temporal-Sensitive Video Understanding](https://arxiv.org/pdf/2504.07519) | 2025-04 | N/A |
| [VideoMind: A Chain-of-LoRA Agent for Long Video Reasoning](https://arxiv.org/pdf/2503.13444) | 2025-03 | [yeliudev/VideoMind](https://github.com/yeliudev/VideoMind) ![GitHub Repo stars](https://img.shields.io/github/stars/yeliudev/VideoMind?style=social) |


#### Training-Free

| Paper                                                                                                                                            | Release Date | Github                                                                                                                                                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [LensWalk: Agentic Video Understanding by Planning How You See in Videos](https://arxiv.org/pdf/2603.24558) (CVPR 2026 Highlight) | 2026-03 | [likanchuan09171/LensWalk](https://github.com/likanchuan09171/LensWalk) ![GitHub Repo stars](https://img.shields.io/github/stars/likanchuan09171/LensWalk?style=social) |
| [Symphony: A Cognitively-Inspired Multi-Agent System for Long-Video Understanding](https://arxiv.org/pdf/2603.17307) (CVPR 2026) | 2026-03 | [Haiyang0226/Symphony](https://github.com/Haiyang0226/Symphony) ![GitHub Repo stars](https://img.shields.io/github/stars/Haiyang0226/Symphony?style=social) |
| [A Multi-Agent Perception-Action Alliance for Efficient Long Video Reasoning](https://arxiv.org/pdf/2603.14052) (CVPR 2026) | 2026-03 | [git-disl/A4VL](https://github.com/git-disl/A4VL) ![GitHub Repo stars](https://img.shields.io/github/stars/git-disl/A4VL?style=social) |
| [Agentic Very Long Video Understanding](https://arxiv.org/pdf/2601.18157) (ACL 2026) | 2026-01 | [facebookresearch/egagent](https://github.com/facebookresearch/egagent) ![GitHub Repo stars](https://img.shields.io/github/stars/facebookresearch/egagent?style=social) |
| [VideoARM: Agentic Reasoning over Hierarchical Memory for Long-Form Video Understanding](https://arxiv.org/pdf/2512.12360) (CVPR 2026) | 2025-12 | [MILVLG/videoarm](https://github.com/MILVLG/videoarm) ![GitHub Repo stars](https://img.shields.io/github/stars/MILVLG/videoarm?style=social) |
| [WorldMM: Dynamic Multimodal Memory Agent for Long Video Reasoning](https://arxiv.org/pdf/2512.02425) (CVPR 2026 Highlight) | 2025-12 | [wgcyeo/WorldMM](https://github.com/wgcyeo/WorldMM) ![GitHub Repo stars](https://img.shields.io/github/stars/wgcyeo/WorldMM?style=social) |
| [AVATAAR: Agentic Video Answering via Temporal Adaptive Alignment and Reasoning](https://arxiv.org/pdf/2511.15578)                               | 2025-11      | N/A                                                                                                                                                                                                                                            |
| [Agentic Video Intelligence: A Flexible Framework for Advanced Video Exploration and Understanding](https://arxiv.org/pdf/2511.14446)            | 2025-11      | N/A                                                                                                                                                                                                                                            |
| [Recurrent Attention-based Token Selection for Efficient Streaming Video-LLMs](https://arxiv.org/pdf/2510.17364)                                 | 2025-10      | N/A                                                                                                                                                                                                                                            |
| [VTimeCoT: Thinking by Drawing for Video Temporal Grounding and Reasoning](https://arxiv.org/pdf/2510.14672)                                     | 2025-10      | N/A                                                                                                                                                                                                                                            |
| [VideoLucy: Deep Memory Backtracking for Long Video Understanding](https://arxiv.org/pdf/2510.12422) (NeurIPS 2025) | 2025-10 | [worldbench/VideoLucy](https://github.com/worldbench/VideoLucy) ![GitHub Repo stars](https://img.shields.io/github/stars/worldbench/VideoLucy?style=social) |
| [CAViAR: Critic-Augmented Video Agentic Reasoning](https://arxiv.org/pdf/2509.07680)                                                             | 2025-09      | N/A                                                                                                                                                                                                                                            |
| [VideoForest: Person-Anchored Hierarchical Reasoning for Cross-Video Question Answering](https://arxiv.org/pdf/2508.03039)                       | 2025-08      | N/A                                                                                                                                                                                                                                            |
| [VideoDeepResearch: Long Video Understanding With Agentic Tool Using](https://arxiv.org/pdf/2506.10821)                                          | 2025-06      | [yhy-2000/VideoDeepResearch](https://github.com/yhy-2000/VideoDeepResearch) ![GitHub Repo stars](https://img.shields.io/github/stars/yhy-2000/VideoDeepResearch?style=social)                                                                 |
| [Re-thinking Temporal Search for Long-Form Video Understanding](https://arxiv.org/pdf/2504.02259)                                                | 2025-06      | [longvideohaystack/tstar](https://github.com/longvideohaystack/tstar) ![GitHub Repo stars](https://img.shields.io/github/stars/longvideohaystack/tstar?style=social)                                                                           |
| [ReAgent-V: A Reward-Driven Multi-Agent Framework for Video Understanding](https://arxiv.org/pdf/2506.01300)                                     | 2025-06      | [aiming-lab/ReAgent-V](https://github.com/aiming-lab/ReAgent-V) ![GitHub Repo stars](https://img.shields.io/github/stars/aiming-lab/ReAgent-V?style=social)                                                                                    |
| [Deep Video Discovery: Agentic Search with Tool Use for Long-form Video Understanding](https://arxiv.org/pdf/2505.18079)                         | 2025-05      | [microsoft/DeepVideoDiscovery](https://github.com/microsoft/DeepVideoDiscovery) ![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/DeepVideoDiscovery?style=social)                                                            |
| [ViQAgent: Zero-Shot Video Question Answering via Agent with Open-Vocabulary Grounding Validation](https://arxiv.org/pdf/2505.15928)             | 2025-05      | N/A                                                                                                                                                                                                                                            |
| [DrVideo: Document Retrieval Based Long Video Understanding](https://arxiv.org/pdf/2406.12846)                                                   | 2025-05      | [Upper9527/DrVideo](https://github.com/Upper9527/DrVideo) ![GitHub Repo stars](https://img.shields.io/github/stars/Upper9527/DrVideo?style=social)                                                                                             |
| [MR. Video: “MapReduce” is the Principle for Long Video Understanding](https://arxiv.org/pdf/2504.16082)                                         | 2025-04      | [ziqipang/MR-Video](https://github.com/ziqipang/MR-Video) ![GitHub Repo stars](https://img.shields.io/github/stars/ziqipang/MR-Video?style=social)                                                                                             |
| [VideoAgent2: Enhancing the LLM-Based Agent System for Long-Form Video Understanding by Uncertainty-Aware CoT](https://arxiv.org/pdf/2504.04471) | 2025-04      | N/A                                                                                                                                                                                                                                            |
| [Agentic Keyframe Search for Video Question Answering](https://arxiv.org/pdf/2503.16032)                                                         | 2025-03      | [fansunqi/AKeyS](https://github.com/fansunqi/AKeyS) ![GitHub Repo stars](https://img.shields.io/github/stars/fansunqi/AKeyS?style=social)                                                                                                     |
| [LVAgent: Long Video Understanding by Multi-Round Dynamical Collaboration of MLLM Agents](https://arxiv.org/pdf/2503.10200)                      | 2025-03      | [64327069/LVAgent](https://github.com/64327069/LVAgent) ![GitHub Repo stars](https://img.shields.io/github/stars/64327069/LVAgent?style=social)                                                                                                 |
| [AVA: Towards Agentic Video Analytics with Vision Language Models](https://arxiv.org/pdf/2505.00254)                                             | 2025-03      | [I-ESC/Project-Ava](https://github.com/I-ESC/Project-Ava) ![GitHub Repo stars](https://img.shields.io/github/stars/I-ESC/Project-Ava?style=social)                                                                                             |
| [VCA: Video Curious Agent for Long Video Understanding](https://arxiv.org/pdf/2412.10471)                                                        | 2024-12      | N/A                                                                                                                                                                                                                                            |
| [OmAgent: A Multi-modal Agent Framework for Complex Video Understanding with Task Divide-and-Conquer](https://arxiv.org/pdf/2406.16620)          | 2024-06      | [om-ai-lab/OmAgent](https://github.com/om-ai-lab/OmAgent) ![GitHub Repo stars](https://img.shields.io/github/stars/om-ai-lab/OmAgent?style=social)                                                                                                                                                                                                                                            |
| [VideoTree: Adaptive Tree-based Video Representation for LLM Reasoning on Long Videos](https://arxiv.org/pdf/2405.19209)                         | 2024-05      | [Ziyang412/VideoTree](https://github.com/Ziyang412/VideoTree) ![GitHub Repo stars](https://img.shields.io/github/stars/Ziyang412/VideoTree?style=social)                                                                                       |
| [MoReVQA: Exploring Modular Reasoning Models for Video Question Answering](https://arxiv.org/pdf/2404.06511)                                     | 2024-04      | N/A                                                                                                                                                                                                                                            |
| [Chain-of-Frames: Advancing Video Understanding in Multimodal LLMs via Frame-Aware Reasoning](https://arxiv.org/pdf/2506.00318)                  | 2024-03      | [SaraGhazanfari/CoF](https://github.com/SaraGhazanfari/CoF) ![GitHub Repo stars](https://img.shields.io/github/stars/SaraGhazanfari/CoF?style=social)                                                                                           |
| [VideoAgent: A Memory-augmented Multimodal Agent for Video Understanding](https://arxiv.org/pdf/2403.11481)                                      | 2024-03      | [YueFan1014/VideoAgent](https://github.com/YueFan1014/VideoAgent) ![GitHub Repo stars](https://img.shields.io/github/stars/YueFan1014/VideoAgent?style=social)                                                                                |
| [VideoAgent: Long-form Video Understanding with Large Language Model as Agent](https://arxiv.org/pdf/2403.10517)                                 | 2024-03      | [wxh1996/VideoAgent](https://github.com/wxh1996/VideoAgent) ![GitHub Repo stars](https://img.shields.io/github/stars/wxh1996/VideoAgent?style=social)                                                                                          |
| [StreamAgent: Towards Anticipatory Agents for Streaming Video Understanding](https://arxiv.org/pdf/2508.01875)                                   | 2024-02      | N/A                                                                                                                                                                                                                                            |
| [DoraemonGPT: Toward Understanding Dynamic Scenes with Large Language Models (Exemplified as A Video Agent)](https://arxiv.org/pdf/2401.08392) (ICML 2024) | 2024-01 | [z-x-yang/DoraemonGPT](https://github.com/z-x-yang/DoraemonGPT) ![GitHub Repo stars](https://img.shields.io/github/stars/z-x-yang/DoraemonGPT?style=social) |


### Generation-based

| Paper                                                                                                                                             | Release Date | Github                                                                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Does Understanding Inform Generation in Unified Multimodal Models? From Analysis to Path Forward](https://arxiv.org/pdf/2511.20561.pdf)                       | 2025-11      | [yangluo7/V-ReasonBench](https://github.com/PKU-YuanGroup/UniSandBox) ![GitHub Repo stars](https://img.shields.io/github/stars/PKU-YuanGroup/UniSandBox?style=social)                                     |
| [V-ReasonBench: Toward Unified Reasoning Benchmark Suite for Video Generation Models](https://arxiv.org/pdf/2511.16668.pdf)                       | 2025-11      | [yangluo7/V-ReasonBench](https://github.com/yangluo7/V-ReasonBench) ![GitHub Repo stars](https://img.shields.io/github/stars/yangluo7/V-ReasonBench?style=social)                                     |
| [Reasoning via Video: The First Evaluation of Video Models’ Reasoning Abilities through Maze-Solving Tasks](https://arxiv.org/pdf/2511.15065.pdf) | 2025-11      | [ImYangC7/VR-Bench](https://github.com/ImYangC7/VR-Bench) ![GitHub Repo stars](https://img.shields.io/github/stars/ImYangC7/VR-Bench?style=social)                                                    |
| [Thinking with Video: Video Generation as a Promising Multimodal Reasoning Paradigm](https://arxiv.org/pdf/2511.04570.pdf)                        | 2025-11      | [tongjingqi/Thinking-with-Video](https://github.com/tongjingqi/Thinking-with-Video) ![GitHub Repo stars](https://img.shields.io/github/stars/tongjingqi/Thinking-with-Video?style=social)            |
| [VChain: Chain-of-Visual-Thought for Reasoning in Video Generation](https://arxiv.org/pdf/2510.05094.pdf)                       | 2025-10      | [Eyeline-Labs/VChain](https://github.com/PKU-Eyeline-Labs/VChain) ![GitHub Repo stars](https://img.shields.io/github/stars/Eyeline-Labs/VChain?style=social)                                     |
| [RETHINKING VISUAL INTELLIGENCE: INSIGHTS FROM VIDEO PRETRAINING](https://arxiv.org/pdf/2510.24448.pdf)                                           | 2025-10      | [PabloAcuaviva/visual-intelligence](https://github.com/PabloAcuaviva/visual-intelligence) ![GitHub Repo stars](https://img.shields.io/github/stars/PabloAcuaviva/visual-intelligence?style=social)   |
| [Video models are zero-shot learners and reasoners](https://arxiv.org/pdf/2509.20328.pdf)                                                         | 2025-09      | N/A                                                                                                                                                                                                    |
| [VMEvalKit](https://arxiv.org/pdf/2407.11691.pdf)                                                                                                 | 2024-07      | [open-compass/VLMEvalKit](https://github.com/open-compass/VLMEvalKit) ![GitHub Repo stars](https://img.shields.io/github/stars/open-compass/VLMEvalKit?style=social)                                 |


## Evaluation and Benchmarks
| Paper                                                                                                                                             | Release Date | Github                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------- |
| [GLIMPSE: Do Large Vision-Language Models Truly Think With Videos or Just Glimpse at Them?](https://arxiv.org/pdf/2507.09491.pdf)                       | 2025-07      | [aiming-lab/GLIMPSE](https://github.com/aiming-lab/GLIMPSE)                       |


## Contributing
Contributions are welcome! To add a resource, you can:
1. Open a pull request with a clear title and short description of the change.
2. Open an issue with a clear title and short description.
3. If you spot any mistakes, please feel free to open an issue — and we apologize in advance for any inconvenience.

## License
This project is licensed under the [MIT License](LICENSE) unless otherwise noted by individual resources.
