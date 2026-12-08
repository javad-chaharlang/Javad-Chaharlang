<div align="center">

<img src="assets/research-identity.webp" alt="Javad Chaharlang, PhD — Quantum Computing &amp; AI Researcher. Quantum Machine Learning, Quantum Signal Processing and Information Security." width="100%">

[**LinkedIn**](https://www.linkedin.com/in/javad-chaharlang-ph-d-7b417555/) · [**Google Scholar**](https://scholar.google.com/citations?user=dWVhDjMAAAAJ&hl=en) · [**ORCID**](https://orcid.org/0000-0001-9558-8414) · [**ResearchGate**](https://www.researchgate.net/profile/Javad-Chaharlang)

[Quantum Signal Lab](#flagship-project--quantum-signal-lab) · [EJRIS](#featured-research-software--ejris) · [Roadmap](#current-roadmap) · [Publications](#selected-peer-reviewed-publications)

</div>

## About me

I am a researcher working at the intersection of quantum computing and artificial intelligence, with expertise in quantum machine learning, quantum signal processing, and information security. My work focuses on how quantum and hybrid quantum–classical systems can represent, process, and protect audio and images.

In **AI for Quantum**, I explore how machine learning can guide decisions about quantum experiments, such as selecting a measurement budget. In **Quantum for AI**, I evaluate quantum data representations and kernels on learning tasks, using classical methods as benchmarks.

I hold a PhD in Computer Engineering and have more than 15 years of combined experience in university teaching, academic research, and technical projects. I develop **Quantum Signal Lab** for reproducible quantum research and hands-on education, and **EJRIS** for AI-assisted scholarly workflows that link proposed revisions to evidence and researcher approval.

## Flagship project — Quantum Signal Lab

<a href="https://javad-chaharlang.github.io/quantum-signal-lab/"><img src="assets/quantum-signal-lab.webp" alt="Quantum Signal Lab — From classical signals to quantum intelligence. Bilingual education and reproducible research." width="100%"></a>

<div align="center">

[**20-chapter curriculum**](https://javad-chaharlang.github.io/quantum-signal-lab/fundamentals/) · [**آزمایشگاه فارسی**](https://javad-chaharlang.github.io/quantum-signal-lab/fa/) · [**Hands-on measurement chapter**](https://javad-chaharlang.github.io/quantum-signal-lab/fundamentals/09/)

[Interactive laboratory](https://javad-chaharlang.github.io/quantum-signal-lab/interactive/) · [Quantum Benchmark Center](https://javad-chaharlang.github.io/quantum-signal-lab/research/center/) · [Source repository](https://github.com/javad-chaharlang/quantum-signal-lab) · [Research roadmap](https://github.com/javad-chaharlang/quantum-signal-lab/blob/main/ROADMAP.md)

[![Scientific release v0.6.0](https://img.shields.io/badge/scientific_release-v0.6.0-087e83?style=flat-square)](https://github.com/javad-chaharlang/quantum-signal-lab/releases/tag/v0.6.0)
[![Scientific CI](https://github.com/javad-chaharlang/quantum-signal-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/javad-chaharlang/quantum-signal-lab/actions/workflows/ci.yml)
[![Bilingual site](https://github.com/javad-chaharlang/quantum-signal-lab/actions/workflows/learning-pages.yml/badge.svg)](https://github.com/javad-chaharlang/quantum-signal-lab/actions/workflows/learning-pages.yml)

</div>

**From classical signals to quantum intelligence.** An open English–Persian laboratory for learning how quantum circuits encode, process and reconstruct audio and images. The 20-chapter foundations curriculum covers states, gates, algorithms, measurement and noise. The hands-on edition adds worked investigations, Qiskit circuits, executed outputs and browser experiments with adjustable parameters.

### Learn · Implement · Experiment

| Learning track | Scope | English | فارسی |
|---|---|---|---|
| Quantum foundations | 20 chapters from mathematics to algorithms and resource analysis | [Learn](https://javad-chaharlang.github.io/quantum-signal-lab/fundamentals/) | [مبانی](https://javad-chaharlang.github.io/quantum-signal-lab/fa/fundamentals/) |
| Quantum audio | QRDA, FRQA, QRDS, QRMA-inspired | [Explore](https://javad-chaharlang.github.io/quantum-signal-lab/audio/qrda/) | [صوت](https://javad-chaharlang.github.io/quantum-signal-lab/fa/audio/qrda/) |
| Quantum imaging | FRQI, NEQR | [Explore](https://javad-chaharlang.github.io/quantum-signal-lab/image/frqi/) | [تصویر](https://javad-chaharlang.github.io/quantum-signal-lab/fa/image/frqi/) |
| Coherent processing | Addressed reversible operations | [Explore](https://javad-chaharlang.github.io/quantum-signal-lab/processing/operations/) | [پردازش](https://javad-chaharlang.github.io/quantum-signal-lab/fa/processing/operations/) |
| Interactive laboratory | Six analytic ideal-model browser demonstrations | [Experiment](https://javad-chaharlang.github.io/quantum-signal-lab/interactive/) | [آزمایش تعاملی](https://javad-chaharlang.github.io/quantum-signal-lab/fa/interactive/) |
| Benchmark Center | Aer workshop results for address coverage and reconstruction error | [Compare](https://javad-chaharlang.github.io/quantum-signal-lab/research/center/) | [مرکز ارزیابی](https://javad-chaharlang.github.io/quantum-signal-lab/fa/research/center/) |

The **v0.6.0 scientific release** provides installable Python software, circuit files and validation artifacts. Six executed teaching notebooks and two workshop notebooks accompany the learning material. Browser experiments use analytic models, and the Benchmark Center reports the Aer simulation runs. [Scientific release](https://github.com/javad-chaharlang/quantum-signal-lab/releases/tag/v0.6.0)

### Research in development

| Research direction | Current development evidence |
|---|---|
| Experimental benchmarking | 36 Aer workshop runs across audio and image protocols |
| Advanced quantum signal processing | Bounded QFT and Haar amplitude-state baselines with independent reference and inverse checks |
| Quantum information hiding | Reference-assisted QRDS/NEQR embedding and watermark decision; 72-run Aer pilot |
| Quantum for AI | Fixed classical and ideal quantum kernel steganalysis pilot on 32 grouped synthetic NEQR cover/stego pairs |
| AI for Quantum | Grouped held-out FRQI measurement-budget selection pilot, using 288 ideal Aer runs |
| Emerging research | [Confidence-certified FRQI reconstruction](https://github.com/javad-chaharlang/quantum-signal-lab/blob/main/docs/research/frqi_certified_readout.md) — a candidate statistical readout protocol with a predeclared evaluation plan |

The roadmap documents these controlled simulator studies, including the assumptions and evaluation limits of each pilot. QRMA-inspired is an independently developed multichannel baseline. The confidence-certified FRQI candidate has a predeclared evaluation plan and requires independent validation, a broader evaluation and a targeted novelty review. [Research roadmap](https://github.com/javad-chaharlang/quantum-signal-lab/blob/main/ROADMAP.md)

## Featured research software — EJRIS

<a href="https://github.com/javad-chaharlang/EJRIS"><img src="assets/ejris-banner.webp" alt="EJRIS — Extensible Research Intelligence System. AI-assisted scholarly workflows." width="100%"></a>

EJRIS is an extensible, local-first research intelligence framework that combines governed agentic AI, scientific evidence management, deterministic document processing and researcher-controlled decision workflows. Its first specialist application, **Scholarly Revision Studio**, supports peer-review manuscript revision, linking reviewer comments to proposed changes, evidence, author decisions, quality checks and response letters.

<div align="center">
<a href="https://github.com/javad-chaharlang/EJRIS"><img src="https://raw.githubusercontent.com/javad-chaharlang/EJRIS/3fab5c99a272c02dda76aefa3bb7d7a32f639ee0/docs/assets/ejris-studio-preview.webp" alt="EJRIS Scholarly Revision Studio dashboard design concept showing the manuscript revision workflow" width="600"></a>

<sub>Scholarly Revision Studio design concept using illustrative project data.</sub>

[![Status: Active Development](https://img.shields.io/badge/status-active_development-087e83?style=flat-square)](https://github.com/javad-chaharlang/EJRIS/pull/1)
[![Local first](https://img.shields.io/badge/design-local_first-334155?style=flat-square)](https://github.com/javad-chaharlang/EJRIS)

[Source repository](https://github.com/javad-chaharlang/EJRIS) · [Development progress](https://github.com/javad-chaharlang/EJRIS/pull/1) · [Architecture](https://github.com/javad-chaharlang/EJRIS/blob/main/docs/EJRIS_ARCHITECTURE_V1.md) · [Test results](https://github.com/javad-chaharlang/EJRIS/actions)

</div>

**Intelligent Research · Evidence-Grounded Decisions · Scientific Integrity**

| Research software focus | Scope |
|---|---|
| AI-assisted scholarly workflows | Comment interpretation, gap analysis and revision planning |
| Manuscript revision and responses | Exact-text approval, versioned document changes and point-by-point reviewer responses |
| Scientific quality and traceability | Local evidence and reference records, document integrity checks and auditable decisions |
| Privacy and human governance | Local workspaces and explicit approval of external AI context |
| Extensible research intelligence | Reusable skills, provider interfaces, domain packs and knowledge management are development goals |

**Active development · v0.6 candidate.** The development pull request tracks stabilization of Scholarly Revision Studio. A verified checkpoint recorded 319 passing tests on each of Python 3.11 and 3.12 and three passing Chromium tests. Representative end-to-end testing and visual acceptance remain release milestones. [Development PR](https://github.com/javad-chaharlang/EJRIS/pull/1) · [Verified checkpoint](https://github.com/javad-chaharlang/EJRIS/actions/runs/48018373791)

## Current roadmap

| Workstream | Next milestone |
|---|---|
| **Quantum Signal Lab · Education** | Extend the hands-on edition chapter by chapter with executable examples, recorded outputs and interactive experiments in both languages. [Curriculum](https://javad-chaharlang.github.io/quantum-signal-lab/fundamentals/) |
| **Quantum Signal Lab · Research** | Independently validate the proposed confidence-certified FRQI readout, then evaluate reconstruction accuracy and measurement cost under a predeclared protocol. [Research roadmap](https://github.com/javad-chaharlang/quantum-signal-lab/blob/main/ROADMAP.md) |
| **EJRIS · Scholarly Revision Studio** | Validate the full workflow on representative synthetic manuscripts, from reviewer-comment intake and author approval through Word export, reviewer-response verification and visual inspection. [Development status](https://github.com/javad-chaharlang/EJRIS/blob/ejris/stabilization-v0.6/docs/EJRIS_EXECUTION_STATUS.md) |

## Research and Development Focus

| Research direction | Scope |
|---|---|
| **Quantum Computing & QML** | Quantum algorithms, feature maps, kernels, variational circuits and hybrid quantum–classical learning. |
| **Quantum Signal Processing** | Audio and image encoding, coherent and transform-based operations, measurement-aware reconstruction and resource analysis. |
| **Quantum Information Security & Cryptography** | Quantum multimedia security, steganography, steganalysis, watermarking and robustness; controlled information-hiding pilots. |
| **Quantum for AI** | Quantum feature spaces, hybrid learning and quantum-assisted optimization; matched classical comparisons and initial quantum-kernel experiments. |
| **AI for Quantum** | Learning-based circuit and representation selection, measurement-budget selection, noise/resource prediction and experiment design; initial FRQI budget-selection pilot. |
| **Agentic AI Development** | Tool integration, persistent workflows, approval gates, auditability and reliable evaluation across scientific and operational applications. |

**Quantum for AI** evaluates quantum methods for machine learning against matched classical baselines. **AI for Quantum** applies classical learning to quantum workflows such as selecting a measurement budget. I evaluate both with controlled experiments and explicit resource reporting.

## Selected Peer-Reviewed Publications

1. Aram Salehi, S., Amir Asghari, S., Naderi, H., Savaria, Y., & **Chaharlang, J.** (2026).  
   [EAINIDS: a leakage-safe hybrid network intrusion detection framework with generative oversampling, latent representation learning, and computational evaluation](https://doi.org/10.1007/s11227-026-08887-7).  
   *The Journal of Supercomputing, 82*(16), 823.

2. Salehi, S. A., Naderi, H., Asghari, S. A., **Chaharlang, J.**, & Savaria, Y. (2026).  
   [Hybrid Quantum–Classical Architectures in Medical Imaging: A Taxonomy-Based Survey of COVID-19 Models](https://doi.org/10.3390/quantum8020054).  
   *Quantum Reports, 8*(2), 54.

3. **Chaharlang, J.**, Mosleh, M., & Rasouli-Heikalabad, S. (2024).  
   [Quantum Reversible Audio Steganalysis Using Quantum Schmidt Decomposition and Quantum Support Vector Machine](https://doi.org/10.1016/j.jisa.2024.103755).  
   *Journal of Information Security and Applications, 82*, 103755.

4. **Chaharlang, J.**, Mosleh, M., & Heikalabad, S. R. (2020).  
   [A Novel Quantum Audio Steganography–Steganalysis Approach Using LSFQ-Based Embedding and QKNN-Based Classifier](https://doi.org/10.1007/s00034-020-01345-6).  
   *Circuits, Systems, and Signal Processing, 39*(8), 3925–3957.

5. **Chaharlang, J.**, Mosleh, M., & Heikalabad, S. R. (2020).  
   [A Novel Quantum Steganography–Steganalysis System for Audio Signals](https://doi.org/10.1007/s11042-020-08694-z).  
   *Multimedia Tools and Applications, 79*(25), 17551–17577.

[Full publication record — Google Scholar](https://scholar.google.com/citations?user=dWVhDjMAAAAJ&hl=en) · [ORCID](https://orcid.org/0000-0001-9558-8414)

## Supporting AI and computational projects

| Project | Domain |
|---|---|
| [Diesel-engine component fault diagnosis](https://github.com/javad-chaharlang/Diagnosis-and-classification-of-diesel-engine-component-defects-with-machine-learning) | Sensor-data classification |
| [SDN intrusion detection](https://github.com/javad-chaharlang/Intrusion-Detection-System-Software-Defined-Networking) | Network security |
| [Influential-node identification](https://github.com/javad-chaharlang/Influential-Nodes-Identification-in-Complex-Networks) | Complex networks |
| [Community detection](https://github.com/javad-chaharlang/community-detection-in-social-networks) | Graph analysis |
| [Metaheuristic/ANN MPPT](https://github.com/javad-chaharlang/Metaheuristic-ANN-algorithms-for-maximum-power-point-tracking-of-the-photovoltaic-system) | Renewable energy and optimization |

## Methods and tools

| Area | Methods and tools |
|---|---|
| Quantum computing | Qiskit, Aer, PennyLane, circuit simulation, transpilation, resource analysis |
| Quantum machine learning | Quantum kernels, feature maps, QSVM, QKNN, VQC, QNN, QCNN, hybrid models |
| Signal processing and security | Quantum audio and imaging, QFT, wavelets, feature extraction, information hiding and steganalysis |
| Classical AI and scientific computing | Python, NumPy, SciPy, scikit-learn, PyTorch, TensorFlow, pandas, MATLAB |
| Agentic systems | Streamlit, Codex CLI, structured workflows, validation, human approval |
| Research engineering | Git, GitHub Actions, Jupyter, LaTeX, experimental design and reproducible reporting |

## Teaching and research practice

My university teaching spans AI, data mining, deep learning, signal processing, programming, computer architecture and advanced computing. I emphasize reproducible experiments, appropriate baselines and practical implementation. In research, I distinguish independently reproduced methods from original contributions, simulator results from hardware validation, and development goals from demonstrated capabilities.

## Collaboration and research opportunities

I welcome international collaborations and research opportunities in **quantum algorithms, quantum machine learning, quantum signal processing, Quantum for AI, AI for Quantum and secure quantum multimedia**. I am also interested in research software and governed agentic AI workflows.

Research Scientist · Quantum Research Engineer · Research Fellow · Postdoctoral Researcher

[Connect on LinkedIn](https://www.linkedin.com/in/javad-chaharlang-ph-d-7b417555/) · [Explore publications](https://scholar.google.com/citations?user=dWVhDjMAAAAJ&hl=en)

---

<sub>Research graphics illustrate concepts. Experimental evidence is available in the linked laboratory releases and notebooks.</sub>
