# 🎇 Awesome Event Extraction

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![arXiv](https://img.shields.io/badge/arXiv-2512.19537-b31b1b.svg?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2512.19537)
[![Papers](https://img.shields.io/badge/papers-521-4c8ee0.svg?logo=readthedocs&logoColor=white)](#-paper-list-by-year)
[![Updated](https://img.shields.io/badge/updated-2026--09-brightgreen.svg)](https://github.com/unikcc/AwesomeEventExtraction/commits/main)
[![Stars](https://img.shields.io/github/stars/unikcc/AwesomeEventExtraction?style=flat&logo=github&color=181717)](https://github.com/unikcc/AwesomeEventExtraction/stargazers)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/unikcc/AwesomeEventExtraction/pulls)

> 🎇 Curated event extraction papers across **text**, **speech**, **vision**, and **multimodal** streams, plus benchmarks, tools, and task sketches.

📖 **Survey** · [Event Extraction in Large Language Model](https://arxiv.org/abs/2512.19537)

📄 = paper · 💻 = official code (star counts update automatically)

## 📌 Introduction
Event Extraction (EE) serves as a fundamental technology for transforming unstructured multi-source data into structured knowledge. This survey provides a comprehensive overview of the field and bridges the gap between established text-based methods and the rapidly expanding landscape of multimodal event understanding. We systematically categorize core subtasks, including trigger detection, argument extraction, and event-to-event relationships, across text, vision, video, and speech modalities. A central contribution of this work is tracing the methodological evolution from traditional rule-based and deep learning systems to the transformative era of Large Language Models and Multimodal LLMs. We analyze how this paradigm shift has reoriented the field toward generative frameworks, instruction tuning, and unified architectures that handle diverse data types. Furthermore, we compile an extensive review of benchmarks, evaluation metrics, and toolkits covering diverse settings such as low-resource, cross-lingual, and domain-specific extraction. The study also critically discusses current limitations regarding structural reliability and complex reasoning. Finally, we outline future directions to evolve EE from static extraction into a dynamic, agent-centric perception system for open-world environments. This repository currently tracks 521 papers with DOI-linked entries where available, refreshed through September 2026.

## 🕰️ Timeline
![Event Extraction Timeline](assets/timeline.png)

## 🧭 Table of Contents
- [Datasets and Tools](#️-datasets-and-tools)
  - [Text Benchmarks](#-text-benchmarks)
  - [Multimodal Benchmarks](#-multimodal-benchmarks)
  - [Tools](#️-tools)
- [Task Illustrations](#-task-illustrations)
  - [Text EE Example](#️-text-ee-example)
  - [Multimodal EE Example](#️-multimodal-ee-example)
- [Methods Overview](#-methods-overview)
  - [Methods Map](#️-methods-map)
  - [Decoding Paradigm](#-decoding-paradigm)
- [Paper List by Year](#-paper-list-by-year)
  | Year | Year | Year | Year | Year | Year |
  | --- | --- | --- | --- | --- | --- |
  | [2026](#2026) | [2025](#2025) | [2024](#2024) | [2023](#2023) | [2022](#2022) | [2021](#2021) |
  | [2020](#2020) | [2019](#2019) | [2018](#2018) | [2017](#2017) | [2016](#2016) | [2015](#2015) |
  | [2014](#2014) | [2013](#2013) | [2012](#2012) | [2011](#2011) | [2010](#2010) | [2009](#2009) |
  | [2008](#2008) | [2006](#2006) | [2005](#2005) | [2004](#2004) | [2003](#2003) | [Pre - 2002](#pre-2002) |

## 🗂️ Datasets and Tools

### 📝 Text Benchmarks
| Name | Task | Domain | Scale | Language | Notes |
| --- | --- | --- | --- | --- | --- |
| [ACE05](https://catalog.ldc.upenn.edu/LDC2006T06) | Event Extraction | Newswire, broadcast | Medium | EN / ZH / AR | trigger, argument |
| [MUC-4](https://www-nlpir.nist.gov/related_projects/muc/muc_data/muc_data_index.html) | Event Extraction | Terrorism newswire | Small | EN | trigger, argument |
| [MAVEN](https://github.com/THU-KEG/MAVEN-dataset) | Event Extraction | Wikipedia | Large | EN | trigger, argument |
| [RAMS](https://github.com/EscVM/RAMS) | Event Extraction | News | Medium | EN | trigger, argument |
| [WikiEvents](https://github.com/fuzihaofzh/WikiEvent) | Event Extraction | Wikipedia + news | Medium | EN | trigger, argument |
| [CASIE](https://github.com/Ebiquity/CASIE) | Event Extraction | Cybersecurity news | Small/Medium | EN | trigger, argument |
| [PHEE](https://github.com/zhaoyuesun/phee) | Event Extraction | Pharmacovigilance | Small/Medium | EN | trigger, argument |
| [DuEE](https://github.com/due-benchmark/baselines) | Event Extraction | Open-domain news | Medium/Large | ZH | trigger, argument |
| [DuEE-Fin](https://service.tib.eu/ldmservice/dataset/duee-fin) | Event Extraction | Finance news | Medium | ZH | trigger, argument |
| [FewEvent](https://service.tib.eu/ldmservice/dataset/fewevent) | Event Extraction | Open-domain | Small/Medium | ZH | trigger, argument |
| [Rich ERE](https://catalog.ldc.upenn.edu/LDC2023T04) | ERE | News, forums | Medium | EN / ZH / AR | trigger, argument, relation |
| [MAVEN-ERE](https://github.com/THU-KEG/MAVEN-ERE) | ERE | Wikipedia | Large | EN | trigger, argument, relation |
| [HiEve](https://github.com/why2011btv/HiEve_Dataset) | ERE | News (temporal) | Small/Medium | EN | trigger, argument, relation |
| [GENIA](https://www.nactem.ac.uk/GENIA/SharedTask/) | ECR | Academic articles | Medium | EN | trigger, argument, coreference |
| [MLEE](https://www.nactem.ac.uk/MLEE/) | ECR | Biomedical articles | Medium | EN | trigger, argument, coreference |
| [KBP2017](https://tac.nist.gov/2017/KBP/Event/index.html) | ECR | News + forums | Medium | EN | trigger, argument, coreference |
| [DocEE](https://github.com/tongmeihan1995/DocEE) | Event Extraction | Open-domain, document-level | Large | EN / ZH | trigger, argument |
| [SciEvent](https://github.com/desdai/SciEvent) | Event Extraction | Scientific abstracts, 5 domains | 500 abstracts | EN | segment, trigger, argument |
| [LEMONADE](https://github.com/stanford-oval/Lemonade) | Event Extraction | Conflict news (ACLED) | 39,786 events | 20 languages | abstractive event, entity linking |
| [EEMT](https://aclanthology.org/2025.emnlp-main.1743/) | Event Detection | Open-domain | 200K+ samples, 3,465 types | EN | massive-type trigger |
| [MD-SEE](https://aclanthology.org/2025.findings-emnlp.419/) | Event Extraction | 12 consolidated sources | 300 schemas | EN / ZH | schema retrieval, trigger, argument |
| [EventRelBench](https://aclanthology.org/2025.findings-emnlp.482/) | ERE | Sentence + document | 35K questions | EN | coreference, temporal, causal, sub-super |
| [ETRQA](https://aclanthology.org/2025.findings-acl.1198/) | ERE | Open-domain | Medium | EN | event temporal reasoning QA |
| [LexTime](https://aclanthology.org/2025.findings-emnlp.280/) | ERE | Legal | Medium | EN | event temporal ordering |
| [MiGUE-Bench](https://arxiv.org/abs/2607.27654) | Event Extraction | News, documents | 4 task suites | EN | detection, relation, induction, prediction |
| [SCOPE / SCION](https://arxiv.org/abs/2607.21610) | Schema Induction | 24 IE sources | Schema graphs | EN | event types, argument roles |
| [EVENT5Ws](https://arxiv.org/abs/2604.21890) | Event Extraction | Open-domain documents | Large | EN | 5W event schema |
| [DocFEE](https://doi.org/10.1038/s41597-025-05083-9) | Event Extraction | Finance, document-level | Large | ZH | trigger, argument |
| [NepEE](https://aclanthology.org/2026.eeuca-1.7/) | Event Extraction | News | 10,226 sentences | NE | trigger phrase, event type |
| [HistoryBankQA](https://arxiv.org/abs/2509.12720) | ERE | Wikipedia timelines | 10M+ events | 10 languages | temporal reasoning QA |

### 🎬 Multimodal Benchmarks
| Name | Modality | Domain | Scale | Language | Output |
| --- | --- | --- | --- | --- | --- |
| [imSitu](https://github.com/my89/imSitu) | Image | General | 126,102 | English | Verb, semantic roles and values |
| [SWiG](https://github.com/allenai/swig) | Image | General | 126,102 | English | Verb, semantic roles, values, bounding boxes |
| [VASR](https://github.com/vasr-dataset/vasr) | Image | General | 3,820 | English | Verb, semantic roles and values |
| [VidSitu](https://github.com/guang-yng/VidSitu) | Video | Movie | 126,102 | English | Verb and values |
| [Grounded VidSitu](https://zeeshank95.github.io/grvidsitu) | Video | Movie | 126,102 | English | Verb, values, bounding boxes |
| [SpeechEE](https://github.com/SpeechEE) | Audio | News, medical, biology, cybersecurity, movies | 5,240 human + 49,585 synth | EN / ZH | Event type, trigger, argument role |
| [M^2E^2](https://github.com/limanling/m2e2) | Text + Image | News | 245 | English | Event type, trigger, image object |
| [VOANews](https://github.com/limanling/m2e2) | Text + Image | News | 106,875 | English | Event type, trigger, image object |
| [CMMEvent](https://github.com/BudBudding/CMMEvent) | Text + Image | News | 5,709 | Chinese | Event type, trigger, role |
| [VM^2E^2](https://github.com/limanling/m2e2) | Text + Video | News | 852 | English | Argument role type, entity type, co-referential text event |
| [MultiHiEve](https://github.com/hayyubi/multihieve) | Text + Video | News | 100,000 | English | Event-event relations |
| [M-VAE](https://link.springer.com/chapter/10.1007/978-3-031-46664-9_43) | Text + Video | General | 1,680 | English | Natural language answer |
| [MM Chinese EE](https://www.semanticscholar.org/paper/Multimodal-Chinese-Event-Extraction-on-Text-and-Zhang-Wang/ed8ea51542b1be648ed7873cc6ca5e1b17832c5c) | Text + Speech | Broadcast news, newswire, weblog | 6,694 | Chinese | Event type |
| [MUIE](https://github.com/scofield7419/MUIE-REAMO) | Text + Image + Audio | General | 3,000 | English | Event type, entity label, argument, role |
| [NEST](https://arxiv.org/abs/2606.19706) | Text + Video + Audio | Movies | 1,005 movies, ~102 events each | English | Trigger, localization, argument, event relations |
| [OpenEvents V1](https://arxiv.org/abs/2506.18372) | Text + Image | News | 200K+ articles, 400K+ images | English | Event-aware captioning, event retrieval |
| [VidEvent](https://arxiv.org/abs/2506.02448) | Video | General | Large | English | Temporal, causal, coreference, subevent relations |
| [VNU-Bench](https://arxiv.org/abs/2601.03434) | Text + Video + Speech | News video | Multi-source | English | Event-centric video understanding |
| [FAVE](https://cvpr.thecvf.com/virtual/2026/poster/39067) | Audio + Video | General | 12 MLLMs evaluated | English | Cross-modal alignment, event temporal relations |
| [CLLMate](https://aclanthology.org/2025.emnlp-main.886/) | Text + Image | Weather, climate | Medium | English | Weather and climate event forecasting |
| [CueBench](https://arxiv.org/abs/2511.00613) | Video | Real-world anomalies | Unified suite | English | Anomaly detection, description, reasoning |
| [SSEU-Bench](https://arxiv.org/abs/2509.13148) | Audio | Speech, scene, events | Benchmark | English | Joint speech, scene and event understanding |

### 🛠️ Tools
| Tool | Category | Tool | Category | Tool | Category |
| --- | --- | --- | --- | --- | --- |
| [DyGIE++](https://github.com/dwadden/dygiepp) | EE Toolkit | [SpERT](https://github.com/lavis-nlp/spert) | EE Toolkit | [OneIE](https://blender.cs.illinois.edu/software/oneie/) | EE Toolkit |
| [CasEE](https://github.com/JiaweiSheng/CasEE) | EE Toolkit | [RESIN](https://github.com/blender-nlp/RESIN) | EE Toolkit | [UIE](https://github.com/universal-ie/UIE) | EE Toolkit |
| [InstructUIE](https://github.com/BeyonderXX/InstructUIE) | EE Toolkit | [DeepKE](https://github.com/zjunlp/DeepKE) | EE Toolkit | [OneEE](https://github.com/Cao-Hu/OneEE) | EE Toolkit |
| [DocEE](https://github.com/Spico197/DocEE) | EE Toolkit | [SPEED++](https://github.com/PlusLabNLP/SPEED-plus-plus) | EE Toolkit | [OmniEvent](https://github.com/THU-KEG/OmniEvent) | EE Toolkit |
| [TextEE](https://github.com/ej0cl6/TextEE) | EE Toolkit & Evaluation scripts | [ACE](https://catalog.ldc.upenn.edu/LDC2006T06) | Evaluation scripts | [TAC-KBP](https://tac.nist.gov/2017/KBP/data.html) | Evaluation scripts |
| [ERE](https://catalog.ldc.upenn.edu/LDC2023T04) | Evaluation scripts | [MAVEN-ERE](https://github.com/THU-KEG/MAVEN-ERE) | Evaluation scripts | [BRAT](https://github.com/nlplab/brat) | Annotation Platform |
| [RESIN (platform)](https://blender.cs.illinois.edu/software/resin/) | Annotation Platform | [CollabKG](https://github.com/cocacola-lab/CollabKG) | Annotation Platform | [LFDe](https://dl.acm.org/doi/10.1145/3589334.3645318) | Annotation Platform |
| [GLiNER2](https://github.com/fastino-ai/GLiNER2) | EE Toolkit | [OneKE](https://github.com/zjunlp/OneKE) | EE Toolkit | [LLMAIx](https://github.com/KatherLab/LLMAIx) | EE Toolkit |
| [llm-ie](https://github.com/daviden1013/llm-ie) | EE Toolkit | [AEC](https://github.com/UESTC-GQJ/Agent-Event-Coder) | EE Toolkit | [MEET](https://github.com/taolusi/MEET) | EE Toolkit |
| [QUEST](https://github.com/taolusi/QUEST) | EE Toolkit | [ATSR](https://github.com/AONE-NLP/ATSR) | EE Toolkit | [REGen](https://aclanthology.org/2025.findings-emnlp.649/) | Evaluation scripts |

## 🎯 Task Illustrations
### ✏️ Text EE Example
A minimal slice of trigger and argument spotting for textual narratives.  
![Text EE Example](assets/example.png)

### 🖼️ Multimodal EE Example
A cross-modal snapshot showing how vision and language combine for events.  
![Multimodal EE Example](assets/mm_example.png)

## 🧪 Methods Overview
### 🗺️ Methods Map
A quick glance at the modeling spectrum from rules to unified LLM pipelines.  
![Methods Overview](assets/methods.png)

### 🧩 Decoding Paradigm
Common decoding patterns across EE: from classification and sequence labeling, to spans, pointers, table/grid-style fills, and fully generative formulations.  
![Decoding Paradigm](assets/grid.png)

## 📚 Paper List by Year

<details id="2026">
<summary>2026</summary>

1. **Aligning Instruction-Tuned LLMs for Event Extraction with Multi-objective Reinforcement Learning** · Adjali, Omar, Liang, Siting, Bhatti, Omair Shahzad, Sonntag, Daniel · `ECIR 2026` · [📄](https://doi.org/10.1007/978-3-032-21300-6_50)
2. **ArrowGEV: Grounding Events in Video via Learning the Arrow of Time** · Yu, Fangxu, Lu, Ziyao, Niu, Liqiang, Meng, Fandong, Zhou, Jie · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.1730/) · [💻](https://github.com/Yu-Fangxu/ArrowGEV) [![](https://img.shields.io/github/stars/Yu-Fangxu/ArrowGEV?style=flat&logo=github&label=&color=181717)](https://github.com/Yu-Fangxu/ArrowGEV)
3. **Boundary-Aware LLM Augmentation for Low-Resource Event Argument Extraction** · Sun, Zhaoyue, Pergola, Gabriele, He, Yulan · `EACL 2026` · [📄](https://aclanthology.org/2026.eacl-long.230/)
4. **Can Large Audio Language Models Understand Audio Well? Speech, Scene and Events Understanding Benchmark for LALMs** · Yin, Han, Choi, Jung-Woo · `ICASSP 2026` · [📄](https://arxiv.org/abs/2509.13148)
5. **CarICL: Mitigating causal hallucinations to enhance event causality identification** · Feng, Yubo, Li, Lishuang, Qin, Xueyang, Li, Zuocheng · `IPM 2026` · [📄](https://doi.org/10.1016/j.ipm.2025.104500)
6. **CausalSense: Leveraging Common Sense Knowledge and LLMs for Joint Event Extraction and Relation Classification** · Rebboud, Youssra, Lisena, Pasquale, Troncy, Raphael · `LREC 2026` · [📄](https://doi.org/10.63317/4uiusu5nfowx) · [💻](https://github.com/ANR-kFLOW/CausalSense) [![](https://img.shields.io/github/stars/ANR-kFLOW/CausalSense?style=flat&logo=github&label=&color=181717)](https://github.com/ANR-kFLOW/CausalSense)
7. **Cog-RMH: Cognition-Based Recalling Multiview History for Event Forecasting in Temporal Knowledge Graph** · Zhao, Feng, Liu, Kangzheng, Yang, Yu, Xu, Guandong · `TKDE 2026` · [📄](https://doi.org/10.1109/TKDE.2026.3689542)
8. **Conformal Event Prediction with Temporal Knowledge Graph** · Hu, Cheng, Cao, Cong, Yuan, Fangfang, Guo, Diandian, Xu, Pin, Liu, Yu, Liu, Yanbing · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.258/) · [💻](https://github.com/hucheng-IIE/CFEP) [![](https://img.shields.io/github/stars/hucheng-IIE/CFEP?style=flat&logo=github&label=&color=181717)](https://github.com/hucheng-IIE/CFEP)
9. **Contrastively Pre-trained Event Embeddings with Schema-free LLM Annotations** · Mtumbuka, Frank, Schockaert, Steven · `LREC 2026` · [📄](https://doi.org/10.63317/3sezhi63dcqv)
10. **CVRH: Cross-modal Variational Role Hypergraph Network via Semantic Enhancement for Multi-modal Event Argument Extraction** · Pan, Bangze, Li, Yang, Pu, Ruili, Wang, Suge, Liao, Jian, Zheng, JianXing, Li, Xiaoli, Li, Deyu · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.978/)
11. **Debate to Extract: Enhancing Event Relation Extraction through Collaborative Debate and Agent Optimization** · Guan, Yong, Guo, Shaoru, Hou, Lei, Li, Juanzi · `TOIS 2026` · [📄](https://doi.org/10.1145/3819825)
12. **DyMRL: Dynamic Multispace Representation Learning for Multimodal Event Forecasting in Knowledge Graph** · Zhao, Feng, Liu, Kangzheng, Peng, Teng, Yang, Yu, Xu, Guandong · `WWW 2026` · [📄](https://arxiv.org/abs/2603.24636) · [💻](https://github.com/HUSTNLP-codes/DyMRL) [![](https://img.shields.io/github/stars/HUSTNLP-codes/DyMRL?style=flat&logo=github&label=&color=181717)](https://github.com/HUSTNLP-codes/DyMRL)
13. **Effective and Unsupervised Social Event Detection and Evolution via RAG and Structural Entropy** · Qitong Liu, Hao Peng, Zuchen Li, Xihang Meng, Ziyu Yang, Jiting Li, Li Sun, Philip S. Yu · `WWW 2026` · [📄](https://doi.org/10.1145/3774904.3792138) · [💻](https://github.com/SELGroup/RagSEDE) [![](https://img.shields.io/github/stars/SELGroup/RagSEDE?style=flat&logo=github&label=&color=181717)](https://github.com/SELGroup/RagSEDE)
14. **Enhancing Event Causality Extraction With Mention-Level Causal Evidence and Global Causal Graph Reasoning** · Pu, Ruili, Li, Yang, Zhao, Jun, Wang, Suge, Li, Xiaoli, Li, Deyu, Liao, Jian, Zheng, Jianxing, Liang, Bin, Wong, Kam-Fai · `TKDE 2026` · [📄](https://doi.org/10.1109/TKDE.2026.3677381)
15. **EPIR: Capturing Promoting and Inhibiting Relationships between Events** · Dong, Bowen, Wang, Wenjun, Liu, Xueli, Qiu, Quanlin · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.1838/) · [💻](https://github.com/EveLappland/EPIR) [![](https://img.shields.io/github/stars/EveLappland/EPIR?style=flat&logo=github&label=&color=181717)](https://github.com/EveLappland/EPIR)
16. **Evaluation Pitfalls and Challenges in Multimedia Event Extraction** · Seeberger, Philipp, Freisinger, Steffen, Bocklet, Tobias, Riedhammer, Korbinian · `ACL 2026` · [📄](https://arxiv.org/abs/2606.26775) · [💻](https://github.com/seebergerph/StrictEval) [![](https://img.shields.io/github/stars/seebergerph/StrictEval?style=flat&logo=github&label=&color=181717)](https://github.com/seebergerph/StrictEval)
17. **EventWeave: A Dynamic Framework for Capturing Core and Supporting Events in Dialogue Systems** · Zhao, Zhengyi, Zhang, Shubo, Du, Yiming, Liang, Bin, Wang, Baojun, Li, Zhongyang, Li, Binyang, Wong, Kam-Fai · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.198/)
18. **EXCEEDS: Extracting Complex Events via Nugget-based Grid Modeling in Scientific Domain** · Lu, Yi-Fan, Mao, Xian-Ling, Wang, Bo, Liu, Xiao, Huang, Heyan · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.271/) · [💻](https://github.com/HammerScholar/EXCEEDS) [![](https://img.shields.io/github/stars/HammerScholar/EXCEEDS?style=flat&logo=github&label=&color=181717)](https://github.com/HammerScholar/EXCEEDS)
19. **Extracting Events Like Code: A Multi-Agent Programming Framework for Zero-Shot Event Extraction** · Guo, Quanjiang, Wang, Sijie, Zhang, Jinchuan, Zhang, Ben, Kang, Zhao, Tian, Ling, Yan, Ke · `AAAI 2026` · [📄](https://doi.org/10.1609/aaai.v40i37.40346) · [💻](https://github.com/UESTC-GQJ/Agent-Event-Coder) [![](https://img.shields.io/github/stars/UESTC-GQJ/Agent-Event-Coder?style=flat&logo=github&label=&color=181717)](https://github.com/UESTC-GQJ/Agent-Event-Coder)
20. **FinKario: Event-Enhanced Automated Construction of Financial Knowledge Graph** · Li, Xiang, Sun, Penglei, Zhou, Wanyun, Wei, Zikai, Zhang, Yongqi, Chu, Xiaowen · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.446/) · [💻](https://github.com/Jackson906E/FinKario) [![](https://img.shields.io/github/stars/Jackson906E/FinKario?style=flat&logo=github&label=&color=181717)](https://github.com/Jackson906E/FinKario)
21. **Forecasting secondary risks in emergencies: A transferable early warning framework using event logic graphs from social media** · Li, Tian, Du, Li · `IPM 2026` · [📄](https://doi.org/10.1016/j.ipm.2026.104832)
22. **Frame-Semantic Knowledge Injection for Event-Level Inference in LLMs** · Rai, Shahid Iqbal, Croce, Danilo, Basili, Roberto · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-short.55/)
23. **HTMR: Hybrid Token Masking Reinforcement Learning with Verifiable Rewards for Event Argument Extraction with Multi-Perspective Reasoning** · Luo, Jianwen, Jin, Yongkang, Hong, Yu, Yao, Jianmin · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.910/) · [💻](https://github.com/York-Gold/HTMR-EAE) [![](https://img.shields.io/github/stars/York-Gold/HTMR-EAE?style=flat&logo=github&label=&color=181717)](https://github.com/York-Gold/HTMR-EAE)
24. **Identify-Conceptualize-Align: A Schema-Adaptive Framework for Unified Entity Recognition and Event Detection** · Ren, Weicheng, Li, Zixuan, Bai, Long, Jin, Xiaolong, Guo, Jiafeng, Cheng, Xueqi · `WSDM 2026` · [📄](https://doi.org/10.1145/3773966.3777998)
25. **Incorporating Temporal Coherence to Cross-Document Event Coreference Resolution** · Chen, Xinyu, Li, Peifeng, Zhu, Qiaoming · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.1345/) · [💻](https://github.com/chenxinyu-nlp/CohTP) [![](https://img.shields.io/github/stars/chenxinyu-nlp/CohTP?style=flat&logo=github&label=&color=181717)](https://github.com/chenxinyu-nlp/CohTP)
26. **Inferring Events from Time Series using Language Models** · Tan, Mingtian, Merrill, Mike A., Gottesman, Zachary, Althoff, Tim, Evans, David, Hartvigsen, Thomas · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.157/) · [💻](https://github.com/hartvigsen-group/GAMETime) [![](https://img.shields.io/github/stars/hartvigsen-group/GAMETime?style=flat&logo=github&label=&color=181717)](https://github.com/hartvigsen-group/GAMETime)
27. **LANTERN in the Event Stream: Training-Free Temporal Knowledge Graph Forecasting by Balancing Inertia and Shifts** · Jin, Chengyuan, Chang, Ao, Zeng, Daojian, Teng, Wenhao, Liao, Xiangwen, Liu, Kang, Zhao, Jun, Chen, Yubo · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.559/)
28. **Large Language Model-Powered Query-Driven Event Timeline Summarization in Industrial Search** · Wang, Mingyue, Xie, Xingyu, Yang, Hang, Gao, Li, Su, Lixin, Chen, Ge, Yin, Dawei, Shi, Daiting · `KDD 2026` · [📄](https://arxiv.org/abs/2605.27066)
29. **Latent relation-aware graph framework for document-level Chinese financial event extraction** · Li, Shaofang, Xue, Xiaorui, Tian, Sihua, Pan, Yuting, Ren, Tingting · `IPM 2026` · [📄](https://doi.org/10.1016/j.ipm.2026.104986)
30. **Learning to Generate and Extract: A Multi-Agent Collaboration Framework for Zero-Shot Document-Level Event Arguments Extraction** · Zhang, Guangjun, Zhang, Hu, Han, Yazhou, Fan, Yue, Shao, Yuhang, Li, Ru, Tan, Hongye · `AAAI 2026` · [📄](https://doi.org/10.1609/aaai.v40i41.40767) · [💻](https://github.com/GJZhang2866/GenExtract) [![](https://img.shields.io/github/stars/GJZhang2866/GenExtract?style=flat&logo=github&label=&color=181717)](https://github.com/GJZhang2866/GenExtract)
31. **Memory Matters More: Event-Centric Memory as a Logic Map for Agent Searching and Reasoning** · Hu, Yuyang, Liu, Jiongnan, Tan, Jiejun, Zhu, Yutao, Dou, Zhicheng · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.1123/) · [💻](https://github.com/namespace-ERI/CompassMem) [![](https://img.shields.io/github/stars/namespace-ERI/CompassMem?style=flat&logo=github&label=&color=181717)](https://github.com/namespace-ERI/CompassMem)
32. **Reframing Responsibility: Framing-Aware Event Causality Identification** · Zhao, Jin, Yao, Jiayi, Hu, Xinrui, Xue, Nianwen · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.2173/)
33. **Respecting Temporal-Causal Consistency: Entity-Event Knowledge Graph for Retrieval-Augmented Generation** · Zhang, Ze Yu, Li, Zitao, Li, Yaliang, Ding, Bolin, Low, Bryan Kian Hsiang · `EACL 2026` · [📄](https://aclanthology.org/2026.eacl-long.90/) · [💻](https://github.com/zyzhang1130/EntityEventRAG) [![](https://img.shields.io/github/stars/zyzhang1130/EntityEventRAG?style=flat&logo=github&label=&color=181717)](https://github.com/zyzhang1130/EntityEventRAG)
34. **Risk-Controlled Event-Driven Cascading Updates for Knowledge Graph Consistency Restoration** · Ni, Bo, Ge, Qinwen, Fu, Haowei, Rossi, Ryan A., Liu, Xiaorui, Xu, Jiejun, Derr, Tyler · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.2111/) · [💻](https://github.com/Arstanley/cascadekg) [![](https://img.shields.io/github/stars/Arstanley/cascadekg?style=flat&logo=github&label=&color=181717)](https://github.com/Arstanley/cascadekg)
35. **RMPT: Retrieval-based multimodal prompt tuning for event detection** · Zhao, Enyuan, Nie, Jie, Huang, Lei, Song, Ning, Wei, Zhiqiang · `Pattern Recognit. 2026` · [📄](https://doi.org/10.1016/j.patcog.2025.112538)
36. **RoSE: A Role Correlation Structure-Enhanced Model for Multi-Event Argument Extraction** · Huang, Geting, Zhang, Jilong, Zhou, Kai, Yi, Zhang, Xu, Xiuyuan · `AAAI 2026` · [📄](https://doi.org/10.1609/aaai.v40i37.40374) · [💻](https://github.com/huanggeting/RoSE) [![](https://img.shields.io/github/stars/huanggeting/RoSE?style=flat&logo=github&label=&color=181717)](https://github.com/huanggeting/RoSE)
37. **Scattered Hypothesis Generation for Open-Ended Event Forecasting** · Chang, He, Tao, Zhulin, Yang, Lifang, Huang, Xianglin, Ma, Yunshan · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.855/) · [💻](https://github.com/Sambac1/SCATTER) [![](https://img.shields.io/github/stars/Sambac1/SCATTER?style=flat&logo=github&label=&color=181717)](https://github.com/Sambac1/SCATTER)
38. **Schema-Constrained Document-Level Event Argument Extraction with Lightweight LLM Fine-Tuning** · Pietrantuono, Roberto, Guerriero, Antonio, Sattari, Pouya · `ECML PKDD 2026` · [📄](https://arxiv.org/abs/2607.16808) · [💻](https://github.com/dessertlab/EAE) [![](https://img.shields.io/github/stars/dessertlab/EAE?style=flat&logo=github&label=&color=181717)](https://github.com/dessertlab/EAE)
39. **Schema-Guided Event Reasoning: A Plug-and-Play Event Reasoning Framework Based on Large Language Models** · Liu, Yuying, Zhao, Xuechen, Huang, Yanyi, Wang, Ye, Song, Xin, Zhang, Yue, Liu, Haiyan, Zhou, Bin · `AAAI 2026` · [📄](https://doi.org/10.1609/aaai.v40i38.40501)
40. **SERE: Structural Example Retrieval for Enhancing LLMs in Event Causality Identification** · Hao, Zhifeng, Chen, Zhongjie, Lu, Junhao, Yu, Shengyin, Hu, Guimin, Zhang, Keli, Cai, Ruichu, Xu, Boyan · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.2126/) · [💻](https://github.com/DMIRLAB-Group/SERE) [![](https://img.shields.io/github/stars/DMIRLAB-Group/SERE?style=flat&logo=github&label=&color=181717)](https://github.com/DMIRLAB-Group/SERE)
41. **STK-Adapter: Incorporating Evolving Graph and Event Chain for Temporal Knowledge Graph Extrapolation** · Zhao, Shuyuan, Chen, Wei, Zhang, Weijie, Hou, Xinrui, Shen, Junfeng, Shi, Boyan, Guo, Shengnan, Lin, Youfang, Wan, Huaiyu · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.905/) · [💻](https://github.com/Zhaoshuyuan0246/STK-Adapter) [![](https://img.shields.io/github/stars/Zhaoshuyuan0246/STK-Adapter?style=flat&logo=github&label=&color=181717)](https://github.com/Zhaoshuyuan0246/STK-Adapter)
42. **Structured Episodic Event Memory** · Lu, Zhengxuan, Li, Dongfang, Shi, Yukun, Wang, Beilun, Wang, Longyue, Hu, Baotian · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.277/)
43. **Suggest-Verify-Revise: A Three-Stage Document-Level Event Causality Identification with Narrative Consistency** · Su, Ya, Zhang, Hu, Qiao, Dan, Wang, YuJie, Zhao, Yunxiao, Fan, Yue, Li, Shike, Li, Ru, Tan, Hongye · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-long.871/)
44. **Thinking Bidirectionally: A Reasoning and Self-Correction Approach for Text-Based Event Prediction with Large Language Models** · Qian, Liwei, Zhang, Hang, Wu, Yiheng, Li, Yanmin, Zhu, Mengna, Liu, Lihua, Wu, Jibing · `WWW 2026` · [📄](https://doi.org/10.1145/3774904.3792306)
45. **UERLens: Understanding Event Relations in Large Language Models** · Guan, Yong, Li, Zhiyuan, Guo, Shaoru · `ACL 2026` · [📄](https://aclanthology.org/2026.acl-short.38/)
46. **WESR: A Benchmark and Strong Baseline for Word-level Event-Speech Recognition** · Yang, Chenchen, Huang, Kexin, Fan, Liwei, Tu, Qian, Jiang, Botian, Zhang, Dong, Yin, Linqi, Li, Shimin, Fei, Zhaoye, Cheng, Qinyuan, Qiu, Xipeng · `ACL Findings 2026` · [📄](https://aclanthology.org/2026.findings-acl.153/)
47. **What Happens When: Learning Temporal Orders of Events in Videos** · Ahn, Daechul, Choi, Yura, Choi, Hyeonbeom, Cho, Seongwon, Kim, San, Choi, Jonghyun · `WACV 2026` · [📄](https://arxiv.org/abs/2512.08979) · [💻](https://github.com/snumprlab/vector) [![](https://img.shields.io/github/stars/snumprlab/vector?style=flat&logo=github&label=&color=181717)](https://github.com/snumprlab/vector)
</details>

<details id="2025">
<summary>2025</summary>

1. **Adaptive Schema-aware Event Extraction with Retrieval-Augmented Generation** · Liang, Sheng, Lv, Hang, Wen, Zhihao, Wu, Yaxiong, Zhang, Yongyue, Wang, Hao, Liu, Yong · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.419/) · [💻](https://github.com/USTC-StarTeam/ASEE) [![](https://img.shields.io/github/stars/USTC-StarTeam/ASEE?style=flat&logo=github&label=&color=181717)](https://github.com/USTC-StarTeam/ASEE)
2. **A dataset for document level Chinese financial event extraction** · Chen, Yubo, Zhou, Tong, Li, Sirui, Zhao, Jun · `Sci. Data 2025` · [📄](https://doi.org/10.1038/s41597-025-05083-9) · [💻](https://github.com/tongzhou21/DocFEE) [![](https://img.shields.io/github/stars/tongzhou21/DocFEE?style=flat&logo=github&label=&color=181717)](https://github.com/tongzhou21/DocFEE)
3. **Adverse Event Extraction from Discharge Summaries: A New Dataset, Annotation Scheme, and Initial Findings** · Guellil, Imane, Andres, Salomé, Anand, Atul, Guthrie, Bruce, Zhang, Huayu, Hasan, Abul, Wu, Honghan, Alex, Beatrice · `ACL 2025` · [📄](https://doi.org/10.48550/arXiv.2506.14900)
4. **Are Triggers Needed for Document-Level Event Extraction?** · Shaar, Shaden, Chen, Wayne, Chatterjee, Maitreyi, Wang, Barry, Zhao, Wenting, Cardie, Claire · `TACL 2025` · [📄](https://doi.org/10.1162/tacl.a.51) · [💻](https://github.com/WayneChen2021/Triggers-Data) [![](https://img.shields.io/github/stars/WayneChen2021/Triggers-Data?style=flat&logo=github&label=&color=181717)](https://github.com/WayneChen2021/Triggers-Data)
5. **A Survey of Event Causality Identification: Taxonomy, Challenges, Assessment, and Prospects** · Cheng, Qing, Zeng, Zefan, Hu, Xingchen, Si, Yuehang, Liu, Zhong · `CSUR 2025` · [📄](https://doi.org/10.1145/3756009)
6. **A survey on hallucination in large language models: Principles, taxonomy, challenges, and open questions** · Huang, Lei, Yu, Weijiang, Ma, Weitao, Zhong, Weihong, Feng, Zhangyin, Wang, Haotian, Chen, Qianglong, Peng, Weihua, Feng, Xiaocheng, Qin, Bing, others · `TOIS 2025` · [📄](https://doi.org/10.1145/3703155)
7. **BEMEAE: Moving Beyond Exact Span Match for Event Argument Extraction** · Fane, Enfa, Uddin, Md Nayem, Ikumariegbe, Oghenevovwe, Kashif, Daniyal, Blanco, Eduardo, Corman, Steven · `ACL 2025` · [📄](https://doi.org/10.18653/v1/2025.naacl-long.295)
8. **Beyond Benchmarks: Building a Richer Cross-Document Event Coreference Dataset with Decontextualization** · Zhao, Jin, Tu, Jingxuan, Ye, Bingyang, Hu, Xinrui, Xue, Nianwen, Pustejovsky, James · `ACL 2025` · [📄](https://doi.org/10.18653/v1/2025.naacl-long.178)
9. **Beyond Inherent Cognition Biases in LLM-Based Event Forecasting: A Multi-Cognition Agentic Framework** · Wang, Zhen, Zhou, Xi, Yang, Yating, Ma, Bo, Wang, Lei, Dong, Rui, Anwar, Azmat · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.258/)
10. **Bi-directional feature learning-based approach for zero-shot event argument extraction** · Zhou, Ji, Shuang, Kai, Wang, Qiwei, Qian, Bing, Guo, Jinyu · `Information Processing \& Management 2025` · [📄](https://doi.org/10.1016/j.ipm.2025.104199)
11. **CascadePAIE: Reallocating Relevance for Event Roles and Event Text in Event Argument Extraction** · Yao, Chunyu, Guo, Yi · `ICASSP 2025` · [📄](https://doi.org/10.1109/ICASSP49660.2025.10888156)
12. **CLLMate: A Multimodal Benchmark for Weather and Climate Events Forecasting** · Li, Haobo, Wang, Zhaowei, Wang, Jiachen, Wang, Yueya, Lau, Alexis Kai Hon, Qu, Huamin · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.886/) · [💻](https://github.com/hobolee/CLLMate) [![](https://img.shields.io/github/stars/hobolee/CLLMate?style=flat&logo=github&label=&color=181717)](https://github.com/hobolee/CLLMate)
13. **Cross-modal event extraction via visual event grounding and semantic relation filling** · Liu, Maofu, Zhou, Bingying, Hu, Huijun, Qiu, Chen, Zhang, Xiaokang · `Information Processing \& Management 2025` · [📄](https://doi.org/10.1016/j.ipm.2024.104027)
14. **Cross-modal Multi-task Learning for Multimedia Event Extraction** · Cao, Jianwei, Hu, Yanli, Tan, Zhen, Zhao, Xiang · `AAAI 2025` · [📄](https://doi.org/10.1609/aaai.v39i11.33246)
15. **DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning** · Deepseek · `Nature 2025` · [📄](https://doi.org/10.1038/s41586-025-09422-z)
16. **DiCoRe: Enhancing Zero-shot Event Detection via Divergent-Convergent LLM Reasoning** · Parekh, Tanmay, Mehta, Kartik, Mehrabi, Ninareh, Chang, Kai-Wei, Peng, Nanyun · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.1038/) · [💻](https://github.com/PlusLabNLP/DiCoRe) [![](https://img.shields.io/github/stars/PlusLabNLP/DiCoRe?style=flat&logo=github&label=&color=181717)](https://github.com/PlusLabNLP/DiCoRe)
17. **DICP: Deep In-Context Prompt for Event Causality Identification** · Mu, Lin, Shen, Jun, Ni, Li, Sang, Lei, Wu, Zhize, Jin, Peiquan, Zhang, Yiwen · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.139/) · [💻](https://github.com/sj1071-cell/DICP) [![](https://img.shields.io/github/stars/sj1071-cell/DICP?style=flat&logo=github&label=&color=181717)](https://github.com/sj1071-cell/DICP)
18. **Document-Level Event-Argument Data Augmentation for Challenging Role Types** · Gatto, Joseph, Sharif, Omar, Seegmiller, Parker, Preum, Sarah M · `ACL 2025` · [📄](https://aclanthology.org/2025.acl-long.1221/)
19. **Dr.ECI: Infusing Large Language Models with Causal Knowledge for Decomposed Reasoning in Event Causality Identification** · Cai, Ruichu, Yu, Shengyin, Zhang, Jiahao, Chen, Wei, Xu, Boyan, Zhang, Keli · `COLING 2025` · [📄](https://aclanthology.org/2025.coling-main.628/) · [💻](https://github.com/DMIRLAB-Group/Dr.ECI) [![](https://img.shields.io/github/stars/DMIRLAB-Group/Dr.ECI?style=flat&logo=github&label=&color=181717)](https://github.com/DMIRLAB-Group/Dr.ECI)
20. **Dual-level AMR Injection for Prompt-based Event Argument Extraction** · Huang, Xiaojia, He, Ruifang, Huang, Fei · `ICASSP 2025` · [📄](https://doi.org/10.1109/ICASSP49660.2025.10888117)
21. **Dynamic Energy-Based Contrastive Learning with Multi-Stage Knowledge Verification for Event Causality Identification** · Su, Ya, Zhang, Hu, Fan, Yue, Zhang, Guangjun, Wang, YuJie, Li, Ru, Tan, Hongye · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.616/)
22. **Dynamic Grid Tagging Scheme for Event Causality Identification and Classification** · Chen, Hanxiu · `IEEE Transactions on Audio, Speech and Language Processing 2025` · [📄](https://doi.org/10.1109/taslpro.2025.3577333)
23. **Employing Discourse Coherence Enhancement to Improve Cross-Document Event and Entity Coreference Resolution** · Chen, Xinyu, Li, Peifeng, Zhu, Qiaoming · `ACL 2025` · [📄](https://aclanthology.org/2025.acl-long.1134/) · [💻](https://github.com/chenxinyu-nlp/CDCR) [![](https://img.shields.io/github/stars/chenxinyu-nlp/CDCR?style=flat&logo=github&label=&color=181717)](https://github.com/chenxinyu-nlp/CDCR)
24. **Enhancing Event Causality Identification with LLM Knowledge and Concept-Level Event Relations** · Su, Ya, Zhang, Hu, Zhang, Guangjun, Wang, Yujie, Fan, Yue, Li, Ru, Wang, Yuanlong · `COLING 2025` · [📄](https://aclanthology.org/2025.coling-main.495/)
25. **Enhancing Zero-Shot Cross-Lingual Event Argument Extraction with Language-Independent Information** · Yi, Xiruijie, Zhu, Xiaoxu, Li, Peifeng · `ICASSP 2025` · [📄](https://doi.org/10.62762/tis.2025.610574)
26. **ETRQA: A Comprehensive Benchmark for Evaluating Event Temporal Reasoning Abilities of Large Language Models** · Luo, Sigang, Liu, Yinan, Lin, Dongying, Zhai, Yingying, Wang, Bin, Yang, Xiaochun, Liu, Junpeng · `ACL Findings 2025` · [📄](https://aclanthology.org/2025.findings-acl.1198/) · [💻](https://github.com/sigangluo/ETRQA) [![](https://img.shields.io/github/stars/sigangluo/ETRQA?style=flat&logo=github&label=&color=181717)](https://github.com/sigangluo/ETRQA)
27. **Event extraction for visual: De-biasing with causality-guided attention mechanism** · Wang, Chao, Yang, Jianming, He, Qing · `Neurocomputing 2025` · [📄](https://doi.org/10.1016/j.neucom.2025.130783)
28. **Event Pattern-Instance Graph: A Multi-Round Role Representation Learning Strategy for Document-Level Event Argument Extraction** · Wan, Qizhi, Liutao, Liutao, Wan, Changxuan, Hu, Rong, Xiao, Keli, Shuai, Yuxin · `ACL Findings 2025` · [📄](https://doi.org/10.1007/978-3-540-89197-0)
29. **EventRelBench: A Comprehensive Benchmark for Evaluating Event Relation Understanding in Large Language Models** · Gong, Jie, Zheng, Biaoshuai, Hu, Qiwang · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.482/)
30. **Explicit and Implicit Data Augmentation for Social Event Detection** · Ma, Congbo, Wang, Yuxia, Wu, Jia, Yang, Jian, Du, Jing, Qiu, Zitai, Li, Qing, Wang, Hu, Nakov, Preslav · `ACL 2025` · [📄](https://doi.org/10.18653/v1/2025.acl-long.412)
31. **Extracting Military Event Temporal Relations via Relative Event Time Prediction and Virtual Adversarial Training** · Gong, Jie, Hu, Qiwang · `ACL Findings 2025` · [📄](https://doi.org/10.18653/v1/2025.findings-naacl.182)
32. **ForestCast: Open-Ended Event Forecasting with Semantic News Forest** · Yu, Zi, Wang, Shaoxiang, Li, Guozheng, Zhang, Yu, Liu, Chi Harold · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.678/) · [💻](https://github.com/bitvis2021/ForestCast) [![](https://img.shields.io/github/stars/bitvis2021/ForestCast?style=flat&logo=github&label=&color=181717)](https://github.com/bitvis2021/ForestCast)
33. **GDLLM: A Global Distance-aware Modeling Approach Based on Large Language Models for Event Temporal Relation Extraction** · Zhao, Jie, Ning, Wanting, Fei, Yuxiao, Feng, Yubo, Li, Lishuang · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.428/)
34. **GEMS: Generation-Based Event Argument Extraction via Multi-perspective Prompts and Ontology Steering** · Lin, Run, Liu, Yao, Gan, Yanglei, Cai, Yuxiang, Lan, Tian, Liu, Qiao · `ACL Findings 2025` · [📄](https://doi.org/10.18653/v1/2025.findings-acl.1353)
35. **How do LLMs’ Preferences Affect Event Argument Extraction? CAT: Addressing Preference Traps in Unsupervised EAE** · Wei, Yunhao, Shuang, Kai, Li, Zhiyi, Mao, Chenrui · `ACL Findings 2025` · [📄](https://doi.org/10.18653/v1/2025.findings-acl.1000)
36. **Hypergraph convolutional networks with multi-ordering relations for cross-document event coreference resolution** · Zhao, Wenbin, Zhang, Yuhang, Wu, Di, Wu, Feng, Jain, Neha · `Inf. Fusion 2025` · [📄](https://doi.org/10.1016/j.inffus.2024.102769)
37. **Improving cross-document event coreference resolution by discourse coherence and structure** · Chen, Xinyu, Li, Peifeng, Zhu, Qiaoming · `IPM 2025` · [📄](https://doi.org/10.1016/j.ipm.2025.104085)
38. **Instruction-Tuning LLMs for Event Extraction with Annotation Guidelines** · Srivastava, Saurabh, Pati, Sweta, Yao, Ziyu · `ACL Findings 2025` · [📄](https://doi.org/10.48550/arXiv.2502.16377)
39. **Large Language Model-Based Event Relation Extraction with Rationales** · Hu, Zhilei, Li, Zixuan, Jin, Xiaolong, Bai, Long, Guo, Jiafeng, Cheng, Xueqi · `COLING 2025` · [📄](https://www.semanticscholar.org/paper/dd661e5bb96575102fc9df6ffca04631c0a03ef6)
40. **LegalCore: A Dataset for Event Coreference Resolution in Legal Documents** · Wei, Kangda, Shi, Xi, Tong, Jonathan, Sai Ramana Reddy, Natarajan, Anandhavelu, Jain, Rajiv, Garimella, Aparna, Huang, Ruihong · `ACL Findings 2025` · [📄](https://www.semanticscholar.org/search?q=%7BL%7Degal%7BC%7Dore%3A+A+Dataset+for+Event+Coreference+Resolution+in+Legal+Documents)
41. **LexTime: A Benchmark for Temporal Ordering of Legal Events** · Barale, Claire, Barrett, Leslie, Bajaj, Vikram Sunil, Rovatsos, Michael · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.280/)
42. **LLMs as World Models: Data-Driven and Human-Centered Pre-Event Simulation for Disaster Impact Assessment** · Li, Lingyao, Li, Dawei, Ou, Zhenhui, Xu, Xiaoran, Liu, Jingxiao, Ma, Zihui, Yu, Runlong, Deng, Min · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.153/) · [💻](https://github.com/Lingyao1219/llm-disaster-simulation) [![](https://img.shields.io/github/stars/Lingyao1219/llm-disaster-simulation?style=flat&logo=github&label=&color=181717)](https://github.com/Lingyao1219/llm-disaster-simulation)
43. **Logic Induced High-Order Reasoning Network for Event-Event Relation Extraction** · Huang, Peixin, Zhao, Xiang, Hu, Minghao, Tan, Zhen, Xiao, Weidong · `AAAI 2025` · [📄](https://ojs.aaai.org/index.php/AAAI/article/view/34589)
44. **MAQInstruct: Instruction-based Unified Event Relation Extraction** · Xu, Jun, Sun, Mengshu, Zhang, Zhiqiang, Zhou, Jun · `WWW 2025` · [📄](https://doi.org/10.1145/3701716.3715457)
45. **METok: Multi-Stage Event-based Token Compression for Efficient Long Video Understanding** · Wang, Mengyue, Chen, Shuo, Kersting, Kristian, Tresp, Volker, Ma, Yunpu · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.954/) · [💻](https://github.com/mnyuew/METok) [![](https://img.shields.io/github/stars/mnyuew/METok?style=flat&logo=github&label=&color=181717)](https://github.com/mnyuew/METok)
46. **Mining the Past with Dual Criteria: Integrating Three types of Historical Information for Context-aware Event Forecasting** · Ma, Rong, Wang, Lei, Yang, Yating, Ma, Bo, Dong, Rui, Yang, Fengyi, Ahmat, Ahtamjan, Lu, Kaiwen, Wang, Xinyue · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.413/) · [💻](https://github.com/wooden070/ITHI) [![](https://img.shields.io/github/stars/wooden070/ITHI?style=flat&logo=github&label=&color=181717)](https://github.com/wooden070/ITHI)
47. **MMD-ERE: Multi-Agent Multi-Sided Debate for Event Relation Extraction** · Guan, Yong, Peng, Hao, Hou, Lei, Li, Juanzi · `COLING 2025` · [📄](https://www.semanticscholar.org/paper/0ef97927bb44bff11e8cd0642cb88ba678ab2f58)
48. **Multi-Document Event Extraction Using Large and Small Language Models** · Min, Qingkai, Qu, Zitian, Guo, Qipeng, Hu, Xiangkun, Zhang, Zheng, Zhang, Yue · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.972/) · [💻](https://github.com/taolusi/MEET) [![](https://img.shields.io/github/stars/taolusi/MEET?style=flat&logo=github&label=&color=181717)](https://github.com/taolusi/MEET)
49. **Multi-document Summarization through Multi-document Event Relation Graph Reasoning in LLMs: a case study in Framing Bias Mitigation** · Lei, Yuanyuan, Huang, Ruihong · `ACL 2025` · [📄](https://arxiv.org/abs/2506.12978)
50. **Multimedia event extraction based on multimodal low-dimensional feature representation space** · Cui, Yiming, Sun, Bin, Jiang, Tao, Cui, Hongrui · `Signal, Image and Video Processing 2025` · [📄](https://doi.org/10.1007/s11760-025-03999-8)
51. **Multimedia Event Extraction with LLM Knowledge Editing** · Yu, Jiaao, Lin, Yijing, Gao, Zhipeng, Qiu, Xuesong, Rui, Lanlan · `EMNLP 2025` · [📄](https://doi.org/10.18653/v1/2025.emnlp-main.205)
52. **On the Role of Entity and Event Level Conceptualization in Generalizable Reasoning: A Survey of Tasks, Methods, Applications, and Future Directions** · Wang, Weiqi, Fang, Tianqing, Shi, Haochen, Xu, Baixuan, Ding, Wenxuan, Zhang, Liyu, Fan, Wei, Bai, Jiaxin, Li, Haoran, Liu, Xin, Song, Yangqiu · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.122/)
53. **Pred-ID: Future event prediction based on event type schema mining by graph induction and deduction** · Rong, Huan, Chen, Zhongfeng, Lu, Zhenyu, Xu, Xiao-ke, Huang, Kai, Sheng, Victor S · `Inf. Fusion 2025` · [📄](https://doi.org/10.1016/j.inffus.2024.102819)
54. **REAR: Reinforced Reasoning Optimization for Event Argument Extraction with Relation-Aware Support** · Luo, Jianwen, Hong, Yu, Yang, Shuai, Yao, Jianmin · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.421/)
55. **Reflective Agreement: Combining Self-Mixture of Agents with a Sequence Tagger for Robust Event Extraction** · Haji, Fatemeh, Bethany, Mazal, Chiang, Cho-Yu Jason, Rios, Anthony, Najafirad, Peyman · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.1550/)
56. **REGen: A Reliable Evaluation Framework for Generative Event Argument Extraction** · Sharif, Omar, Gatto, Joseph, Basak, Madhusudan, Preum, Sarah Masud · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.649/) · [💻](https://github.com/Omar-Sharif/REGen) [![](https://img.shields.io/github/stars/Omar-Sharif/REGen?style=flat&logo=github&label=&color=181717)](https://github.com/Omar-Sharif/REGen)
57. **Retrieval-Enhanced Few-Shot Prompting for Speech Event Extraction** · Gedeon, Máté · `arXiv 2025` · [📄](https://doi.org/10.48550/arXiv.2504.21372)
58. **Revisiting Classical Chinese Event Extraction with Ancient Literature Information** · Bao, Xiaoyi, Wang, Zhongqing, Gu, Jinghang, Huang, Chu-Ren · `ACL 2025` · [📄](https://www.semanticscholar.org/search?q=Revisiting+Classical+%7BC%7Dhinese+Event+Extraction+with+Ancient+Literature+Information)
59. **RiTTA: Modeling Event Relations in Text-to-Audio Generation** · He, Yuhang, Jain, Yash, Liu, Xubo, Markham, Andrew, Vineet, Vibhav · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.173/) · [💻](https://github.com/yuhanghe01/RiTTA) [![](https://img.shields.io/github/stars/yuhanghe01/RiTTA?style=flat&logo=github&label=&color=181717)](https://github.com/yuhanghe01/RiTTA)
60. **RUIE: Retrieval-based Unified Information Extraction using Large Language Model** · Liao, Xincheng, Duan, Junwen, Huang, Yixi, Wang, Jianxin · `COLING 2025` · [📄](https://doi.org/10.48550/arXiv.2409.11673)
61. **Rule-Guided Extraction: A Hierarchical Rule Optimization Framework for Document-Level Event Argument Extraction** · Zuo, Yue, Fei, Yuxiao, Ning, Wanting, Huang, Jiayi, Feng, Yubo, Li, Lishuang · `EMNLP Findings 2025` · [📄](https://aclanthology.org/2025.findings-emnlp.1154/)
62. **SciEvent: Benchmarking Multi-domain Scientific Event Extraction** · Dong, Bofu, Shah, Pritesh, Sonawane, Sumedh, Banerjee, Tiyasha, Brady, Erin, Du, Xinya, Jiang, Ming · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.871/) · [💻](https://github.com/desdai/SciEvent) [![](https://img.shields.io/github/stars/desdai/SciEvent?style=flat&logo=github&label=&color=181717)](https://github.com/desdai/SciEvent)
63. **Seeing the Same Story Differently: Framing-Divergent Event Coreference for Computational Framing Analysis** · Zhao, Jin, Hu, Xinrui, Xue, Nianwen · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.1440/) · [💻](https://github.com/jinzhao3611/freco) [![](https://img.shields.io/github/stars/jinzhao3611/freco?style=flat&logo=github&label=&color=181717)](https://github.com/jinzhao3611/freco)
64. **Semantic and Sentiment Dual-Enhanced Generative Model for Script Event Prediction** · Wu, Feiyang, Huang, Peixin, Hu, Yanli, Tan, Zhen, Zhao, Xiang · `COLING 2025` · [📄](https://aclanthology.org/2025.coling-main.622/)
65. **SEOE: A Scalable and Reliable Semantic Evaluation Framework for Open Domain Event Detection** · Lu, Yi-Fan, Mao, Xian-Ling, Lan, Tian, Zhang, Tong, Zhu, Yu-Shi, Huang, Heyan · `ACL 2025` · [📄](https://www.semanticscholar.org/search?q=%7BSEOE%7D%3A+A+Scalable+and+Reliable+Semantic+Evaluation+Framework+for+Open+Domain+Event+Detection)
66. **Sherlock: Towards Multi-scene Video Abnormal Event Extraction and Localization via a Global-local Spatial-sensitive LLM** · Ma, Junxiao, Wang, Jingjing, Luo, Jiamin, Yu, Peiying, Zhou, Guodong · `WWW 2025` · [📄](https://doi.org/10.1145/3696410.3714617)
67. **Situational scene graph for structured human-centric situation understanding** · Sugandhika, Chinthani, Li, Chen, Rajan, Deepu, Fernando, Basura · `WACV 2025` · [📄](https://doi.org/10.1109/WACV61041.2025.00893)
68. **SNaRe: Domain-aware Data Generation for Low-Resource Event Detection** · Parekh, Tanmay, Dong, Yuxuan, Bandarkar, Lucas, Kim, Artin, Hsu, I-Hung, Chang, Kai-Wei, Peng, Nanyun · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.1039/) · [💻](https://github.com/PlusLabNLP/SNaRe) [![](https://img.shields.io/github/stars/PlusLabNLP/SNaRe?style=flat&logo=github&label=&color=181717)](https://github.com/PlusLabNLP/SNaRe)
69. **Soft Syntactic Reinforcement for Neural Event Extraction** · Hao, Anran, Su, Jian, Sun, Shuo, Sen, Teo Yong · `ACL 2025` · [📄](https://doi.org/10.18653/v1/2025.naacl-long.479)
70. **Text is All You Need: LLM-enhanced Incremental Social Event Detection** · Qiu, Zitai, Ma, Congbo, Wu, Jia, Yang, Jian · `ACL 2025` · [📄](https://doi.org/10.18653/v1/2025.acl-long.233)
71. **Towards Event Extraction with Massive Types: LLM-based Collaborative Annotation and Partitioning Extraction** · Liu, Wenxuan, Li, Zixuan, Bai, Long, Zuo, Yuxin, Xu, Daozhu, Jin, Xiaolong, Guo, Jiafeng, Cheng, Xueqi · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.1743/)
72. **Uncovering the Bigger Picture: Comprehensive Event Understanding Via Diverse News Retrieval** · Tang, Yixuan, Shi, Yuanyuan, Sun, Yiqun, Tung, Anthony Kum Hoe · `EMNLP 2025` · [📄](https://aclanthology.org/2025.emnlp-main.1722/) · [💻](https://github.com/tangyixuan/NEWSCOPE) [![](https://img.shields.io/github/stars/tangyixuan/NEWSCOPE?style=flat&logo=github&label=&color=181717)](https://github.com/tangyixuan/NEWSCOPE)
</details>




<details id="2024">
<summary>2024</summary>

1. **A joint framework with heterogeneous-relation-aware graph and multi-channel label enhancing strategy for event causality extraction** · Pu, Ruili, Li, Yang, Zhao, Jun, Wang, Suge, Li, Deyu, Liao, Jian, Zheng, Jianxing · `AAAI 2024` · [📄](https://doi.org/10.1609/aaai.v38i17.29853)
2. **A Multifocal Graph-Based Neural Network Scheme for Topic Event Extraction** · Wan, Qizhi, Wan, Changxuan, Xiao, Keli, Hu, Rong, Liu, Dexi, Liao, Guoqiong, Liu, Xiping, Shuai, Yuxin · `TOIS 2024` · [📄](https://doi.org/10.1145/3696353)
3. **A Novel Corpus of Annotated Medical Imaging Reports and Information Extraction Results Using BERT-based Language Models** · Park, Namu, Lybarger, Kevin, Ramachandran, Giridhar Kaushik, Lewis, Spencer, Damani, Aashka, Uzuner, Özlem, Gunn, Martin, Yetisgen, Meliha · `COLING 2024` · [📄](https://doi.org/10.48550/arXiv.2403.18975)
4. **A semantic mention graph augmented model for document-level event argument extraction** · Zhang, Jian, Yang, Changlin, Zhu, Haiping, Lin, Qika, Xu, Fangzhi, Liu, Jun · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2403.09721)
5. **ACES: Automatic Cohort Extraction System for Event-Stream Datasets** · Justin Xu, Jack Gallifant, Alistair E. W. Johnson, Matthew B. A. McDermott · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2406.19653)
6. **Back to the Future: Towards Explainable Temporal Reasoning with Large Language Models** · Yuan, Chenhan, Xie, Qianqian, Huang, Jimin, Ananiadou, Sophia · `WWW 2024` · [📄](https://www.semanticscholar.org/search?q=Back+to+the+Future%3A+Towards+Explainable+Temporal+Reasoning+with+Large+Language+Models)
7. **Beyond exact match: Semantically reassessing event extraction by large language models** · Lu, Yi-Fan, Mao, Xian-Ling, Lan, Tian, Huang, Heyan, Xu, Chen, Gao, Xiaoyan · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2410.09418)
8. **Beyond grounding: extracting fine-grained event hierarchies across modalities** · Ayyubi, Hammad, Thomas, Christopher, Chum, Lovish, Lokesh, Rahul, Chen, Long, Niu, Yulei, Lin, Xudong, Feng, Xuande, Koo, Jaywon, Ray, Sounak, others · `AAAI 2024` · [📄](https://doi.org/10.1609/aaai.v38i16.29718)
9. **Biomedical Event Extraction as Semantic Segmentation** · Liangyu Gao, Zhihao Yang, Jinzhong Ning, Kai Ma, Lei Wang, Wei Liu, Yin Zhang, Ling Luo, Bo Xu, Jian Wang, Yumeng Yang, Zhehuan Zhao, Yuanyuan Sun, Hongfei Lin · `Proceedings of BIBM 2024` · [📄](https://doi.org/10.1109/BIBM62325.2024.10822823)
10. **CFinDEE: A Chinese Fine-Grained Financial Dataset for Document-Level Event Extraction** · Zhang, Tian, Liu, Maofu, Zhou, Bingying · `WWW 2024` · [📄](https://doi.org/10.1145/3589335.3651921)
11. **CMBEE: A constraint-based multi-task learning framework for biomedical event extraction** · Jing-Hao Hu, Buzhou Tang, Nan Lyu, Yuxin He, Ying Xiong · `Journal of biomedical informatics 2024` · [📄](https://doi.org/10.1016/j.jbi.2024.104599)
12. **CollabKG: A Learnable Human-Machine-Cooperative Information Extraction Toolkit for (Event) Knowledge Graph Construction** · Wei, Xiang, Chen, Yufeng, Cheng, Ning, Cui, Xingyu, Xu, Jinan, Han, Wenjuan · `COLING 2024` · [📄](https://doi.org/10.48550/arXiv.2307.00769)
13. **Debate as Optimization: Adaptive Conformal Prediction and Diverse Retrieval for Event Extraction** · Wang, Sijia, Huang, Lifu · `ACL Findings 2024` · [📄](https://doi.org/10.48550/arXiv.2406.12197)
14. **DEGAP: Dual Event-Guided Adaptive Prefixes for Templated-Based Event Argument Extraction with Slot Querying** · Wang, Guanghui, Liu, Dexi, Nie, Jian-Yun, Wan, Qizhi, Hu, Rong, Liu, Xiping, Liu, Wanlong, Liu, Jiaming · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2405.13325)
15. **Demonstration Retrieval-Augmented Generative Event Argument Extraction** · He, Shiming, Hong, Yu, Yang, Shuai, Yao, Jianmin, Zhou, Guodong · `COLING 2024` · [📄](https://www.semanticscholar.org/search?q=Demonstration+Retrieval-Augmented+Generative+Event+Argument+Extraction)
16. **Double Mixture: Towards Continual Event Detection from Speech** · Kang, Jingqi, Wu, Tongtong, Zhao, Jinming, Wang, Guitao, Wei, Yinwei, Yang, Hao, Qi, Guilin, Li, Yuan-Fang, Haffari, Gholamreza · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2404.13289)
17. **Emancipating Event Extraction from the Constraints of Long-Tailed Distribution Data Utilizing Large Language Models** · Kan, Zhigang, Peng, Liwen, Qiao, Linbo, Li, Dongsheng · `COLING 2024` · [📄](https://www.semanticscholar.org/search?q=Emancipating+Event+Extraction+from+the+Constraints+of+Long-Tailed+Distribution+Data+Utilizing+Large+Language+Models)
18. **Employing Glyphic Information for Chinese Event Extraction with Vision-Language Model** · Bao, Xiaoyi, Gu, Jinghang, Wang, Zhongqing, Qiang, Minjie, Huang, Chu-Ren · `ACL Findings 2024` · [📄](https://doi.org/10.18653/v1/2024.findings-emnlp.58)
19. **Enhancing Cross-Document Event Coreference Resolution by Discourse Structure and Semantic Information** · Qiang Gao, Bobo Li, Zixiang Meng, Yunlong Li, Jun Zhou, Fei Li, Chong Teng, Donghong Ji · `LREC-COLING 2024` · [📄](https://doi.org/10.48550/arXiv.2406.15990)
20. **Event Detection from Social Media for Epidemic Prediction** · Parekh, Tanmay, Mac, Anh, Yu, Jiarui, Dong, Yuxuan, Shahriar, Syed, Liu, Bonnie, Yang, Eric, Huang, Kuan-Hao, Wang, Wei, Peng, Nanyun, Chang, Kai-Wei · `ACL 2024` · [📄](https://doi.org/10.48550/arXiv.2404.01679)
21. **Event Extraction in Basque: Typologically Motivated Cross-Lingual Transfer-Learning Analysis** · Zubillaga, Mikel, Sainz, Oscar, Estarrona, Ainara, Lopez de Lacalle, Oier, Agirre, Eneko · `COLING 2024` · [📄](https://www.semanticscholar.org/search?q=Event+Extraction+in+%7BB%7Dasque%3A+Typologically+Motivated+Cross-Lingual+Transfer-Learning+Analysis)
22. **Event Grounded Criminal Court View Generation with Cooperative (Large) Language Models** · Linan Yue, Qi Liu, Lili Zhao, Li Wang, Weibo Gao, Yanqing An · `SIGIR 2024` · [📄](https://doi.org/10.1145/3626772.3657698)
23. **Event-Arguments Extraction Corpus and Modeling using BERT for Arabic** · Aljabari, Alaa, Duaibes, Lina, Jarrar, Mustafa, Khalilia, Mohammed · `Proceedings of Second Arabic Natural Language Processing Conference 2024` · [📄](https://doi.org/10.48550/arXiv.2407.21153)
24. **Explicit, Implicit, and Scattered: Revisiting Event Extraction to Capture Complex Arguments** · Sharif, Omar, Gatto, Joseph, Basak, Madhusudan, Preum, Sarah Masud · `EMNLP 2024` · [📄](https://doi.org/10.48550/arXiv.2410.03594)
25. **GenEARL: A Training-Free Generative Framework for Multimodal Event Argument Role Labeling** · Bansal, Hritik, Kung, Po-Nien, Brantingham, P Jeffrey, Chang, Kai-Wei, Peng, Nanyun · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2404.04763)
26. **General Collaborative Framework between Large Language Model and Experts for Universal Information Extraction** · Bao, K, Wang, Ning · `ACL Findings 2024` · [📄](https://doi.org/10.18653/v1/2024.findings-emnlp.4)
27. **Generalized Event Cameras** · Varun Sundar, Matthew Dutson, Andrei Ardelean, Claudio Bruschini, Edoardo Charbon, Mohit Gupta · `CVPR 2024` · [📄](https://doi.org/10.1109/CVPR52733.2024.02362)
28. **Generating Harder Cross-document Event Coreference Resolution Datasets using Metaphoric Paraphrasing** · Ahmed, Shafiuddin Rehan, Wang, Zhiyong Eric, Baker, George Arthur, Stowe, Kevin, Martin, James H · `ACL 2024` · [📄](https://doi.org/10.48550/arXiv.2407.11988)
29. **Generating Uncontextualized and Contextualized Questions for Document-Level Event Argument Extraction** · Uddin, Md Nayem, George, Enfa, Blanco, Eduardo, Corman, Steven · `ACL 2024` · [📄](https://doi.org/10.48550/arXiv.2404.04770)
30. **Generative Biomedical Event Extraction With Constrained Decoding Strategy** · Su, Fangfang, Teng, Chong, Li, Fei, Li, Bobo, Zhou, Jun, Ji, Donghong · `IEEE/ACM Transactions on Computational Biology and Bioinformatics 2024` · [📄](https://doi.org/10.1109/TCBB.2024.3480088)
31. **GoLLIE: Annotation Guidelines improve Zero-Shot Information-Extraction** · Oscar Sainz, Iker García-Ferrero, Rodrigo Agerri, Oier Lopez de Lacalle, German Rigau, Eneko Agirre · `ICLR 2024` · [📄](https://doi.org/10.48550/arXiv.2310.03668)
32. **GPT-4o System Card** · OpenAI · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2410.21276)
33. **Harvesting Events from Multiple Sources: Towards a Cross-Document Event Extraction Paradigm** · Gao, Qiang, Meng, Zixiang, Li, Bobo, Zhou, Jun, Li, Fei, Teng, Chong, Ji, Donghong · `ACL Findings 2024` · [📄](https://doi.org/10.48550/arXiv.2406.16021)
34. **Improving Event Definition Following For Zero-Shot Event Detection** · Cai, Zefan, Kung, Po-Nien, Suvarna, Ashima, Ma, Mingyu, Bansal, Hritik, Chang, Baobao, Brantingham, P. Jeffrey, Wang, Wei, Peng, Nanyun · `ACL 2024` · [📄](https://doi.org/10.48550/arXiv.2403.02586)
35. **Improving Large Language Models in Event Relation Logical Prediction** · Chen, Meiqi, Ma, Yubo, Song, Kaitao, Cao, Yixin, Zhang, Yan, Li, Dongsheng · `ACL 2024` · [📄](https://doi.org/10.18653/v1/2024.acl-long.512)
36. **Instructie: A bilingual instruction-based information extraction dataset** · Gui, Honghao, Qiao, Shuofei, Zhang, Jintian, Ye, Hongbin, Sun, Mengshu, Liang, Lei, Pan, Jeff Z, Chen, Huajun, Zhang, Ningyu · `WWW 2024` · [📄](https://doi.org/10.48550/arXiv.2305.11527)
37. **Is a large language model a good annotator for event extraction?** · Chen, Ruirui, Qin, Chengwei, Jiang, Weifeng, Choi, Dongkyu · `AAAI 2024` · [📄](https://doi.org/10.1609/aaai.v38i16.29730)
38. **LFDe: A Lighter, Faster and More Data-Efficient Pre-training Framework for Event Extraction** · Kan, Zhigang, Peng, Liwen, Gao, Yifu, Liu, Ning, Qiao, Linbo, Li, Dongsheng · `WWW 2024` · [📄](https://doi.org/10.1145/3589334.3645318)
39. **LLMs Learn Task Heuristics from Demonstrations: A Heuristic-Driven Prompting Strategy for Document-Level Event Argument Extraction** · Zhou, Hanzhang, Qian, Junlang, Feng, Zijian, Hui, Lu, Zhu, Zixiao, Mao, Kezhi · `ACL 2024` · [📄](https://doi.org/10.18653/v1/2024.acl-long.647)
40. **MMUTF: Multimodal Multimedia Event Argument Extraction with Unified Template Filling** · Seeberger, Philipp, Wagner, Dominik, Riedhammer, Korbinian · `ACL Findings 2024` · [📄](https://www.semanticscholar.org/search?q=MMUTF%3A+Multimodal+Multimedia+Event+Argument+Extraction+with+Unified+Template+Filling)
41. **Multi-grained gradual inference model for multimedia event extraction** · Liu, Yang, Liu, Fang, Jiao, Licheng, Bao, Qianyue, Sun, Long, Li, Shuo, Li, Lingling, Liu, Xu · `IEEE Transactions on Circuits and Systems for Video Technology 2024` · [📄](https://doi.org/10.1109/TCSVT.2024.3402242)
42. **Multiple Optimization with Retrieval-Augmented Generation and Fine-Grained Denoising for Biomedical Event Causal Relation Extraction** · Zhao, Jie, Li, Lishuang, Ning, Wanting, Hao, Jing, Fei, Yuxiao, Huang, Jiayi · `Proceedings of BIBM 2024` · [📄](https://doi.org/10.1109/BIBM62325.2024.10822677)
43. **Prompt for extraction: Multiple templates choice model for event extraction** · Peng, Jiaren, Yang, Wenzhong, Wei, Fuyuan, He, Liang · `Knowledge-based systems 2024` · [📄](https://doi.org/10.1016/j.knosys.2024.111544)
44. **Qwen2-VL Technical Report** · Qwen Team · `Unknown venue 2024` · [📄](https://qwenlm.github.io/blog/qwen2-vl/)
45. **Recognizing Everything from All Modalities at Once: Grounded Multimodal Universal Information Extraction** · Zhang, Meishan, Fei, Hao, Wang, Bin, Wu, Shengqiong, Cao, Yixin, Li, Fei, Zhang, Min · `ACL (Findings) 2024` · [📄](https://doi.org/10.48550/arXiv.2406.03701)
46. **Schema-based Data Augmentation for Event Extraction** · Jin, Xiaomeng, Ji, Heng · `COLING 2024` · [📄](https://www.semanticscholar.org/paper/7e249cf70561724a5da39c78b47242e9d7b040d0)
47. **Semantic frame extraction in multilingual olfactory events** · Menini, Stefano · `COLING 2024` · [📄](https://www.semanticscholar.org/paper/e6d9fbb073a3b0b035a37bcbd3a92d06ccac91ad)
48. **SpeechEE: A novel benchmark for speech event extraction** · Wang, Bin, Zhang, Meishan, Fei, Hao, Zhao, Yu, Li, Bobo, Wu, Shengqiong, Ji, Wei, Zhang, Min · `ACM MM 2024` · [📄](https://doi.org/10.1145/3664647.3680669)
49. **STAR: boosting low-resource information extraction by structure-to-text data generation with large language models** · Ma, Mingyu Derek, Wang, Xiaoxuan, Kung, Po-Nien, Brantingham, P Jeffrey, Peng, Nanyun, Wang, Wei · `AAAI 2024` · [📄](https://doi.org/10.1609/aaai.v38i17.29839)
50. **StructAM: Enhancing Address Matching through Semantic Understanding of Structure-aware Information** · Zhang, Zhaoqi, Balsebre, Pasquale, Luo, Siqiang, Hai, Zhen, Huang, Jiangping · `COLING 2024` · [📄](https://www.semanticscholar.org/paper/1e6aa07c85f9a5b7b9f47f983b89d778ad3c28e6)
51. **Targeted Augmentation for Low-Resource Event Extraction** · Wang, Sijia, Huang, Lifu · `ACL Findings 2024` · [📄](https://doi.org/10.48550/arXiv.2405.08729)
52. **Thinking about how to extract: Energizing LLMs' emergence capabilities for document-level event argument extraction** · Shuang, Kai, Zhouji, Zhouji, Qiwei, Wang, Guo, Jinyu · `ACL Findings 2024` · [📄](https://doi.org/10.18653/v1/2024.findings-acl.328)
53. **Towards Better Question Generation in QA-based Event Extraction** · Hong, Zijin, Liu, Jian · `ACL Findings 2024` · [📄](https://www.semanticscholar.org/search?q=Towards+Better+Question+Generation+in+QA-based+Event+Extraction)
54. **Towards event extraction from speech with contextual clues** · Kang, Jingqi, Wu, Tongtong, Zhao, Jinming, Wang, Guitao, Qi, Guilin, Li, Yuan-Fang, Haffari, Gholamreza · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2401.15385)
55. **ULTRA: Unleash LLMs’ Potential for Event Argument Extraction through Hierarchical Modeling and Pair-wise Self-Refinement** · Zhang, Xinliang Frederick, Blum, Carter, Choji, Temma, Shah, Shalin, Vempala, Alakananda · `ACL Findings 2024` · [📄](https://www.semanticscholar.org/search?q=ULTRA%3A+Unleash+LLMs%E2%80%99+Potential+for+Event+Argument+Extraction+through+Hierarchical+Modeling+and+Pair-wise+Self-Refinement)
56. **Umie: Unified multimodal information extraction with instruction tuning** · Sun, Lin, Zhang, Kai, Li, Qingyuan, Lou, Renze · `AAAI 2024` · [📄](https://doi.org/10.48550/arXiv.2401.03082)
57. **Unexpected Phenomenon: LLMs' Spurious Associations in Information Extraction** · Zhang, Weiyan, Lu, Wanpeng, Wang, Jiacheng, Wang, Yating, Chen, Lihan, Jiang, Haiyun, Liu, Jingping, Ruan, Tong · `ACL Findings 2024` · [📄](https://doi.org/10.18653/v1/2024.findings-acl.545)
58. **Video event extraction with multi-view interaction knowledge distillation** · Wei, Kaiwen, Du, Runyan, Jin, Li, Liu, Jian, Yin, Jianhua, Zhang, Linhao, Liu, Jintao, Liu, Nayu, Zhang, Jingyuan, Guo, Zhi · `AAAI 2024` · [📄](https://doi.org/10.1609/aaai.v38i17.29891)
59. **wav2graph: A Framework for Supervised Learning Knowledge Graph from Speech** · Le-Duc, Khai, Dang, Quy-Anh, Pham, Tan-Hanh, Hy, Truong-Son · `arXiv 2024` · [📄](https://doi.org/10.48550/arXiv.2408.04174)
60. **ADELIE: Aligning Large Language Models on Information Extraction** · Qi, Yunjia, Peng, Hao, Wang, Xiaozhi, Xu, Bin, Hou, Lei, Li, Juanzi · `EMNLP 2024` · [📄](https://doi.org/10.48550/arXiv.2405.05008)
61. **BKEE: Pioneering Event Extraction in the Vietnamese Language** · Nguyen, Thi-Nhung, Tran, Bang Tien, Luu, Trong-Nghia, Nguyen, Thien Huu, Nguyen, Kiem-Hieu · `COLING 2024` · [📄](https://www.semanticscholar.org/search?q=%7BBKEE%7D%3A+Pioneering+Event+Extraction+in+the+%7BV%7Dietnamese+Language)
62. **CEAN: Contrastive Event Aggregation Network with LLM-based Augmentation for Event Extraction** · Meng, Zihao, Liu, Tao, Zhang, Heng, Feng, Kai, Zhao, Peng · `ACL 2024` · [📄](https://doi.org/10.18653/v1/2024.eacl-long.19)
63. **CMNEE:A Large-Scale Document-Level Event Extraction Dataset Based on Open-Source Chinese Military News** · Zhu, Mengna, Xu, Zijie, Zeng, Kaisheng, Xiao, Kaiming, Wang, Mao, Ke, Wenjun, Huang, Hongbin · `COLING 2024` · [📄](https://doi.org/10.48550/arXiv.2404.12242)
64. **DEIE: Benchmarking Document-level Event Information Extraction with a Large-scale Chinese News Dataset** · Ren, Yubing, Cao, Yanan, Li, Hao, Li, Yingjie, Ma, Zixuan ZM, Fang, Fang, Guo, Ping, Ma, Wei · `COLING 2024` · [📄](https://www.semanticscholar.org/search?q=%7BDEIE%7D%3A+Benchmarking+Document-level+Event+Information+Extraction+with+a+Large-scale+%7BC%7Dhinese+News+Dataset)
65. **EDEN: A Dataset for Event Detection in Norwegian News** · Touileb, Samia, Murstad, Jeanett, M\aehlum, Petter, Steskal, Lubos, Storset, Lilja Charlotte, You, Huiling, \Ovrelid, Lilja · `COLING 2024` · [📄](https://www.semanticscholar.org/search?q=%7BEDEN%7D%3A+A+Dataset+for+Event+Detection+in+%7BN%7Dorwegian+News)
66. **KnowCoder: Coding Structured Knowledge into LLMs for Universal Information Extraction** · Li, Zixuan, Zeng, Yutao, Zuo, Yuxin, Ren, Weicheng, Liu, Wenxuan, Su, Miao, Guo, Yucan, Liu, Yantao, Lixiang, Lixiang, Hu, Zhilei, Bai, Long, Li, Wei, Liu, Yidan, Yang, Pan, Jin, Xiaolong, Guo, Jiafeng, Cheng, Xueqi · `ACL 2024` · [📄](https://www.semanticscholar.org/search?q=%7BK%7Dnow%7BC%7Doder%3A+Coding+Structured+Knowledge+into+%7BLLM%7Ds+for+Universal+Information+Extraction)
67. **LC4EE: LLMs as Good Corrector for Event Extraction** · Zhu, Mengna, Zeng, Kaisheng, JibingWu, JibingWu, Liu, Lihua, Huang, Hongbin, Hou, Lei, Li, Juanzi · `ACL Findings 2024` · [📄](https://www.semanticscholar.org/search?q=%7BLC%7D4%7BEE%7D%3A+%7BLLM%7Ds+as+Good+Corrector+for+Event+Extraction)
68. **MCECR: A Novel Dataset for Multilingual Cross-Document Event Coreference Resolution** · Pouran Ben Veyseh, Amir, Lai, Viet Dac, Nguyen, Chien, Dernoncourt, Franck, Nguyen, Thien · `ACL Findings 2024` · [📄](https://www.semanticscholar.org/search?q=%7BMCECR%7D%3A+A+Novel+Dataset+for+Multilingual+Cross-Document+Event+Coreference+Resolution)
69. **OEE-CFC: A Dataset for Open Event Extraction from Chinese Financial Commentary** · Wan, Qizhi, Wan, Changxuan, Hu, Rong, Liu, Dexi, Wenwu, Xu, Xu, Kang, Meihua, Zou, Tao, Liu, Yang, Jie, Xiong, Zhenwei · `ACL Findings 2024` · [📄](https://doi.org/10.18653/v1/2024.findings-emnlp.256)
70. **QAEVENT: Event Extraction as Question-Answer Pairs Generation** · Choudhary, Milind, Du, Xinya · `ACL Findings 2024` · [📄](https://www.semanticscholar.org/paper/c5673ddb48935188c7fd415ce2a296a494d3d3be)
71. **SPEED++: A Multilingual Event Extraction Framework for Epidemic Prediction and Preparedness** · Parekh, Tanmay, Kwan, Jeffrey, Yu, Jiarui, Johri, Sparsh, Ahn, Hyosang, Muppalla, Sreya, Chang, Kai-Wei, Wang, Wei, Peng, Nanyun · `EMNLP 2024` · [📄](https://doi.org/10.48550/arXiv.2410.18393)
72. **TISE: A Tripartite In-context Selection Method for Event Argument Extraction** · Fu, Yanhe, Cao, Yanan, Wang, Qingyue, Liu, Yi · `ACL 2024` · [📄](https://doi.org/10.18653/v1/2024.naacl-long.101)
73. **ZSEE: A Dataset based on Zeolite Synthesis Event Extraction for Automated Synthesis Platform** · He, Song, Peng, Xin, Cai, Yihan, Li, Xin, Yuan, Zhiqing, Du, WenLi, Yang, Weimin · `ACL Findings 2024` · [📄](https://doi.org/10.18653/v1/2024.findings-naacl.116)
</details>

<details id="2023">
<summary>2023</summary>

1. **A Chinese Fine-grained Financial Event Extraction Dataset** · Wu, Mengjie, Liu, Maofu, Wang, Luyao, Hu, Huijun · `WWW 2023` · [📄](https://doi.org/10.1145/3543873.3587578)
2. **A multi-channel hierarchical graph attention network for open event extraction** · Wan, Qizhi, Wan, Changxuan, Xiao, Keli, Hu, Rong, Liu, Dexi · `TOIS 2023` · [📄](https://doi.org/10.1145/3528668)
3. **A tree-structured neural network model for joint extraction of adverse drug events** · Ren, Yafeng, Wang, Zilin · `Proceedings of BIBM 2023` · [📄](https://doi.org/10.1109/BIBM58861.2023.10386041)
4. **AMPERE: AMR-aware prefix for generation-based event argument extraction model** · Hsu, I, Xie, Zhiyu, Huang, Kuan-Hao, Natarajan, Prem, Peng, Nanyun, others · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2305.16734)
5. **An AMR-based Link Prediction Approach for Document-level Event Argument Extraction** · Yang, Yuqing, Guo, Qipeng, Hu, Xiangkun, Zhang, Yue, Qiu, Xipeng, Zhang, Zheng · `ACL 2023` · [📄](https://doi.org/10.48550/arXiv.2305.19162)
6. **AniEE: A Dataset of Animal Experimental Literature for Event Extraction** · Kim, Dohee, Yoo, Ra, Yang, Soyoung, Yang, Hee, Choo, Jaegul · `ACL Findings 2023` · [📄](https://doi.org/10.18653/v1/2023.findings-emnlp.863)
7. **Automatic Large-scale Data Generation for Open-topic Biomedical Event Relation Extraction** · Zhang, Beibei, Li, Lishuang, Yang, Qian, Feng, Dapeng · `Proceedings of BIBM 2023` · [📄](https://www.semanticscholar.org/search?q=Automatic+Large-scale+Data+Generation+for+Open-topic+Biomedical+Event+Relation+Extraction)
8. **Biomedical event causal relation extraction based on a knowledge-guided hierarchical graph network** · Beibei Zhang, Lishuang Li, Dingxin Song, Yang Zhao · `Soft Computing 2023` · [📄](https://doi.org/10.1007/s00500-023-08882-7)
9. **CFERE: Multi-type Chinese financial event relation extraction** · Qi-Zhi Wan, Changxuan Wan, Keli Xiao, Rong Hu, Dexi Liu, Xiping Liu. Inf · `Sci. 2023` · [📄](https://doi.org/10.1145/3527240)
10. **Chatie: Zero-shot information extraction via chatting with chatgpt** · Wei, Xiang, Cui, Xingyu, Cheng, Ning, Wang, Xiaobin, Zhang, Xin, Huang, Shen, Xie, Pengjun, Xu, Jinan, Chen, Yufeng, Zhang, Meishan, others · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2302.10205)
11. **Child-Sum EATree-LSTMs: enhanced attentive Child-Sum Tree-LSTMs for biomedical event extraction** · Lei Wang, Han Cao, Liu Yuan, Xiaoxu Guo, Yachao Cui · `BMC Bioinformatics 2023` · [📄](https://api.semanticscholar.org/CorpusID:259156673)
12. **Coarse-to-Fine Contrastive Learning in Image-Text-Graph Space for Improved Vision-Language Compositionality** · Singh, Harman, Zhang, Pengchuan, Wang, Qifan, Wang, Mengjiao, Xiong, Wenhan, Du, Jingfei, Chen, Yu · `EMNLP 2023` · [📄](https://www.semanticscholar.org/search?q=Coarse-to-Fine+Contrastive+Learning+in+Image-Text-Graph+Space+for+Improved+Vision-Language+Compositionality)
13. **Constructing holistic spatio-temporal scene graph for video semantic role labeling** · Zhao, Yu, Fei, Hao, Cao, Yixin, Li, Bobo, Zhang, Meishan, Wei, Jianguo, Zhang, Min, Chua, Tat-Seng · `ACM MM 2023` · [📄](https://doi.org/10.1145/3581783.3612096)
14. **Contextualized soft prompts for extraction of event arguments** · Nguyen, Chien, Man, Hieu, Nguyen, Thien · `ACL Findings 2023` · [📄](https://doi.org/10.18653/v1/2023.findings-acl.266)
15. **Continual event extraction with semantic confusion rectification** · Wang, Zitao, Wang, Xinyi, Hu, Wei · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2310.15470)
16. **Dialogue situation recognition in everyday conversation from audio, visual, and linguistic information** · Chiba, Yuya, Higashinaka, Ryuichiro · `IEEE Access 2023` · [📄](https://doi.org/10.1177/1088467X251315637)
17. **EABERT: An event annotation enhanced BERT framework for event extraction** · Xi, Qisen, Ren, Yizhi, Kou, Liang, Cui, Yongrui, Chen, Zuohua, Yuan, Lifeng, Wang, Dong · `Mobile Networks and Applications 2023` · [📄](https://doi.org/10.1007/s11036-023-02203-w)
18. **Enhancing document-level event argument extraction with contextual clues and role relevance** · Liu, Wanlong, Cheng, Shaohuan, Zeng, Dingyi, Qu, Hong · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2310.05991)
19. **Entity and event topic extraction from podcast episode title and description using entity linking** · Siagian, Christian, Shabbeer, Amina · `WWW 2023` · [📄](https://www.semanticscholar.org/search?q=Entity+and+event+topic+extraction+from+podcast+episode+title+and+description+using+entity+linking)
20. **Evaluating chatgpt's information extraction capabilities: An assessment of performance, explainability, calibration, and faithfulness** · Li, Bo, Fang, Gexiang, Yang, Yang, Wang, Quansen, Ye, Wei, Zhao, Wen, Zhang, Shikun · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2304.11633)
21. **Evaluating zero-shot event structures: Recommendations for automatic content extraction (ACE) annotations** · Cai, Erica, O’Connor, Brendan · `ACL 2023` · [📄](https://doi.org/10.18653/v1/2023.acl-short.142)
22. **Event Extraction as Question Generation and Answering** · Lu, Di, Ran, Shihao, Tetreault, Joel, Jaimes, Alejandro · `ACL 2023` · [📄](https://doi.org/10.48550/arXiv.2307.05567)
23. **Event extraction with dynamic prefix tuning and relevance retrieval** · Huang, Heyan, Liu, Xiao, Shi, Ge, Liu, Qian · `TKDE 2023` · [📄](https://doi.org/10.1109/TKDE.2023.3266495)
24. **Event temporal relation extraction with Bayesian translational model** · Tan, Xingwei, Pergola, Gabriele, He, Yulan · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2302.04985)
25. **Extensive evaluation of transformer-based architectures for adverse drug events extraction** · Scaboro, Simone, Portelli, Beatrice, Chersoni, Emmanuele, Santus, Enrico, Serra, Giuseppe · `Knowledge-Based Systems 2023` · [📄](https://www.semanticscholar.org/search?q=Extensive+evaluation+of+transformer-based+architectures+for+adverse+drug+events+extraction)
26. **Gemini: A Family of Highly Capable Multimodal Models** · Google · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2312.11805)
27. **GPT-4 Technical Report** · OpenAI · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2303.08774)
28. **Guideline Learning for In-Context Information Extraction** · Pang, Chaoxu, Cao, Yixuan, Ding, Qiang, Luo, Ping · `EMNLP 2023` · [📄](https://doi.org/10.48550/arXiv.2310.05066)
29. **Instructuie: Multi-task instruction tuning for unified information extraction** · Wang, Xiao, Zhou, Weikang, Zu, Can, Xia, Han, Chen, Tianze, Zhang, Yuansen, Zheng, Rui, Ye, Junjie, Zhang, Qi, Gui, Tao, others · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2304.08085)
30. **Intra-event and inter-event dependency-aware graph network for event argument extraction** · Li, Hao, Cao, Yanan, Ren, Yubing, Fang, Fang, Zhang, Lanxue, Li, Yingjie, Wang, Shi · `ACL Findings 2023` · [📄](https://doi.org/10.18653/v1/2023.findings-emnlp.421)
31. **Joint document-level event extraction via token-token bidirectional event completed graph** · Wan, Qizhi, Wan, Changxuan, Xiao, Keli, Liu, Dexi, Li, Chenliang, Zheng, Bolong, Liu, Xiping, Hu, Rong · `ACL 2023` · [📄](https://www.semanticscholar.org/search?q=Joint+document-level+event+extraction+via+token-token+bidirectional+event+completed+graph)
32. **Knowledge-aware global reasoning for situation recognition** · Yu, Weijiang, Wang, Haofan, Li, Guohao, Xiao, Nong, Ghanem, Bernard · `IEEE Transactions on Pattern Analysis and Machine Intelligence 2023` · [📄](https://doi.org/10.1109/cvpr42600.2020.00479)
33. **Knowledge-enhanced event relation extraction via event ontology prompt** · Zhuang, Ling, Fei, Hao, Hu, Po · `Inf. Fusion 2023` · [📄](https://doi.org/10.2139/ssrn.4369199)
34. **Large Language Model Is Not a Good Few-shot Information Extractor, but a Good Reranker for Hard Samples!** · Ma, Yubo, Cao, Yixin, Hong, Yong, Sun, Aixin · `ACL Findings 2023` · [📄](https://www.semanticscholar.org/search?q=Large+Language+Model+Is+Not+a+Good+Few-shot+Information+Extractor%2C+but+a+Good+Reranker+for+Hard+Samples%21)
35. **LEEC: A Legal Element Extraction Dataset with an Extensive Domain-Specific Label System** · Zongyue Xue, Huanghai Liu, Yiran Hu, Kangle Kong, Chenlu Wang, Yun Liu, Weixing Shen · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2310.01271)
36. **Leveraging Open Information Extraction for More Robust Domain Transfer of Event Trigger Detection** · Dukić, David, Gashteovski, Kiril, Glavaš, Goran, Šnajder, Jan · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2305.14163)
37. **Mabert: mask-attention-based Bert for Chinese event extraction** · Ding, Ling, Chen, Xiaojun, Wei, Jian, Xiang, Yang · `ACM Transactions on Asian and Low-Resource Language Information Processing 2023` · [📄](https://doi.org/10.1145/3597455)
38. **Massively multi-lingual event understanding: Extraction, visualization, and search** · Jenkins, Chris, Agarwal, Shantanu, Barry, Joel, Fincke, Steven, Boschee, Elizabeth · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2305.10561)
39. **Multilingual event extraction from historical newspaper adverts** · Borenstein, Nadav, Perez, Natalia da Silva, Augenstein, Isabelle · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2305.10928)
40. **Multimodal Chinese Event Extraction on Text and Audio** · Zhang, Xinlang, Wang, Zhongqing, Li, Peifeng · `Proceedings of IJCNN 2023` · [📄](https://doi.org/10.1109/IJCNN54540.2023.10191258)
41. **ODEE: A one-stage object detection framework for overlapping and nested event extraction** · Ning, Jinzhong, Yang, Zhihao, Wang, Zhizheng, Sun, Yuanyuan, Lin, Hongfei · `IJCAI 2023` · [📄](https://doi.org/10.24963/ijcai.2023/574)
42. **Omnievent: A comprehensive, fair, and easy-to-use toolkit for event understanding** · Peng, Hao, Wang, Xiaozhi, Yao, Feng, Wang, Zimu, Zhu, Chuzhao, Zeng, Kaisheng, Hou, Lei, Li, Juanzi · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2309.14258)
43. **Retrieve-and-sample: Document-level event argument extraction via hybrid retrieval augmentation** · Ren, Yubing, Cao, Yanan, Guo, Ping, Fang, Fang, Ma, Wei, Lin, Zheng · `ACL 2023` · [📄](https://doi.org/10.18653/v1/2023.acl-long.17)
44. **Revisiting event argument extraction: Can EAE models learn better when being aware of event co-occurrences?** · He, Yuxin, Hu, Jingyue, Tang, Buzhou · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2306.00502)
45. **Robust speech recognition via large-scale weak supervision** · Radford, Alec, Kim, Jong Wook, Xu, Tao, Brockman, Greg, McLeavey, Christine, Sutskever, Ilya · `ICML 2023` · [📄](https://doi.org/10.48550/arXiv.2212.04356)
46. **Seq2EG: a novel and effective event graph parsing approach for event extraction** · Sun, Haotong, Zhou, Junsheng, Kong, Li, Gu, Yanhui, Qu, Weiguang · `Knowledge and Information Systems 2023` · [📄](https://doi.org/10.1007/s10115-023-01898-3)
47. **Spteae: A soft prompt transfer model for zero-shot cross-lingual event argument extraction** · Ma, Huipeng, Tang, Qiu, Zhang, Ni, Xu, Rui, Shao, Yanhua, Yan, Wei, Wang, Yaojun · `ICASSP 2023` · [📄](https://doi.org/10.1109/ICASSP49357.2023.10095955)
48. **Syntax-based dynamic latent graph for event relation extraction** · Zhuang, Ling, Fei, Hao, Hu, Po · `Information Processing \& Management 2023` · [📄](https://doi.org/10.1016/j.ipm.2023.103469)
49. **TextEE: Benchmark, reevaluation, reflections, and future challenges in event extraction** · Huang, Kuan-Hao, Hsu, I, Parekh, Tanmay, Xie, Zhiyu, Zhang, Zixuan, Natarajan, Premkumar, Chang, Kai-Wei, Peng, Nanyun, Ji, Heng, others · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2311.09562)
50. **The BETTER Cross-Language Datasets** · Soboroff, Ian · `SIGIR 2023` · [📄](https://doi.org/10.1145/3539618.3591910)
51. **Three Stream Based Multi-level Event Contrastive Learning for Text-Video Event Extraction** · Li, Jiaqi, Zhang, Chuanyi, Du, Miaozeng, Min, Dehai, Chen, Yongrui, Qi, Guilin · `EMNLP 2023` · [📄](https://doi.org/10.18653/v1/2023.emnlp-main.103)
52. **Training multimedia event extraction with generated images and captions** · Du, Zilin, Li, Yunxin, Guo, Xu, Sun, Yidan, Li, Boyang · `ACM MM 2023` · [📄](https://doi.org/10.1145/3581783.3612526)
53. **Vasr: Visual analogies of situation recognition** · Bitton, Yonatan, Yosef, Ron, Strugo, Eliyahu, Shahaf, Dafna, Schwartz, Roy, Stanovsky, Gabriel · `AAAI 2023` · [📄](https://doi.org/10.48550/arXiv.2212.04542)
54. **Video event extraction via tracking visual states of arguments** · Yang, Guang, Li, Manling, Zhang, Jiajie, Lin, Xudong, Ji, Heng, Chang, Shih-Fu · `AAAI 2023` · [📄](https://doi.org/10.48550/arXiv.2211.01781)
55. **Vistruct: Visual structural knowledge extraction via curriculum guided code-vision representation** · Chen, Yangyi, Wang, Xingyao, Li, Manling, Hoiem, Derek, Ji, Heng · `arXiv 2023` · [📄](https://doi.org/10.48550/arXiv.2311.13258)
56. **Visual Instruction Tuning** · Haotian Liu, Chunyuan Li, Qingyang Wu, Yong Jae Lee · `NeurIPS 2023` · [📄](https://doi.org/10.48550/arXiv.2304.08485)
57. **Zero-shot cross-lingual event argument extraction with language-oriented prefix-tuning** · Cao, Pengfei, Jin, Zhuoran, Chen, Yubo, Liu, Kang, Zhao, Jun · `AAAI 2023` · [📄](https://www.semanticscholar.org/search?q=Zero-shot+cross-lingual+event+argument+extraction+with+language-oriented+prefix-tuning)
58. **BioDEX: Large-Scale Biomedical Adverse Drug Event Extraction for Real-World Pharmacovigilance** · D'Oosterlinck, Karel, Remy, Fran\ccois, Deleu, Johannes, Demeester, Thomas, Develder, Chris, Zaporojets, Klim, Ghodsi, Aneiss, Ellershaw, Simon, Collins, Jack, Potts, Christopher · `ACL Findings 2023` · [📄](https://www.semanticscholar.org/search?q=%7BB%7Dio%7BDEX%7D%3A+Large-Scale+Biomedical+Adverse+Drug+Event+Extraction+for+Real-World+Pharmacovigilance)
59. **CRAB: Assessing the Strength of Causal Relationships Between Real-world Events** · Romanou, Angelika, Montariol, Syrielle, Paul, Debjit, Laugier, Leo, Aberer, Karl, Bosselut, Antoine · `EMNLP 2023` · [📄](https://doi.org/10.48550/arXiv.2311.04284)
60. **Code4Struct: Code Generation for Few-Shot Event Structure Prediction** · Wang, Xingyao, Li, Sha, Ji, Heng · `ACL 2023` · [📄](https://doi.org/10.48550/arXiv.2210.12810)
61. **DICE: Data-Efficient Clinical Event Extraction with Generative Models** · Ma, Mingyu Derek, Taylor, Alexander, Wang, Wei, Peng, Nanyun · `ACL 2023` · [📄](https://doi.org/10.48550/arXiv.2208.07989)
62. **GENEVA: Benchmarking Generalizability for Event Argument Extraction with Hundreds of Event Types and Argument Roles** · Parekh, Tanmay, Hsu, I-Hung, Huang, Kuan-Hao, Chang, Kai-Wei, Peng, Nanyun · `ACL 2023` · [📄](https://doi.org/10.18653/v1/2023.acl-long.203)
63. **LED: A Dataset for Life Event Extraction from Dialogs** · Chen, Yi-Pei, Yen, An-Zi, Huang, Hen-Hsen, Nakayama, Hideki, Chen, Hsin-Hsi · `ACL Findings 2023` · [📄](https://doi.org/10.48550/arXiv.2304.08327)
64. **MailEx: Email Event and Argument Extraction** · Srivastava, Saurabh, Singh, Gaurav, Matsumoto, Shou, Raz, Ali, Costa, Paulo, Poore, Joshua, Yao, Ziyu · `EMNLP 2023` · [📄](https://www.semanticscholar.org/search?q=%7BM%7Dail%7BE%7Dx%3A+Email+Event+and+Argument+Extraction)
65. **TIMELINE: Exhaustive Annotation of Temporal Relations Supporting the Automatic Ordering of Events in News Articles** · Alsayyahi, Sarah, Batista-Navarro, Riza · `EMNLP 2023` · [📄](https://doi.org/10.48550/arXiv.2310.17802)
</details>

<details id="2022">
<summary>2022</summary>

1. **2event: Benchmarking open event extraction with a large-scale chinese title dataset** · Deng, Haolin, Zhang, Yanan, Zhang, Yangfan, Ying, Wangyang, Yu, Changlong, Gao, Jun, Wang, Wei, Bai, Xiaoling, Yang, Nan, Ma, Jin, others · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2211.00869)
2. **A biomedical event extraction method based on fine-grained and attention mechanism** · Xinyu He, Ping Tai, Hongbin Lu, Xin Huang, Yonggong Ren · `BMC Bioinformatics 2022` · [📄](https://api.semanticscholar.org/CorpusID:251163053)
3. **A knowledge/data enhanced method for joint event and temporal relation extraction** · Zhang, Xiaobin, Zang, Liangjun, Cheng, Peng, Wang, Yuqi, Hu, Songlin · `ICASSP 2022` · [📄](https://doi.org/10.1109/ICASSP43922.2022.9746259)
4. **A multi-format transfer learning model for event argument extraction via variational information bottleneck** · Zhou, Jie, Zhang, Qi, Chen, Qin, He, Liang, Huang, Xuanjing · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2208.13017)
5. **A Two-Stream AMR-enhanced Model for Document-level Event Argument Extraction** · Xu, Runxin, Wang, Peiyi, Liu, Tianyu, Zeng, Shuang, Chang, Baobao, Sui, Zhifang · `ACL 2022` · [📄](https://doi.org/10.48550/arXiv.2205.00241)
6. **Ambiguous images with human judgments for robust visual event classification** · Sanders, Kate, Kriz, Reno, Liu, Anqi, Van Durme, Benjamin · `NeurIPS 2022` · [📄](https://doi.org/10.48550/arXiv.2210.03102)
7. **CLIO: Role-interactive multi-event head attention network for document-level event extraction** · Ren, Yubing, Cao, Yanan, Fang, Fang, Guo, Ping, Lin, Zheng, Ma, Wei, Liu, Yi · `COLING 2022` · [📄](https://www.semanticscholar.org/search?q=CLIO%3A+Role-interactive+multi-event+head+attention+network+for+document-level+event+extraction)
8. **CLIP-Event: Connecting Text and Images with Event Structures** · Manling Li, Ruochen Xu, Shuohang Wang, Luowei Zhou, Xudong Lin, Chenguang Zhu, Michael Zeng, Heng Ji, Shih-Fu Chang · `CVPR 2022` · [📄](https://doi.org/10.1109/CVPR52688.2022.01593)
9. **Collaborative transformers for grounded situation recognition** · Cho, Junhyeong, Yoon, Youngseok, Kwak, Suha · `CVPR 2022` · [📄](https://doi.org/10.1109/CVPR52688.2022.01904)
10. **Curvelet transform based feature extraction and selection for multimedia event classification** · Kanagaraj, Kaavya, Priya, GG Lakshmi · `Journal of King Saud University-Computer and Information Sciences 2022` · [📄](https://doi.org/10.1016/J.JKSUCI.2018.11.006)
11. **Deepke: A deep learning based knowledge extraction toolkit for knowledge base population** · Zhang, Ningyu, Xu, Xin, Tao, Liankuan, Yu, Haiyang, Ye, Hongbin, Qiao, Shuofei, Xie, Xin, Chen, Xiang, Li, Zhoubo, Li, Lei, others · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2201.03335)
12. **DEGREE: A Data-Efficient Generation-Based Event Extraction Model** · Hsu, I-Hung, Huang, Kuan-Hao, Boschee, Elizabeth, Miller, Scott, Natarajan, Prem, Chang, Kai-Wei, Peng, Nanyun · `ACL 2022` · [📄](https://www.semanticscholar.org/search?q=DEGREE%3A+A+Data-Efficient+Generation-Based+Event+Extraction+Model)
13. **Do Vision-and-Language Transformers Learn Grounded Predicate-Noun Dependencies?** · Mitja Nikolaus, Emmanuelle Salin, Stéphane Ayache, Abdellah Fourtassi, Benoît Favre · `EMNLP 2022` · [📄](https://doi.org/10.18653/V1/2022.EMNLP-MAIN.100)
14. **DocEE: a large-scale and fine-grained benchmark for document-level event extraction** · Tong, MeiHan, Xu, Bin, Wang, Shuai, Han, Meihuan, Cao, Yixin, Zhu, Jiangqi, Chen, Siyu, Hou, Lei, Li, Juanzi · `Unknown venue 2022` · [📄](https://www.semanticscholar.org/search?q=DocEE%3A+a+large-scale+and+fine-grained+benchmark+for+document-level+event+extraction)
15. **DuEE-Fin: A Large-Scale Dataset for Document-Level Event Extraction** · Han, Cuiyun, Zhang, Jinchuan, Li, Xinyu, Xu, Guojin, Peng, Weihua, Zeng, Zengfeng · `Proceedings of NLPCC 2022` · [📄](https://doi.org/10.1007/978-3-031-17120-8_14)
16. **Dynamic Prefix-Tuning for Generative Template-based Event Extraction** · Liu, Xiao, Huang, He-Yan, Shi, Ge, Wang, Bo · `ACL 2022` · [📄](https://doi.org/10.18653/v1/2022.acl-long.358)
17. **Efficient zero-shot event extraction with context-definition alignment** · Zhang, Hongming, Yao, Wenlin, Yu, Dong · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2211.05156)
18. **Event Causality Extraction with Event Argument Correlations** · Cui, Shiyao, Sheng, Jiawei, Cong, Xin, Li, Quangang, Liu, Tingwen, Shi, Jinqiao · `COLING 2022` · [📄](https://www.semanticscholar.org/search?q=Event+Causality+Extraction+with+Event+Argument+Correlations)
19. **Event Extraction in Video Transcripts** · Veyseh, Amir Pouran Ben, Lai, Viet Dac, Dernoncourt, Franck, Nguyen, Thien Huu · `COLING 2022` · [📄](https://doi.org/10.1002/9781118219546)
20. **Event-Event Relation Extraction using Probabilistic Box Embedding** · Hwang, EunJeong, Lee, Jay-Yoon, Yang, Tianyi, Patel, Dhruvesh, Zhang, Dongxu, McCallum, Andrew · `ACL 2022` · [📄](https://www.semanticscholar.org/search?q=Event-Event+Relation+Extraction+using+Probabilistic+Box+Embedding)
21. **Explicit role interaction network for event argument extraction** · Ding, Nan, Hu, Chunming, Sun, Kai, Mensah, Samuel, Zhang, Richong · `ACL Findings 2022` · [📄](https://doi.org/10.18653/v1/2022.findings-emnlp.254)
22. **FEED: A Chinese Financial Event Extraction Dataset Constructed by Distant Supervision** · Li, Guozheng, Wang, Peng, Xie, Jiafeng, Cui, Ruilong, Deng, Zhenkai · `Proceedings of IJCKG 2022` · [📄](https://doi.org/10.1145/3502223.3502229)
23. **Few-shot document-level event argument extraction** · Yang, Xianjun, Lu, Yujie, Petzold, Linda · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2209.02203)
24. **Few-shot document-level relation extraction** · Popovic, Nicholas, Färber, Michael · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2205.02048)
25. **Grounded video situation recognition** · Khan, Zeeshan, Jawahar, CV, Tapaswi, Makarand · `NeurIPS 2022` · [📄](https://doi.org/10.48550/arXiv.2210.10828)
26. **Language model priming for cross-lingual event extraction** · Fincke, Steven, Agarwal, Shantanu, Miller, Scott, Boschee, Elizabeth · `AAAI 2022` · [📄](https://doi.org/10.1609/aaai.v36i10.21307)
27. **Learning cross-task dependencies for joint extraction of entities, events, event arguments, and relations** · Van Nguyen, Minh, Min, Bonan, Dernoncourt, Franck, Nguyen, Thien · `EMNLP 2022` · [📄](https://doi.org/10.18653/v1/2022.emnlp-main.634)
28. **Legal judgment prediction via event extraction with constraints** · Feng, Yi, Li, Chuanyi, Ng, Vincent · `ACL 2022` · [📄](https://doi.org/10.18653/v1/2022.acl-long.48)
29. **LEVEN: A Large-Scale Chinese Legal Event Detection Dataset** · Feng Yao, Chaojun Xiao, Xiaozhi Wang, Zhiyuan Liu, Lei Hou, Cunchao Tu, Juanzi Li, Yun Liu, Weixing Shen, Maosong Sun · `Findings 2022` · [📄](https://api.semanticscholar.org/CorpusID:247476106)
30. **Maven-ere: A unified large-scale dataset for event coreference, temporal, causal, and subevent relation extraction** · Wang, Xiaozhi, Chen, Yulin, Ding, Ning, Peng, Hao, Wang, Zimu, Lin, Yankai, Han, Xu, Hou, Lei, Li, Juanzi, Liu, Zhiyuan, others · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2211.07342)
31. **Multi-Role Event Argument Extraction as Machine Reading Comprehension with Argument Match Optimization** · Tao, Jingcong, Pan, Youcheng, Li, Xinyu, Hu, Baotian, Peng, Weihua, Han, Cuiyun, Wang, Xiaolong · `ICASSP 2022` · [📄](https://www.semanticscholar.org/search?q=Multi-Role+Event+Argument+Extraction+as+Machine+Reading+Comprehension+with+Argument+Match+Optimization)
32. **Multilingual generative language models for zero-shot cross-lingual event argument extraction** · Huang, Kuan-Hao, Hsu, I, Natarajan, Premkumar, Chang, Kai-Wei, Peng, Nanyun, others · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2203.08308)
33. **Multimedia event extraction from news with a unified contrastive learning framework** · Liu, Jian, Chen, Yufeng, Xu, Jinan · `ACM MM 2022` · [📄](https://doi.org/10.1145/3503161.3548132)
34. **OneEE: A one-stage framework for fast overlapping and nested event extraction** · Cao, Hu, Li, Jingye, Su, Fangfang, Li, Fei, Fei, Hao, Wu, Shengqiong, Li, Bobo, Zhao, Liang, Ji, Donghong · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2209.02693)
35. **Open-vocabulary argument role prediction for event extraction** · Jiao, Yizhu, Li, Sha, Xie, Yiqing, Zhong, Ming, Ji, Heng, Han, Jiawei · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2211.01577)
36. **Prompt for Extraction? PAIE: Prompting Argument Interaction for Event Argument Extraction** · Ma, Yubo, Wang, Zehao, Cao, Yixin, Li, Mukai, Chen, Meiqi, Wang, Kun, Shao, Jing · `ACL 2022` · [📄](https://doi.org/10.18653/v1/2022.acl-long.466)
37. **RAAT: Relation-augmented attention transformer for relation modeling in document-level event extraction** · Liang, Yuan, Jiang, Zhuoxuan, Yin, Di, Ren, Bo · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2206.03377)
38. **Reinforced, Incremental and Cross-Lingual Event Detection From Social Messages** · Hao Peng, Ruitong Zhang, Shaoning Li, Yuwei Cao, Shirui Pan, Philip S. Yu · `IEEE Transactions on Pattern Analysis and Machine Intelligence 2022` · [📄](https://doi.org/10.1109/TPAMI.2022.3144993)
39. **Retrieval-Augmented Generative Question Answering for Event Argument Extraction** · Du, Xinya, Ji, Heng · `EMNLP 2022` · [📄](https://doi.org/10.48550/arXiv.2211.07067)
40. **Rule based event extraction for artificial social intelligence** · Nitschke, Remo, Wang, Yuwei, Chen, Chen, Pyarelal, Adarsh, Sharp, Rebecca · `Proceedings of Pattern-based NLP Workshop 2022` · [📄](https://www.semanticscholar.org/paper/254ee4670893cd613c276b88d5d0374bb9ba7544)
41. **Selecting Optimal Context Sentences for Event-Event Relation Extraction** · Hieu Man, Nghia Trung Ngo, Linh Ngo Van, Thien Huu Nguyen · `AAAI 2022` · [📄](https://doi.org/10.1609/aaai.v36i10.21354)
42. **Text-to-Text Extraction and Verbalization of Biomedical Event Graphs** · Frisoni, Giacomo, Moro, Gianluca, Balzani, Lorenzo · `COLING 2022` · [📄](https://www.semanticscholar.org/search?q=Text-to-Text+Extraction+and+Verbalization+of+Biomedical+Event+Graphs)
43. **Towards relation extraction from speech** · Wu, Tongtong, Wang, Guitao, Zhao, Jinming, Liu, Zhaoran, Qi, Guilin, Li, Yuan-Fang, Haffari, Gholamreza · `EMNLP 2022` · [📄](https://www.semanticscholar.org/search?q=Towards+relation+extraction+from+speech)
44. **Transfer learning from semantic role labeling to event argument extraction with template-based slot querying** · Zhang, Zhisong, Strubell, Emma, Hovy, Eduard · `EMNLP 2022` · [📄](https://www.semanticscholar.org/search?q=Transfer+learning+from+semantic+role+labeling+to+event+argument+extraction+with+template-based+slot+querying)
45. **Unified structure generation for universal information extraction** · Lu, Yaojie, Liu, Qing, Dai, Dai, Xiao, Xinyan, Lin, Hongyu, Han, Xianpei, Sun, Le, Wu, Hua · `arXiv 2022` · [📄](https://doi.org/10.48550/arXiv.2203.12277)
46. **Video swin transformer** · Liu, Ze, Ning, Jia, Cao, Yue, Wei, Yixuan, Zhang, Zheng, Lin, Stephen, Hu, Han · `CVPR 2022` · [📄](https://doi.org/10.1109/CVPR52688.2022.00320)
47. **DeepStruct: Pretraining of Language Models for Structure Prediction** · Wang, Chenguang, Liu, Xiao, Chen, Zui, Hong, Haoyun, Tang, Jie, Song, Dawn · `ACL Findings 2022` · [📄](https://www.semanticscholar.org/search?q=%7BD%7Deep%7BS%7Dtruct%3A+Pretraining+of+Language+Models+for+Structure+Prediction)
48. **MECI: A Multilingual Dataset for Event Causality Identification** · Lai, Viet Dac, Veyseh, Amir Pouran Ben, Nguyen, Minh Van, Dernoncourt, Franck, Nguyen, Thien Huu · `COLING 2022` · [📄](https://www.semanticscholar.org/paper/a8b5976bb54a1984616c75d9d735b07d3c4a4799)
49. **MEE: A Novel Multilingual Event Extraction Dataset** · Pouran Ben Veyseh, Amir, Ebrahimi, Javid, Dernoncourt, Franck, Nguyen, Thien · `EMNLP 2022` · [📄](https://doi.org/10.48550/arXiv.2211.05955)
50. **MINION: a Large-Scale and Diverse Dataset for Multilingual Event Detection** · Pouran Ben Veyseh, Amir, Nguyen, Minh Van, Dernoncourt, Franck, Nguyen, Thien · `ACL 2022` · [📄](https://doi.org/10.18653/v1/2022.naacl-main.166)
51. **PHEE: A Dataset for Pharmacovigilance Event Extraction from Text** · Sun, Zhaoyue, Li, Jiazheng, Pergola, Gabriele, Wallace, Byron, John, Bino, Greene, Nigel, Kim, Joseph, He, Yulan · `EMNLP 2022` · [📄](https://www.semanticscholar.org/search?q=%7BPHEE%7D%3A+A+Dataset+for+Pharmacovigilance+Event+Extraction+from+Text)
52. **Title2Event: Benchmarking Open Event Extraction with a Large-scale Chinese Title Dataset** · Deng, Haolin, Zhang, Yanan, Zhang, Yangfan, Ying, Wangyang, Yu, Changlong, Gao, Jun, Wang, Wei, Bai, Xiaoling, Yang, Nan, Ma, Jin, Chen, Xiang, Zhou, Tianhua · `EMNLP 2022` · [📄](https://www.semanticscholar.org/search?q=%7BT%7Ditle2%7BE%7Dvent%3A+Benchmarking+Open+Event+Extraction+with+a+Large-scale+%7BC%7Dhinese+Title+Dataset)
</details>

<details id="2021">
<summary>2021</summary>

1. **Abstract meaning representation guided graph encoding and decoding for joint information extraction** · Zhang, Zixuan, Ji, Heng · `ACL 2021` · [📄](https://doi.org/10.18653/V1/2021.NAACL-MAIN.4)
2. **An improved RL-based framework for multiple biomedical event extraction via self-supervised learning** · Yao Zhao, Weizhong Zhao, Xingpeng Jiang, Tingting He, Bianping Su · `Proceedings of BIBM 2021` · [📄](https://doi.org/10.1109/BIBM52615.2021.9669831)
3. **CasEE: A Joint Learning Framework with Cascade Decoding for Overlapping Event Extraction** · Sheng, Jiawei, Guo, Shu, Yu, Bowen, Li, Qian, Hei, Yiming, Wang, Lihong, Liu, Tingwen, Xu, Hongbo · `ACL Findings 2021` · [📄](https://www.semanticscholar.org/search?q=CasEE%3A+A+Joint+Learning+Framework+with+Cascade+Decoding+for+Overlapping+Event+Extraction)
4. **CLEVE: Contrastive Pre-training for Event Extraction** · Wang, Ziqi, Wang, Xiaozhi, Han, Xu, Lin, Yankai, Hou, Lei, Liu, Zhiyuan, Li, Peng, Li, Juanzi, Zhou, Jie · `ACL 2021` · [📄](https://doi.org/10.18653/v1/2021.acl-long.491)
5. **Crosslingual transfer learning for relation and event extraction via word category and class alignments** · Van Nguyen, Minh, Nguyen, Tuan Ngo, Min, Bonan, Nguyen, Thien Huu · `EMNLP 2021` · [📄](https://doi.org/10.18653/v1/2021.emnlp-main.440)
6. **Dialogue Situation Recognition for Everyday Conversation Using Multimodal Information** · Chiba, Yuya, Higashinaka, Ryuichiro · `Interspeech 2021` · [📄](https://doi.org/10.21437/interspeech.2021-171)
7. **Document-Level Event Argument Extraction by Conditional Generation** · Li, Sha, Ji, Heng, Han, Jiawei · `ACL 2021` · [📄](https://doi.org/10.18653/V1/2021.NAACL-MAIN.69)
8. **Document-level Event Extraction via Heterogeneous Graph-based Interaction Model with a Tracker** · Xu, Runxin, Liu, Tianyu, Li, Lei, Chang, Baobao · `ACL 2021` · [📄](https://doi.org/10.18653/v1/2021.acl-long.274)
9. **Document-level event extraction via parallel prediction networks** · Yang, Hang, Sui, Dianbo, Chen, Yubo, Liu, Kang, Zhao, Jun, Wang, Taifeng · `ACL 2021` · [📄](https://doi.org/10.18653/v1/2021.acl-long.492)
10. **Event extraction from historical texts: A new dataset for black rebellions** · Lai, Viet Dac, Van Nguyen, Minh, Kaufman, Heidi, Nguyen, Thien Huu · `ACL Findings 2021` · [📄](https://doi.org/10.18653/v1/2021.findings-acl.211)
11. **Event time extraction and propagation via graph attention networks** · Wen, Haoyang, Qu, Yanru, Ji, Heng, Ning, Qiang, Han, Jiawei, Sil, Avirup, Tong, Hanghang, Roth, Dan · `ACL 2021` · [📄](https://doi.org/10.18653/V1/2021.NAACL-MAIN.6)
12. **ExcavatorCovid: Extracting Events and Relations from Text Corpora for Temporal and Causal Analysis for COVID-19** · Min, Bonan, Rozonoyer, Benjamin, Qiu, Haoling, Zamanian, Alexander, Xue, Nianwen, MacBride, Jessica · `EMNLP 2021` · [📄](https://doi.org/10.18653/v1/2021.emnlp-demo.8)
13. **Exploring sentence community for document-level event extraction** · Huang, Yusheng, Jia, Weijia · `ACL Findings 2021` · [📄](https://doi.org/10.18653/v1/2021.findings-emnlp.32)
14. **Fine-Grained Event Trigger Detection** · Duong Le, Thien Huu Nguyen · `EACL 2021` · [📄](https://doi.org/10.18653/v1/2021.eacl-main.237)
15. **From discourse to narrative: Knowledge projection for event relation extraction** · Tang, Jialong, Lin, Hongyu, Liao, Meng, Lu, Yaojie, Han, Xianpei, Sun, Le, Xie, Weijian, Xu, Jin · `arXiv 2021` · [📄](https://doi.org/10.48550/arXiv.2106.08629)
16. **GATE: graph attention transformer encoder for cross-lingual relation and event extraction** · Ahmad, Wasi Uddin, Peng, Nanyun, Chang, Kai-Wei · `AAAI 2021` · [📄](https://doi.org/10.1609/aaai.v35i14.17478)
17. **Generalizing Cross-Document Event Coreference Resolution Across Multiple Corpora** · Bugert, Michael, Reimers, Nils, Gurevych, Iryna · `Computational Linguistics 2021` · [📄](https://www.semanticscholar.org/search?q=Generalizing+Cross-Document+Event+Coreference+Resolution+Across+Multiple+Corpora)
18. **Grounded situation recognition with transformers** · Cho, Junhyeong, Yoon, Youngseok, Lee, Hyeonjun, Kwak, Suha · `arXiv 2021` · [📄](https://doi.org/10.48550/arXiv.2111.10135)
19. **Joint Multimedia Event Extraction from Video and Article** · Chen, Brian, Lin, Xudong, Thomas, Christopher, Li, Manling, Yoshida, Shoya, Chum, Lovish, Ji, Heng, Chang, Shih-Fu · `ACL Findings 2021` · [📄](https://doi.org/10.18653/v1/2021.findings-emnlp.8)
20. **Machine reading comprehension as data augmentation: A case study on implicit event argument extraction** · Liu, Jian, Chen, Yufeng, Xu, Jinan · `EMNLP 2021` · [📄](https://www.semanticscholar.org/search?q=Machine+reading+comprehension+as+data+augmentation%3A+A+case+study+on+implicit+event+argument+extraction)
21. **MTTLADE: A multi-task transfer learning-based method for adverse drug events extraction** · El-allaly, Ed-drissiya, Sarrouti, Mourad, En-Nahnahi, Noureddine, El Alaoui, Said Ouatik · `Information Processing \& Management 2021` · [📄](https://doi.org/10.1016/j.ipm.2020.102473)
22. **Multiscale Laplacian graph kernel combined with lexico-syntactic patterns for biomedical event extraction from literature** · Abdulkadhar, Sabenabanu, Bhasuran, Balu, Natarajan, Jeyakumar · `Knowledge and Information Systems 2021` · [📄](https://www.semanticscholar.org/search?q=Multiscale+Laplacian+graph+kernel+combined+with+lexico-syntactic+patterns+for+biomedical+event+extraction+from+literature)
23. **Probing into the Root: A Dataset for Reason Extraction of Structural Events from Financial Documents** · Pei Chen, Kang Liu, Yubo Chen, Taifeng Wang, Jun Zhao · `ACL 2021` · [📄](https://api.semanticscholar.org/CorpusID:233189529)
24. **Query and extract: Refining event extraction as type-oriented binary decoding** · Wang, Sijia, Yu, Mo, Chang, Shiyu, Sun, Lichao, Huang, Lifu · `arXiv 2021` · [📄](https://doi.org/10.48550/arXiv.2110.07476)
25. **Resin: A dockerized schema-guided cross-document cross-lingual cross-media information extraction and event tracking system** · Wen, Haoyang, Lin, Ying, Lai, Tuan, Pan, Xiaoman, Li, Sha, Lin, Xudong, Zhou, Ben, Li, Manling, Wang, Haoyu, Zhang, Hongming, others · `ACL 2021` · [📄](https://doi.org/10.18653/v1/2021.naacl-demos.16)
26. **Revisiting the evaluation of end-to-end event extraction** · Zheng, Shun, Cao, Wei, Xu, Wei, Bian, Jiang · `ACL Findings 2021` · [📄](https://doi.org/10.18653/v1/2021.findings-acl.405)
27. **Structured Prediction as Translation between Augmented Natural Languages** · Giovanni Paolini, Ben Athiwaratkun, Jason Krone, Jie Ma, Alessandro Achille, Rishita Anubhai, Cícero Nogueira dos Santos, Bing Xiang, Stefano Soatto · `ICLR 2021` · [📄](https://www.semanticscholar.org/search?q=Structured+Prediction+as+Translation+between+Augmented+Natural+Languages)
28. **Text2Event: Controllable Sequence-to-Structure Generation for End-to-end Event Extraction** · Lu, Yaojie, Lin, Hongyu, Xu, Jin, Han, Xianpei, Tang, Jialong, Li, Annan, Sun, Le, Liao, Meng, Chen, Shaoyi · `ACL 2021` · [📄](https://doi.org/10.18653/v1/2021.acl-long.217)
29. **Trigger is not sufficient: Exploiting frame-aware knowledge for implicit event argument extraction** · Wei, Kaiwen, Sun, Xian, Zhang, Zequn, Zhang, Jingyuan, Zhi, Guo, Jin, Li · `ACL 2021` · [📄](https://www.semanticscholar.org/search?q=Trigger+is+not+sufficient%3A+Exploiting+frame-aware+knowledge+for+implicit+event+argument+extraction)
30. **Video relation detection via tracklet based visual transformer** · Gao, Kaifeng, Chen, Long, Huang, Yifeng, Xiao, Jun · `ACM MM 2021` · [📄](https://doi.org/10.1145/3474085.3479231)
31. **Vidlife: A dataset for life event extraction from videos** · Chu, Tai-Te, Yen, An-Zi, Ang, Wei-Hong, Huang, Hen-Hsen, Chen, Hsin-Hsi · `Proceedings of 30th ACM International Conference on Information \& Knowledge Management 2021` · [📄](https://doi.org/10.1145/3459637.3482022)
32. **Visual semantic role labeling for video understanding** · Sadhu, Arka, Gupta, Tanmay, Yatskar, Mark, Nevatia, Ram, Kembhavi, Aniruddha · `CVPR 2021` · [📄](https://doi.org/10.1109/CVPR46437.2021.00554)
33. **Visualization techniques to enhance automated event extraction** · Henn, Sophia, Sticha, Abigail, Burley, Timothy, Verdeja, Ernesto, Brenner, Paul · `arXiv 2021` · [📄](https://doi.org/10.48550/arXiv.2106.06588)
34. **What the role is vs. what plays the role: Semi-supervised event argument extraction via dual question answering** · Zhou, Yang, Chen, Yubo, Zhao, Jun, Wu, Yin, Xu, Jiexin, Li, Jinlong · `AAAI 2021` · [📄](https://www.semanticscholar.org/search?q=What+the+role+is+vs.+what+plays+the+role%3A+Semi-supervised+event+argument+extraction+via+dual+question+answering)
35. **Zero-shot event extraction via transfer learning: Challenges and insights** · Lyu, Qing, Zhang, Hongming, Sulem, Elior, Roth, Dan · `ACL 2021` · [📄](https://www.semanticscholar.org/search?q=Zero-shot+event+extraction+via+transfer+learning%3A+Challenges+and+insights)
36. **OntoED: Low-resource Event Detection with Ontology Embedding** · Deng, Shumin, Zhang, Ningyu, Li, Luoqiu, Hui, Chen, Huaixiao, Tou, Chen, Mosha, Huang, Fei, Chen, Huajun · `ACL 2021` · [📄](https://www.semanticscholar.org/search?q=%7BO%7Dnto%7BED%7D%3A+Low-resource+Event+Detection+with+Ontology+Embedding)
37. **WEC: Deriving a Large-scale Cross-document Event Coreference dataset from Wikipedia** · Eirew, Alon, Cattan, Arie, Dagan, Ido · `ACL 2021` · [📄](https://doi.org/10.18653/V1/2021.NAACL-MAIN.198)
</details>

<details id="2020">
<summary>2020</summary>

1. **A joint neural model for information extraction with global features** · Lin, Ying, Ji, Heng, Huang, Fei, Wu, Lingfei · `ACL 2020` · [📄](https://doi.org/10.18653/v1/2020.acl-main.713)
2. **A Novel Method for Multiple Biomedical Events Extraction with Reinforcement Learning and Knowledge Bases** · Weizhong Zhao, Yao Zhao, Xingpeng Jiang, Tingting He, Fan Liu, Ning Li · `Proceedings of BIBM 2020` · [📄](https://doi.org/10.1109/BIBM49941.2020.9313214)
3. **Attention-based context aware reasoning for situation recognition** · Cooray, Thilini, Cheung, Ngai-Man, Lu, Wei · `CVPR 2020` · [📄](https://www.semanticscholar.org/search?q=Attention-based+context+aware+reasoning+for+situation+recognition)
4. **Automated Event Identification from System Logs Using Natural Language Processing** · Abhishek Dwaraki, Shachi Kumary, Tilman Wolf · `Proceedings of ICNC 2020` · [📄](https://doi.org/10.1109/ICNC47757.2020.9049823)
5. **Automatic extraction of personal events from dialogue** · Eisenberg, Joshua, Sheriff, Michael · `Proceedings of First Joint Workshop on Narrative Understanding, Storylines, and Events 2020` · [📄](https://doi.org/10.18653/v1/2020.nuse-1.8)
6. **BERTScore: Evaluating Text Generation with BERT** · Tianyi Zhang*, Varsha Kishore*, Felix Wu*, Kilian Q. Weinberger, Yoav Artzi · `ICLR 2020` · [📄](https://www.semanticscholar.org/search?q=BERTScore%3A+Evaluating+Text+Generation+with+BERT)
7. **Biomedical Event Extraction as Sequence Labeling** · Ramponi, Alan, Van Der Goot, Rob, Lombardo, Rosario, Plank, Barbara · `EMNLP 2020` · [📄](https://doi.org/10.18653/v1/2020.emnlp-main.431)
8. **Biomedical event extraction with hierarchical knowledge graphs** · Huang, Kung-Hsiang, Yang, Mu, Peng, Nanyun · `arXiv 2020` · [📄](https://doi.org/10.48550/arXiv.2009.09335)
9. **BLEURT: Learning Robust Metrics for Text Generation** · Sellam, Thibault, Das, Dipanjan, Parikh, Ankur · `ACL 2020` · [📄](https://www.semanticscholar.org/search?q=BLEURT%3A+Learning+Robust+Metrics+for+Text+Generation)
10. **Casie: Extracting cybersecurity event information from text** · Satyapanich, Taneeya, Ferraro, Francis, Finin, Tim · `AAAI 2020` · [📄](https://doi.org/10.1609/AAAI.V34I05.6401)
11. **COMET: A Neural Framework for MT Evaluation** · Rei, Ricardo, Stewart, Craig, Farinha, Ana C, Lavie, Alon · `EMNLP 2020` · [📄](https://doi.org/10.18653/v1/2020.emnlp-main.213)
12. **Context awareness and embedding for biomedical event extraction** · Yan, Shankai, Wong, Ka-Chun · `Bioinformatics 2020` · [📄](https://doi.org/10.1093/bioinformatics/btz607)
13. **Cross-media Structured Common Space for Multimedia Event Extraction** · Manling Li, Alireza Zareian, Qi Zeng, Spencer Whitehead, Di Lu, Heng Ji, Shih-Fu Chang · `ACL 2020` · [📄](https://doi.org/10.18653/v1/2020.acl-main.230)
14. **DeepEventMine: end-to-end neural nested event extraction from biomedical texts** · H. Trieu, Thy Thy Tran, Khoa Duong, Anh-Tuan Nguyen, Makoto Miwa, Makoto Miwa, Sophia Ananiadou · `Bioinformatics 2020` · [📄](https://doi.org/10.1093/bioinformatics/btaa540)
15. **Document-level event role filler extraction using multi-granularity contextualized encoding** · Du, Xinya, Cardie, Claire · `arXiv 2020` · [📄](https://doi.org/10.48550/arXiv.2005.06579)
16. **Domain knowledge empowered structured neural net for end-to-end event temporal relation extraction** · Han, Rujun, Zhou, Yichao, Peng, Nanyun · `arXiv 2020` · [📄](https://doi.org/10.48550/arXiv.2009.07373)
17. **DuEE: a large-scale dataset for Chinese event extraction in real-world scenarios** · Li, Xinyu, Li, Fayuan, Pan, Lu, Chen, Yuguang, Peng, Weihua, Wang, Quan, Lyu, Yajuan, Zhu, Yong · `Proceedings of NLPCC 2020` · [📄](https://doi.org/10.1007/978-3-030-60457-8_44)
18. **Event Detection: Gate Diversity and Syntactic Importance Scores for Graph Convolution Neural Networks** · Lai, Viet Dac, Nguyen, Tuan Ngo, Nguyen, Thien Huu · `EMNLP 2020` · [📄](https://doi.org/10.18653/v1/2020.emnlp-main.435)
19. **Event extraction as machine reading comprehension** · Liu, Jian, Chen, Yubo, Liu, Kang, Bi, Wei, Liu, Xiaojiang · `EMNLP 2020` · [📄](https://doi.org/10.18653/v1/2020.emnlp-main.128)
20. **Event extraction as multi-turn question answering** · Li, Fayuan, Peng, Weihua, Chen, Yuguang, Wang, Quan, Pan, Lu, Lyu, Yajuan, Zhu, Yong · `ACL Findings 2020` · [📄](https://doi.org/10.18653/v1/2020.findings-emnlp.73)
21. **Event Extraction by Answering (Almost) Natural Questions** · Du, Xinya, Cardie, Claire · `EMNLP 2020` · [📄](https://doi.org/10.18653/v1/2020.emnlp-main.49)
22. **Exploring the limits of transfer learning with a unified text-to-text transformer** · Raffel, Colin, Shazeer, Noam, Roberts, Adam, Lee, Katherine, Narang, Sharan, Matena, Michael, Zhou, Yanqi, Li, Wei, Liu, Peter J · `Journal of machine learning research 2020` · [📄](https://doi.org/10.48550/arXiv.1910.10683)
23. **Graph transformer networks with syntactic and semantic structures for event argument extraction** · Veyseh, Amir Pouran Ben, Nguyen, Tuan Ngo, Nguyen, Thien Huu · `arXiv 2020` · [📄](https://doi.org/10.48550/arXiv.2010.13391)
24. **GRIT: Generative role-filler transformers for document-level event entity extraction** · Du, Xinya, Rush, Alexander M, Cardie, Claire · `arXiv 2020` · [📄](https://doi.org/10.48550/arXiv.2008.09249)
25. **Grounded situation recognition** · Pratt, Sarah, Yatskar, Mark, Weihs, Luca, Farhadi, Ali, Kembhavi, Aniruddha · `ECCV 2020` · [📄](https://doi.org/10.1007/978-3-030-58548-8_19)
26. **Hierarchical Chinese legal event extraction via pedal attention mechanism** · Shen, Shirong, Qi, Guilin, Li, Zhen, Bi, Sheng, Wang, Lusheng · `COLING 2020` · [📄](https://www.semanticscholar.org/search?q=Hierarchical+Chinese+legal+event+extraction+via+pedal+attention+mechanism)
27. **Image enhanced event detection in news articles** · Tong, Meihan, Wang, Shuai, Cao, Yixin, Xu, Bin, Li, Juanzi, Hou, Lei, Chua, Tat-Seng · `AAAI 2020` · [📄](https://doi.org/10.1609/AAAI.V34I05.6437)
28. **Joint Constrained Learning for Event-Event Relation Extraction** · Haoyu Wang, Muhao Chen, Hongming Zhang, Dan Roth · `EMNLP 2020` · [📄](https://doi.org/10.18653/v1/2020.emnlp-main.51)
29. **Joint event extraction along shortest dependency paths using graph convolutional networks** · Balali, Ali, Asadpour, Masoud, Campos, Ricardo, Jatowt, Adam · `Knowledge-Based Systems 2020` · [📄](https://doi.org/10.1016/J.KNOSYS.2020.106492)
30. **Language Models are Few-Shot Learners** · Tom B. Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, Sandhini Agarwal, Ariel Herbert-Voss, Gretchen Krueger, Tom Henighan, Rewon Child, Aditya Ramesh, Daniel M. Ziegler, Jeffrey Wu, Clemens Winter, Christopher Hesse, Mark Chen, Eric Sigler, Mateusz Litwin, Scott Gray, Benjamin Chess, Jack Clark, Christopher Berner, Sam McCandlish, Alec Radford, Ilya Sutskever, Dario Amodei · `NeurIPS 2020` · [📄](https://www.semanticscholar.org/search?q=Language+Models+are+Few-Shot+Learners)
31. **Meta-Learning with Dynamic-Memory-Based Prototypical Network for Few-Shot Event Detection** · Deng, Shumin, Zhang, Ningyu, Kang, Jiaojian, Zhang, Yichi, Zhang, Wei, Chen, Huajun · `WSDM 2020` · [📄](https://doi.org/10.1145/3336191.3371796)
32. **Multi-Sentence Argument Linking** · Ebner, Seth, Xia, Patrick, Culkin, Ryan, Rawlins, Kyle, Van Durme, Benjamin · `ACL 2020` · [📄](https://doi.org/10.18653/v1/2020.acl-main.718)
33. **Spanbert: Improving pre-training by representing and predicting spans** · Joshi, Mandar, Chen, Danqi, Liu, Yinhan, Weld, Daniel S, Zettlemoyer, Luke, Levy, Omer · `ACL 2020` · [📄](https://doi.org/10.1162/tacl_a_00300)
34. **wav2vec 2.0: A framework for self-supervised learning of speech representations** · Baevski, Alexei, Zhou, Yuhao, Mohamed, Abdelrahman, Auli, Michael · `NeurIPS 2020` · [📄](https://doi.org/10.48550/arXiv.2006.11477)
35. **MAVEN: A Massive General Domain Event Detection Dataset** · Wang, Xiaozhi, Wang, Ziqi, Han, Xu, Jiang, Wangyi, Han, Rong, Liu, Zhiyuan, Li, Juanzi, Li, Peng, Lin, Yankai, Zhou, Jie · `EMNLP 2020` · [📄](https://www.semanticscholar.org/search?q=%7BMAVEN%7D%3A+%7BA%7D+%7BM%7Dassive+%7BG%7Deneral+%7BD%7Domain+%7BE%7Dvent+%7BD%7Detection+%7BD%7Dataset)
</details>

<details id="2019">
<summary>2019</summary>

1. **BART: Denoising sequence-to-sequence pre-training for natural language generation, translation, and comprehension** · Lewis, Mike, Liu, Yinhan, Goyal, Naman, Ghazvininejad, Marjan, Mohamed, Abdelrahman, Levy, Omer, Stoyanov, Ves, Zettlemoyer, Luke · `arXiv 2019` · [📄](https://doi.org/10.48550/arXiv.1910.13461)
2. **Bert: Pre-training of deep bidirectional transformers for language understanding** · Devlin, Jacob, Chang, Ming-Wei, Lee, Kenton, Toutanova, Kristina · `ACL 2019` · [📄](https://doi.org/10.18653/v1/N19-1423)
3. **Biomedical event extraction based on knowledge-driven tree-LSTM** · Li, Diya, Huang, Lifu, Ji, Heng, Han, Jiawei · `ACL 2019` · [📄](https://doi.org/10.18653/v1/N19-1145)
4. **Doc2EDAG: An End-to-End Document-level Framework for Chinese Financial Event Extraction** · Zheng, Shun, Cao, Wei, Xu, Wei, Bian, Jiang · `Proceedings of EMNLP-IJCNLP 2019` · [📄](https://doi.org/10.18653/v1/D19-1032)
5. **Empower event detection with bi-directional neural language model** · Zhang, Yunyan, Xu, Guangluan, Wang, Yang, Liang, Xiao, Wang, Lei, Huang, Tinglei · `Knowledge-Based Systems 2019` · [📄](https://doi.org/10.1016/j.knosys.2019.01.008)
6. **Entity, Relation, and Event Extraction with Contextualized Span Representations** · Wadden, David, Wennberg, Ulme, Luan, Yi, Hajishirzi, Hannaneh · `Proceedings of EMNLP-IJCNLP 2019` · [📄](https://doi.org/10.18653/v1/D19-1585)
7. **Event detection with multi-order graph convolution and aggregated attention** · Yan, Haoran, Jin, Xiaolong, Meng, Xiangbin, Guo, Jiafeng, Cheng, Xueqi · `Proceedings of EMNLP-IJCNLP 2019` · [📄](https://doi.org/10.18653/v1/D19-1582)
8. **Event extraction via rules and machine learning** · Gao, Xuepan, Diao, Zhengang, Wei, Kailin, Yang, Yuzhao, Li, Lei · `Proceedings of CCIS 2019` · [📄](https://doi.org/10.1109/CCIS48116.2019.9073732)
9. **Exploiting a more global context for event detection through bootstrapping** · Kodelja, Dorian, Besan\ccon, Romaric, Ferret, Olivier · `ECIR 2019` · [📄](https://doi.org/10.1007/978-3-030-15712-8_51)
10. **Exploring pre-trained language models for event extraction and generation** · Yang, Sen, Feng, Dawei, Qiao, Linbo, Kan, Zhigang, Li, Dongsheng · `ACL 2019` · [📄](https://doi.org/10.48550/arXiv.2505.12606)
11. **HMEAE: Hierarchical Modular Event Argument Extraction** · Xiaozhi Wang, Ziqi Wang, Xu Han, Zhiyuan Liu, Juanzi Li, Peng Li, Maosong Sun, Jie Zhou, Xiang Ren · `EMNLP-IJCNLP 2019` · [📄](https://doi.org/10.18653/v1/D19-1584)
12. **Joint Entity and Event Extraction with Generative Adversarial Imitation Learning** · Tongtao Zhang, Heng Ji, Avirup Sil · `Data Intell. 2019` · [📄](https://doi.org/10.1162/dint_a_00014)
13. **Joint Event and Temporal Relation Extraction with Shared Representations and Structured Prediction** · Han, Rujun, Ning, Qiang, Peng, Nanyun · `Proceedings of EMNLP-IJCNLP 2019` · [📄](https://doi.org/10.18653/v1/D19-1041)
14. **Mixture-kernel graph attention network for situation recognition** · Suhail, Mohammed, Sigal, Leonid · `ICCV 2019` · [📄](https://doi.org/10.1109/ICCV.2019.01046)
15. **One for All: Neural Joint Modeling of Entities and Events** · Trung Minh Nguyen, Thien Huu Nguyen · `AAAI 2019` · [📄](https://doi.org/10.1609/AAAI.V33I01.33016851)
16. **Open Domain Event Extraction Using Neural Latent Variable Models** · Liu, Xiao, Huang, He-Yan, Zhang, Yue · `ACL 2019` · [📄](https://doi.org/10.1002/cpe.8029)
17. **Open Event Extraction from Online Text using a Generative Adversarial Network** · Wang, Rui, Zhou, Deyu, He, Yulan · `Proceedings of EMNLP-IJCNLP 2019` · [📄](https://doi.org/10.18653/v1/D19-1027)
18. **Revisiting Joint Modeling of Cross-document Entity and Event Coreference Resolution** · Shany Barhom, Vered Shwartz, Alon Eirew, Michael Bugert, Nils Reimers, Ido Dagan · `ACL 2019` · [📄](https://doi.org/10.18653/v1/P19-1409)
19. **Roberta: A robustly optimized bert pretraining approach** · Liu, Yinhan, Ott, Myle, Goyal, Naman, Du, Jingfei, Joshi, Mandar, Chen, Danqi, Levy, Omer, Lewis, Mike, Zettlemoyer, Luke, Stoyanov, Veselin · `arXiv 2019` · [📄](https://doi.org/10.48550/arXiv.1907.11692)
20. **Slowfast networks for video recognition** · Feichtenhofer, Christoph, Fan, Haoqi, Malik, Jitendra, He, Kaiming · `ICCV 2019` · [📄](https://doi.org/10.1109/ICCV.2019.00630)
21. **Span-based joint entity and relation extraction with transformer pre-training** · Eberts, Markus, Ulges, Adrian · `arXiv 2019` · [📄](https://doi.org/10.48550/arXiv.1909.07755)
22. **TDDiscourse: A Dataset for Discourse-Level Temporal Ordering of Events** · Naik, Aakanksha, Breitfeller, Luke, Rose, Carolyn · `Proceedings of SIGdial 2019` · [📄](https://doi.org/10.18653/v1/W19-5929)
</details>

<details id="2018">
<summary>2018</summary>

1. **A Multi-Axis Annotation Scheme for Event Temporal Relations** · Ning, Qiang, Wu, Hao, Roth, Dan · `ACL 2018` · [📄](https://doi.org/10.18653/v1/P18-1122)
2. **A supervised machine learning approach for events extraction out of arabic tweets** · Smadi, Mohammad, Qawasmeh, Omar · `Proceedings of SNAMS 2018` · [📄](https://www.semanticscholar.org/search?q=A+supervised+machine+learning+approach+for+events+extraction+out+of+arabic+tweets)
3. **Collective Event Detection via a Hierarchical and Bias Tagging Networks with Gated Multi-level Attention Mechanisms** · Yubo Chen, Hang Yang, Kang Liu, Jun Zhao, Yantao Jia · `EMNLP 2018` · [📄](https://www.semanticscholar.org/search?q=Collective+Event+Detection+via+a+Hierarchical+and+Bias+Tagging+Networks+with+Gated+Multi-level+Attention+Mechanisms)
4. **Don't Annotate, but Validate: a Data-to-Text Method for Capturing Event Data** · Vossen, Piek, Ilievski, Filip, Postma, Marten, Segers, Roxane · `LREC 2018` · [📄](https://www.semanticscholar.org/paper/8a1022383fd97490bb9bd751637be3588a810fc3)
5. **End-to-end named entity extraction from speech** · Ghannay, Sahar, Caubriere, Antoine, Esteve, Yannick, Laurent, Antoine, Morin, Emmanuel · `arXiv 2018` · [📄](https://doi.org/10.48550/arXiv.1805.12045)
6. **Event Coreference Resolution: A Survey of Two Decades of Research** · Jing Lu, Vincent Ng · `IJCAI 2018` · [📄](https://doi.org/10.24963/ijcai.2018/773)
7. **Extracting biomedical events with parallel multi-pooling convolutional neural networks** · Li, Lishuang, Liu, Yang, Qin, Meiyue · `IEEE/ACM transactions on computational biology and bioinformatics 2018` · [📄](https://doi.org/10.1109/TCBB.2018.2868078)
8. **Graph Based Decoding for Event Sequencing and Coreference Resolution** · Zhengzhong Liu, Teruko Mitamura, Eduard H. Hovy · `COLING 2018` · [📄](https://doi.org/10.48550/arXiv.1806.05099)
9. **Graph convolutional networks with argument-aware pooling for event detection** · Nguyen, Thien, Grishman, Ralph · `AAAI 2018` · [📄](https://doi.org/10.1609/aaai.v32i1.12039)
10. **Jointly extracting event triggers and arguments by dependency-bridge RNN and tensor-based argument interaction** · Sha, Lei, Qian, Feng, Chang, Baobao, Sui, Zhifang · `AAAI 2018` · [📄](https://doi.org/10.1609/aaai.v32i1.12034)
11. **Jointly Multiple Events Extraction via Attention-based Graph Information Aggregation** · Liu, Xiao, Luo, Zhunchen, Huang, He-Yan · `EMNLP 2018` · [📄](https://doi.org/10.18653/v1/D18-1156)
12. **Scale up event extraction learning via automatic training data generation** · Zeng, Ying, Feng, Yansong, Ma, Rong, Wang, Zheng, Yan, Rui, Shi, Chongde, Zhao, Dongyan · `AAAI 2018` · [📄](https://doi.org/10.1609/aaai.v32i1.12030)
13. **Semi-Supervised Event Extraction with Paraphrase Clusters** · Ferguson, James, Lockard, Colin, Weld, Daniel S, Hajishirzi, Hannaneh · `ACL 2018` · [📄](https://www.semanticscholar.org/search?q=Semi-Supervised+Event+Extraction+with+Paraphrase+Clusters)
14. **DCFEE: A Document-level Chinese Financial Event Extraction System based on Automatically Labeled Training Data** · Yang, Hang, Chen, Yubo, Liu, Kang, Xiao, Yang, Zhao, Jun · `Proceedings of ACL 2018, System Demonstrations 2018` · [📄](https://doi.org/10.18653/v1/P18-4009)
</details>

<details id="2017">
<summary>2017</summary>

1. **A hybrid method for extraction of events from natural language text** · Guda, Vanitha, Sanampudi, SK · `Proceedings of IC3T 2017` · [📄](https://doi.org/10.1007/978-981-10-3223-3_28)
2. **Automatically labeled data generation for large scale event extraction** · Chen, Yubo, Liu, Shulin, Zhang, Xiang, Liu, Kang, Zhao, Jun · `ACL 2017` · [📄](https://doi.org/10.18653/v1/P17-1038)
3. **Commonly uncommon: Semantic sparsity in situation recognition** · Yatskar, Mark, Ordonez, Vicente, Zettlemoyer, Luke, Farhadi, Ali · `Proceedings of IEEE Conference on Computer Vision and Pattern Recognition 2017` · [📄](https://doi.org/10.1109/CVPR.2017.671)
4. **Exploiting Argument Information to Improve Event Detection via Supervised Attention Mechanisms** · Shulin Liu, Yubo Chen, Kang Liu, Jun Zhao · `ACL 2017` · [📄](https://www.semanticscholar.org/search?q=Exploiting+Argument+Information+to+Improve+Event+Detection+via+Supervised+Attention+Mechanisms)
5. **Exploiting document level information to improve event detection via recurrent neural networks** · Duan, Shaoyang, He, Ruifang, Zhao, Wenli · `Proceedings of IJCNLP 2017` · [📄](https://www.semanticscholar.org/paper/156605618da27457f84f9328862222096dbcebd7)
6. **Improving event extraction via multimodal integration** · Zhang, Tongtao, Whitehead, Spencer, Zhang, Hanwang, Li, Hongzhi, Ellis, Joseph, Huang, Lifu, Liu, Wei, Ji, Heng, Chang, Shih-Fu · `ACM MM 2017` · [📄](https://doi.org/10.1145/3123266.3123294)
7. **Integrating Order Information and Event Relation for Script Event Prediction** · Zhongqing Wang, Yue Zhang, Ching-Yun Chang · `EMNLP 2017` · [📄](https://www.semanticscholar.org/search?q=Integrating+Order+Information+and+Event+Relation+for+Script+Event+Prediction)
8. **News feature extraction for events on social network platforms** · Jin, Peiquan, Mu, Lin, Zheng, Lizhou, Zhao, Jie, Yue, Lihua · `WWW 2017` · [📄](https://doi.org/10.1145/3041021.3054151)
9. **Quo vadis, action recognition? a new model and the kinetics dataset** · Carreira, Joao, Zisserman, Andrew · `Proceedings of IEEE Conference on Computer Vision and Pattern Recognition 2017` · [📄](https://doi.org/10.1109/CVPR.2017.502)
10. **Recurrent models for situation recognition** · Mallya, Arun, Lazebnik, Svetlana · `Proceedings of IEEE international conference on computer vision 2017` · [📄](https://doi.org/10.1109/ICCV.2017.57)
11. **Situation recognition with graph neural networks** · Li, Ruiyu, Tapaswi, Makarand, Liao, Renjie, Jia, Jiaya, Urtasun, Raquel, Fidler, Sanja · `Proceedings of IEEE international conference on computer vision 2017` · [📄](https://doi.org/10.1109/ICCV.2017.448)
12. **TAMU at KBP 2017: Event nugget detection and coreference resolution** · Choubey, Prafulla Kumar, Huang, Ruihong · `arXiv 2017` · [📄](https://doi.org/10.48550/arXiv.1711.02162)
</details>

<details id="2016">
<summary>2016</summary>

1. **A probabilistic soft logic based approach to exploiting latent and global information in event classification** · Liu, Shulin, Liu, Kang, He, Shizhu, Zhao, Jun · `AAAI 2016` · [📄](https://doi.org/10.1609/aaai.v30i1.10375)
2. **Cross-genre event extraction with knowledge enrichment** · Li, Hao, Ji, Heng · `ACL 2016` · [📄](https://doi.org/10.1609/aaai.v39i11.33246)
3. **Deep residual learning for image recognition** · He, Kaiming, Zhang, Xiangyu, Ren, Shaoqing, Sun, Jian · `Proceedings of IEEE conference on computer vision and pattern recognition 2016` · [📄](https://www.semanticscholar.org/search?q=Deep+residual+learning+for+image+recognition)
4. **Deep speech 2: End-to-end speech recognition in english and mandarin** · Amodei, Dario, Ananthanarayanan, Sundaram, Anubhai, Rishita, Bai, Jingliang, Battenberg, Eric, Case, Carl, Casper, Jared, Catanzaro, Bryan, Cheng, Qiang, Chen, Guoliang, others · `ICML 2016` · [📄](https://www.semanticscholar.org/search?q=Deep+speech+2%3A+End-to-end+speech+recognition+in+english+and+mandarin)
5. **Efficient adverse drug event extraction using Twitter sentiment analysis** · Peng, Yang, Moh, Melody, Moh, Teng-Sheng · `Proceedings of ASONAM 2016` · [📄](https://doi.org/10.1109/ASONAM.2016.7752365)
6. **Event causality extraction based on connectives analysis** · Zhao, Sendong, Liu, Ting, Zhao, Sicheng, Chen, Yiheng, Nie, Jian-Yun · `Neurocomputing 2016` · [📄](https://doi.org/10.1016/j.neucom.2015.09.066)
7. **Event extraction via bidirectional long short-term memory tensor neural networks** · Chen, Yubo, Liu, Shulin, He, Shizhu, Liu, Kang, Zhao, Jun · `International Symposium on Natural Language Processing Based on Naturally Annotated Big Data 2016` · [📄](https://www.semanticscholar.org/search?q=Event+extraction+via+bidirectional+long+short-term+memory+tensor+neural+networks)
8. **Event Nugget Detection with Forward-Backward Recurrent Neural Networks** · Reza Ghaeini, Xiaoli Z. Fern, Liang Huang, Prasad Tadepalli · `ACL 2016` · [📄](https://doi.org/10.18653/v1/P16-2060)
9. **Faster R-CNN: Towards real-time object detection with region proposal networks** · Ren, Shaoqing, He, Kaiming, Girshick, Ross, Sun, Jian · `IEEE transactions on pattern analysis and machine intelligence 2016` · [📄](https://doi.org/10.1109/TPAMI.2016.2577031)
10. **Joint event extraction based on skip-window convolutional neural networks** · Zhang, Zhengkuan, Xu, Weiran, Chen, Qianqian · `Proceedings of ICCPOL 2016` · [📄](https://doi.org/10.1007/978-3-319-50496-4_27)
11. **Joint event extraction via recurrent neural networks** · Nguyen, Thien Huu, Cho, Kyunghyun, Grishman, Ralph · `ACL 2016` · [📄](https://doi.org/10.18653/v1/N16-1034)
12. **Joint Extraction of Events and Entities within a Document Context** · Yang, Bishan, Mitchell, Tom · `ACL 2016` · [📄](https://www.semanticscholar.org/search?q=Joint+Extraction+of+Events+and+Entities+within+a+Document+Context)
13. **Leveraging FrameNet to Improve Automatic Event Detection** · Shulin Liu, Yubo Chen, Shizhu He, Kang Liu, Jun Zhao · `ACL 2016` · [📄](https://doi.org/10.18653/v1/P16-1201)
14. **Liberal event extraction and event schema induction** · Huang, Lifu, Cassidy, Taylor, Feng, Xiaocheng, Ji, Heng, Voss, Clare, Han, Jiawei, Sil, Avirup · `ACL 2016` · [📄](https://doi.org/10.18653/v1/P16-1025)
15. **Lookahead convolution layer for unidirectional recurrent neural networks** · Wang, Chong, Yogatama, Dani, Coates, Adam, Han, Tony, Hannun, Awni, Xiao, Bo · `Unknown venue 2016` · [📄](https://www.semanticscholar.org/search?q=Lookahead+convolution+layer+for+unidirectional+recurrent+neural+networks)
16. **Overview of the Bacteria Biotope Task at BioNLP Shared Task 2016** · Louise Deléger, Robert Bossy, Estelle Chaix, Mouhamadou Ba, Arnaud Ferré, Philippe Bessières, Claire Nédellec · `Workshop on Biomedical Natural Language Processing 2016` · [📄](https://doi.org/10.18653/v1/W16-3002)
17. **Rules based event extraction from natural language text** · Guda, Vanitha, Sanampudi, Suresh Kumar · `Proceedings of RTEICT 2016` · [📄](https://doi.org/10.1109/RTEICT.2016.7807771)
18. **Situation recognition: Visual semantic role labeling for image understanding** · Yatskar, Mark, Zettlemoyer, Luke, Farhadi, Ali · `Proceedings of IEEE conference on computer vision and pattern recognition 2016` · [📄](https://www.semanticscholar.org/search?q=Situation+recognition%3A+Visual+semantic+role+labeling+for+image+understanding)
19. **The Storyline Annotation and Representation Scheme (StaR): A Proposal** · Caselli, Tommaso, Vossen, Piek · `Proceedings of 2nd Workshop on Computing News Storylines (CNS 2016) 2016` · [📄](https://www.semanticscholar.org/search?q=The+Storyline+Annotation+and+Representation+Scheme+%28%7BS%7Dta%7BR%7D%29%3A+A+Proposal)
</details>

<details id="2015">
<summary>2015</summary>

1. **A domain-independent rule-based framework for event extraction** · Valenzuela-Escárcega, Marco A, Hahn-Powell, Gus, Surdeanu, Mihai, Hicks, Thomas · `Proceedings of ACL-IJCNLP 2015` · [📄](https://doi.org/10.48550/arXiv.1509.07513)
2. **An unsupervised framework of exploring events on twitter: Filtering, extraction and categorization** · Zhou, Deyu, Chen, Liangyu, He, Yulan · `AAAI 2015` · [📄](https://doi.org/10.1609/aaai.v29i1.9526)
3. **Diamonds in the rough: Event extraction from imperfect microblog data** · Intxaurrondo, Ander, Agirre, Eneko, De Lacalle, Oier Lopez, Surdeanu, Mihai · `ACL 2015` · [📄](https://doi.org/10.3115/v1/N15-1066)
4. **Event detection and domain adaptation with convolutional neural networks** · Nguyen, Thien Huu, Grishman, Ralph · `ACL 2015` · [📄](https://www.semanticscholar.org/search?q=Event+detection+and+domain+adaptation+with+convolutional+neural+networks)
5. **Event extraction via dynamic multi-pooling convolutional neural networks** · Chen, Yubo, Xu, Liheng, Liu, Kang, Zeng, Daojian, Zhao, Jun · `ACL 2015` · [📄](https://www.semanticscholar.org/search?q=Event+extraction+via+dynamic+multi-pooling+convolutional+neural+networks)
6. **From Light to Rich ERE: Annotation of Entities, Relations, and Events** · Song, Zhiyi, Bies, Ann, Strassel, Stephanie, Riese, Tom, Mott, Justin, Ellis, Joe, Wright, Jonathan, Kulick, Seth, Ryant, Neville, Ma, Xiaoyi · `Proceedings of 3rd Workshop on EVENTS: Definition, Detection, Coreference, and Representation 2015` · [📄](https://doi.org/10.3115/v1/W15-0812)
7. **Imagenet large scale visual recognition challenge** · Russakovsky, Olga, Deng, Jia, Su, Hao, Krause, Jonathan, Satheesh, Sanjeev, Ma, Sean, Huang, Zhiheng, Karpathy, Andrej, Khosla, Aditya, Bernstein, Michael, others · `International journal of computer vision 2015` · [📄](https://doi.org/10.1007/s11263-015-0816-y)
8. **Overview of TAC KBP 2015 Event Nugget Track** · Teruko Mitamura, Zhengzhong Liu, Eduard H. Hovy · `Theory and Applications of Categories 2015` · [📄](https://api.semanticscholar.org/CorpusID:43923561)
9. **Weakly supervised extraction of computer security events from twitter** · Ritter, Alan, Wright, Evan, Casey, William, Mitchell, Tom · `WWW 2015` · [📄](https://doi.org/10.1145/2736277.2741083)
</details>

<details id="2014">
<summary>2014</summary>

1. **An Analysis of Causality between Events and its Relation to Temporal Information** · Mirza, Paramita, Tonelli, Sara · `COLING 2014` · [📄](https://www.semanticscholar.org/search?q=An+Analysis+of+Causality+between+Events+and+its+Relation+to+Temporal+Information)
2. **An Annotation Framework for Dense Event Ordering** · Cassidy, Taylor, McDowell, Bill, Chambers, Nathanael, Bethard, Steven · `ACL 2014` · [📄](https://doi.org/10.3115/v1/P14-2082)
3. **An event extraction model based on timeline and user analysis in latent dirichlet allocation** · Tsolmon, Bayar, Lee, Kyung-Soon · `SIGIR 2014` · [📄](https://doi.org/10.1145/2600428.2609541)
4. **Detecting Subevent Structure for Event Coreference Resolution** · Jun Araki, Zhengzhong Liu, Eduard H. Hovy, Teruko Mitamura · `LREC 2014` · [📄](https://www.semanticscholar.org/paper/265e990567dffc3b9fbb66cc3f6e299c91c0bded)
5. **Extracting Temporal and Causal Relations between Events** · Paramita Mirza · `ACL 2014` · [📄](https://www.semanticscholar.org/search?q=Extracting+Temporal+and+Causal+Relations+between+Events)
6. **Glove: Global vectors for word representation** · Pennington, Jeffrey, Socher, Richard, Manning, Christopher D · `EMNLP 2014` · [📄](https://doi.org/10.3115/v1/D14-1162)
7. **Improved conditional random fields model with multi-trigger embedding for Chinese event extraction** · He, Ruifang, Zhang, Yang, Li, Tuo, Hu, Qinghua · `WWW 2014` · [📄](https://doi.org/10.1007/s11280-013-0231-7)
8. **Major life event extraction from twitter based on congratulations/condolences speech acts** · Li, Jiwei, Ritter, Alan, Cardie, Claire, Hovy, Eduard · `EMNLP 2014` · [📄](https://doi.org/10.3115/v1/D14-1214)
9. **Overview of the english slot filling track at the tac2014 knowledge base population evaluation** · Surdeanu, Mihai, Ji, Heng · `Proceedings of TAC 2014` · [📄](https://www.semanticscholar.org/search?q=Overview+of+the+english+slot+filling+track+at+the+tac2014+knowledge+base+population+evaluation)
10. **R2E: Rule-based Event Extractor** · Dutkiewicz, Jakub, Nowak, Maciej, Jedrzejek, Czeslaw · `RuleML 2014` · [📄](https://www.semanticscholar.org/paper/1214b7322910d4f5aa7c2d1d1d0cf10a5c79488e)
11. **Socio-political event extraction using a rule-based approach** · Danilova, Vera, Popova, Svetlana · `Proceedings of OTM 2014` · [📄](https://doi.org/10.1007/978-3-662-45550-0_55)
12. **Using a sledgehammer to crack a nut? Lexical diversity and event coreference resolution** · Cybulska, Agata, Vossen, Piek · `LREC 2014` · [📄](https://www.semanticscholar.org/paper/0fabeb29eee19ca80b6f424d8cd86ac52ac96eb0)
13. **Very deep convolutional networks for large-scale image recognition** · Simonyan, Karen, Zisserman, Andrew · `arXiv 2014` · [📄](https://doi.org/10.48550/arXiv.1409.1556)
14. **HiEve: A Corpus for Extracting Event Hierarchies from News Stories** · Glavaš, Goran, Šnajder, Jan, Moens, Marie-Francine, Kordjamshidi, Parisa · `LREC 2014` · [📄](https://www.semanticscholar.org/search?q=%7BH%7Di%7BE%7Dve%3A+A+Corpus+for+Extracting+Event+Hierarchies+from+News+Stories)
</details>

<details id="2013">
<summary>2013</summary>

1. **BioCause: Annotating and analysing causality in the biomedical domain** · Mih\uail\ua, Claudiu, Ohta, Tomoko, Pyysalo, Sampo, Ananiadou, Sophia · `BMC bioinformatics 2013` · [📄](https://doi.org/10.1186/1471-2105-14-2)
2. **BioNLP shared Task 2013 – An Overview of the Bacteria Biotope Task** · Robert Bossy, Wiktoria Golik, Zoran Ratković, Philippe Bessières, Claire Nédellec · `BioNLP 2013` · [📄](https://api.semanticscholar.org/CorpusID:826766)
3. **Combining rules and machine learning for extraction of temporal expressions and events from clinical narratives** · Kovačević, Aleksandar, Dehghan, Azad, Filannino, Michele, Keane, John A, Nenadic, Goran · `Journal of the American Medical Informatics Association 2013` · [📄](https://doi.org/10.1136/amiajnl-2013-001625)
4. **Efficient estimation of word representations in vector space** · Mikolov, Tomas, Chen, Kai, Corrado, Greg, Dean, Jeffrey · `arXiv 2013` · [📄](https://doi.org/10.48550/arXiv.1301.3781)
5. **Joint event extraction via structured prediction with global features** · Li, Qi, Ji, Heng, Huang, Liang · `ACL 2013` · [📄](https://www.semanticscholar.org/search?q=Joint+event+extraction+via+structured+prediction+with+global+features)
6. **The Genia Event Extraction Shared Task, 2013 Edition - Overview** · Kim, Jin-Dong, Wang, Yue, Yasunori, Yamamoto · `Proceedings of BioNLP Shared Task 2013 Workshop 2013` · [📄](https://www.semanticscholar.org/search?q=The+%7BG%7Denia+Event+Extraction+Shared+Task%2C+2013+Edition+-+Overview)
</details>

<details id="2012">
<summary>2012</summary>

1. **Automatic event extraction with structured preference modeling** · Lu, Wei, Roth, Dan · `ACL 2012` · [📄](https://doi.org/10.1145/3664647.3680669)
2. **BRAT: a web-based tool for NLP-assisted text annotation** · Stenetorp, Pontus, Pyysalo, Sampo, Topić, Goran, Ohta, Tomoko, Ananiadou, Sophia, Tsujii, Jun’ichi · `ACL 2012` · [📄](https://www.semanticscholar.org/search?q=BRAT%3A+a+web-based+tool+for+NLP-assisted+text+annotation)
3. **Event extraction across multiple levels of biological organization** · Pyysalo, Sampo, Ohta, Tomoko, Miwa, Makoto, Cho, Han-Cheol, Tsujii, Jun'ichi, Ananiadou, Sophia · `Bioinformatics 2012` · [📄](https://www.semanticscholar.org/search?q=Event+extraction+across+multiple+levels+of+biological+organization)
4. **Joint Entity and Event Coreference Resolution across Documents** · Heeyoung Lee, Marta Recasens, Angel X. Chang, Mihai Surdeanu, Dan Jurafsky · `EMNLP-CoNLL 2012` · [📄](https://www.semanticscholar.org/paper/1048bc450f2698c7d41dbb3679c837323de400fb)
5. **Joint modeling for chinese event extraction with rich linguistic features** · Chen, Chen, Ng, Vincent · `Proceedings of COLING 2012 2012` · [📄](https://www.semanticscholar.org/search?q=Joint+modeling+for+chinese+event+extraction+with+rich+linguistic+features)
6. **Modeling textual cohesion for event extraction** · Huang, Ruihong, Riloff, Ellen · `AAAI 2012` · [📄](https://doi.org/10.1609/aaai.v26i1.8354)
7. **Real-time event extraction for driving information from social sensors** · Sakaki, Takeshi, Matsuo, Yutaka, Yanagihara, Tadashi, Chandrasiri, Naiwala P, Nawa, Kazunari · `Proceedings of CYBER 2012` · [📄](https://doi.org/10.1109/CYBER.2012.6392557)
</details>

<details id="2011">
<summary>2011</summary>

1. **An Overview of Event Extraction from Text** · Frederik Hogenboom, Flavius Frasincar, Uzay Kaymak, Franciska de Jong · `ISWC Workshop 2011` · [📄](https://www.semanticscholar.org/paper/1f58c89944e621a6bec06b1adc0aca3832815647)
2. **Blanc: Implementing the rand index for coreference evaluation** · Recasens, Marta, Hovy, Eduard · `Natural language engineering 2011` · [📄](https://doi.org/10.1017/S135132491000029X)
3. **Event extraction as dependency parsing** · McClosky, David, Surdeanu, Mihai, Manning, Christopher D · `ACL 2011` · [📄](https://www.semanticscholar.org/paper/4b0983f8864f0599c93b1168aefd443877ea1bca)
4. **Fast and robust joint models for biomedical event extraction** · Riedel, Sebastian, McCallum, Andrew · `EMNLP 2011` · [📄](https://www.semanticscholar.org/search?q=Fast+and+robust+joint+models+for+biomedical+event+extraction)
5. **Generalizing biomedical event extraction** · Björne, Jari, Salakoski, Tapio · `Proceedings of BioNLP 2011` · [📄](https://www.semanticscholar.org/paper/97c9b4ef33af9d084996c7a93c8dc520d56fc925)
6. **Knowledge base population: Successful approaches and challenges** · Ji, Heng, Grishman, Ralph · `ACL 2011` · [📄](https://www.semanticscholar.org/paper/77d2698e8efadda698b0edb457cd8de75224bfa0)
7. **Overview of Genia Event Task in BioNLP Shared Task 2011** · Kim, Jin-Dong, Wang, Yue, Takagi, Toshihisa, Yonezawa, Akinori · `Proceedings of BioNLP Shared Task 2011 Workshop 2011` · [📄](https://www.semanticscholar.org/search?q=Overview+of+%7BG%7Denia+Event+Task+in+%7BB%7Dio%7BNLP%7D+Shared+Task+2011)
8. **Using cross-entity inference to improve event extraction** · Hong, Yu, Zhang, Jianfeng, Ma, Bin, Yao, Jianmin, Zhou, Guodong, Zhu, Qiaoming · `ACL 2011` · [📄](https://www.semanticscholar.org/paper/e17a4ce03444b4cf8b11122ff980b6f2e3ec9b8e)
9. **Using Rules to Extract Event Information from Sentences** · Sun, Rong, Zhou, Wen, Liu, Zong-Tian · `Journal of Chinese Computer Systems 2011` · [📄](https://www.semanticscholar.org/paper/64bda910592bf093dabfa457f69a0899a9b0450a)
</details>

<details id="2010">
<summary>2010</summary>

1. **Event extraction with complex event classification using rich features** · Miwa, Makoto, S\aetre, Rune, Kim, Jin-Dong, Tsujii, Jun'ichi · `Journal of bioinformatics and computational biology 2010` · [📄](https://doi.org/10.1142/S0219720010004586)
2. **Lancet: a high precision medication event extraction system for clinical text** · Li, Zuofeng, Liu, Feifan, Antieau, Lamont, Cao, Yonggang, Yu, Hong · `Journal of the American Medical Informatics Association 2010` · [📄](https://doi.org/10.1136/jamia.2010.004077)
3. **Using document level cross-event inference to improve event extraction** · Liao, Shasha, Grishman, Ralph · `ACL 2010` · [📄](https://www.semanticscholar.org/search?q=Using+document+level+cross-event+inference+to+improve+event+extraction)
</details>

<details id="2009">
<summary>2009</summary>

1. **A unified model of phrasal and sentential evidence for information extraction** · Patwardhan, Siddharth, Riloff, Ellen · `EMNLP 2009` · [📄](https://doi.org/10.3115/1699510.1699530)
2. **Graph-based Event Coreference Resolution** · Zheng Chen, Heng Ji · `ACL Workshop 2009` · [📄](https://www.semanticscholar.org/search?q=Graph-based+Event+Coreference+Resolution)
3. **Language specific issue and feature exploration in Chinese event extraction** · Chen, Zheng, Ji, Heng · `ACL 2009` · [📄](https://www.semanticscholar.org/search?q=Language+specific+issue+and+feature+exploration+in+Chinese+event+extraction)
4. **Overview of BioNLP'09 Shared Task on Event Extraction** · Jin-Dong Kim, Tomoko Ohta, Sampo Pyysalo, Yoshinobu Kano, Jun&apos;ichi Tsujii · `NAACL-HLT 2009` · [📄](https://doi.org/10.3115/1572340.1572342)
5. **Syntactic dependency based heuristics for biological event extraction** · Kilicoglu, Halil, Bergler, Sabine · `Proceedings of BioNLP 2009` · [📄](https://doi.org/10.1109/TCBB.2019.2916346)
</details>

<details id="2008">
<summary>2008</summary>

1. **Real-time news event extraction for global crisis monitoring** · Tanev, Hristo, Piskorski, Jakub, Atkinson, Martin · `Proceedings of NLDB 2008` · [📄](https://doi.org/10.1007/978-3-540-69858-6_21)
2. **Refining event extraction through cross-document inference** · Ji, Heng, Grishman, Ralph · `ACL 2008` · [📄](https://www.semanticscholar.org/paper/f98ebc10ce8c48020d21cca041de2a3346ce31d9)
</details>

<details id="2006">
<summary>2006</summary>

1. **Ace 2005 multilingual training corpus** · Walker, Christopher, Strassel, Stephanie, Medero, Julie, Maeda, Kazuaki · `(No Title) 2006` · [📄](https://www.semanticscholar.org/paper/b9ba0b2e37e31b4b1b28d3f0f8402d71fa688912)
2. **Event extraction from heterogeneous news sources** · Naughton, Martina, Kushmerick, Nicholas, Carthy, Joseph · `AAAI 2006` · [📄](https://www.semanticscholar.org/paper/88b7439fbbe41ae2f741a39c6b851b589320d640)
3. **The stages of event extraction** · Ahn, David · `Proceedings of Workshop on Annotating and Reasoning about Time and Events 2006` · [📄](https://doi.org/10.3115/1629235.1629236)
</details>

<details id="2005">
<summary>2005</summary>

1. **ACE 2004 Multilingual Training Corpus** · Mitchell, Alexis, Strassel, Stephanie, Huang, Shudong, Zakhary, Ramez · `Unknown venue 2005` · [📄](https://doi.org/10.35111/8m4r-v312)
2. **On coreference resolution performance metrics** · Luo, Xiaoqiang · `EMNLP 2005` · [📄](https://doi.org/10.3115/1220575.1220579)
3. **The Specification Language TimeML** · James Pustejovsky, Robert Ingria, Roser Saurí, José M. Castaño, Jessica Littman, Robert J. Gaizauskas, Andrea Setzer, Graham Katz, Inderjeet Mani · `The Language of Time - A Reader 2005` · [📄](https://www.semanticscholar.org/paper/753b5d5fc34e3e8527808ee0a2a00cb1c4f6c879)
</details>

<details id="2004">
<summary>2004</summary>

1. **Rouge: A package for automatic evaluation of summaries** · Lin, Chin-Yew · `Text summarization branches out 2004` · [📄](https://www.semanticscholar.org/paper/60b05f32c32519a809f21642ef1eb3eaf3848008)
2. **The Automatic Content Extraction (ACE) Program -- Tasks, Data, and Evaluation** · Doddington, George, Mitchell, Alexis, Przybocki, Mark, Ramshaw, Lance, Strassel, Stephanie, Weischedel, Ralph · `LREC 2004` · [📄](https://www.semanticscholar.org/paper/0617dd6924df7a3491c299772b70e90507b195dc)
</details>

<details id="2003">
<summary>2003</summary>

1. **Background to framenet** · Fillmore, Charles J, Johnson, Christopher R, Petruck, Miriam RL · `International journal of lexicography 2003` · [📄](https://doi.org/10.1093/IJL/16.3.235)
2. **Survival analysis part I: basic concepts and first analyses** · Clark, Taane G, Bradburn, Michael J, Love, Sharon B, Altman, Douglas G · `British journal of cancer 2003` · [📄](https://doi.org/10.1038/sj.bjc.6601118)
3. **The timebank corpus** · Pustejovsky, James, Hanks, Patrick, Sauri, Roser, See, Andrew, Gaizauskas, Robert, Setzer, Andrea, Radev, Dragomir, Sundheim, Beth, Day, David, Ferro, Lisa, others · `Corpus linguistics 2003` · [📄](https://www.semanticscholar.org/paper/ba08d6feae275cfe1f4d957b3cfc3ab4a7917344)
</details>

<details id="pre-2002">
<summary>Pre - 2002</summary>

1. **Automatic evaluation of machine translation quality using n-gram co-occurrence statistics** · Doddington, George · `Proceedings of second international conference on Human Language Technology Research 2002` · [📄](https://doi.org/10.3115/1289189.1289273)
2. **Bleu: a method for automatic evaluation of machine translation** · Papineni, Kishore, Roukos, Salim, Ward, Todd, Zhu, Wei-Jing · `ACL 2002` · [📄](https://doi.org/10.3115/1073083.1073135)
3. **Entity-Relationship Modeling: Historical Events, Future Trends, and Lessons Learned** · Peter Pin-Shan Chen · `Software Pioneers 2002` · [📄](https://doi.org/10.1007/978-3-642-59412-0_17)

4. **Entity-based cross-document coreferencing using the vector space model** · Bagga, Amit, Baldwin, Breck · `COLING 1998` · [📄](https://doi.org/10.3115/980845.980859)

5. **A Model-Theoretic Coreference Scoring Scheme** · Vilain, Marc, Burger, John, Aberdeen, John, Connolly, Dennis, Hirschman, Lynette · `Proceedings of MUC 1995` · [📄](https://doi.org/10.3115/1072399.1072405)

6. **Overview of the Fourth Message Understanding Evaluation and Conference** · Sundheim, Beth M · `Fourth Message Understanding Conference (MUC-4): Proceedings of a Conference Held in McLean, Virginia, June 16-18, 1992 1992` · [📄](https://www.semanticscholar.org/search?q=Overview+of+the+Fourth+%7BM%7Dessage+%7BU%7Dnderstanding+%7BE%7Dvaluation+and+%7BC%7Donference)

7. **Overview of the Third Message Understanding Evaluation and Conference** · Sundheim, Beth M · `Third Message Understanding Conference (MUC-3): Proceedings of a Conference Held in San Diego, California, May 21-23, 1991 1991` · [📄](https://www.semanticscholar.org/search?q=Overview+of+the+Third+%7BM%7Dessage+%7BU%7Dnderstanding+%7BE%7Dvaluation+and+%7BC%7Donference)
</details>

## 🔖 BibTeX
```bibtex
@article{li2025event,
  title={Event Extraction in Large Language Model},
  author={Li, Bobo and Han, Xudong and Liu, Jiang and Ding, Yuzhe and Jing, Liqiang and Zhang, Zhaoqi and Li, Jinheng and Du, Xinya and Li, Fei and Zhang, Meishan and Zhang, Min and Sun, Aixin and Yu, Philip S. and Fei, Hao},
  journal={arXiv preprint arXiv:2512.19537},
  year={2025},
  url={https://arxiv.org/abs/2512.19537}
}
```
