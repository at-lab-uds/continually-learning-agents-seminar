# Continually Learning Agents — Saarland University

**Instructor:** [Marius Mosbach](https://mariusmosbach.com/)

**Seminar:** This seminar explores recent work on continual learning for large language models and agents, alongside foundational work on learning and memory.

---

## Course Information

| | |
|---|---|
| Semester | Winter Semester 2026/27 |
| Format | Seminar |
| Instructor | Marius Mosbach |
| Time | Wednesday, 12:15–13:45 |
| Location | Seminarraum 1.12, Building C7.2 |
| Credits | 4 CP or 7 CP |
| Links | [CMS](https://cms.sic.saarland/cla/), [LSF](https://www.lsf.uni-saarland.de/qisserver/rds?state=verpublish&status=init&vmfile=no&publishid=166416&moduleCall=webInfo&publishConfFile=webInfo&publishSubDir=veranstaltung) |

### Prerequisites

The seminar is intended for Master's students and advanced Bachelor's students. A background in machine learning or natural language processing is mandatory. Students should be willing to learn about unfamiliar methods and topics while preparing their presentation.

Students are expected to make a serious effort to understand their assigned paper, including its main claims and conclusions. It is acceptable if technical details outside a student's background remain unclear. This will not affect the presentation grade as long as the student is transparent about what they do not understand. Open questions and points of confusion are useful starting points for class discussion.

When choosing papers, students should consider both their current background and their interest in learning more about the topic.

### Format

Each student gives one presentation during the semester. All students must read the assigned papers before each session.

---

## Evaluation

***Important: Study programs may differ in which version of the seminar students can take. Please check with your study program coordinator if in doubt.***

For students taking the seminar for 4 CP:

```text
Presentation: 70%
Participation in class: 30%
```

For students taking the seminar for 7 CP:

```text
Presentation: 45%
Participation in class: 15%
Final paper: 40%
```

The final paper for the 7 CP version reports on a small independent project related to the seminar. Further details will be discussed in class.

***Important: You must be registered on LSF for the correct version of the seminar in order to receive credit.***

### Presentations

Each student gives a **30-minute presentation followed by 10 minutes of discussion**. This timing applies to every presentation, including sessions with only one paper. Sessions contain at most two presentations. Students must prepare their own slides; AI-generated slides are not accepted.

Use the 30 minutes to cover the following:

1. **Overview (about 5 minutes):** Introduce the problem, motivation, and main findings. Focus on the big picture rather than listing every result.
2. **Examine a central claim (about 20 minutes):** Explain the method, key assumptions, and experimental setup needed to assess the claim. Introduce relevant background and use a representative selection of results. For position or review papers, examine the central argument and draw on cited research to evaluate its support.
3. **Your assessment (about 5 minutes):** Discuss strengths, limitations, and where you agree or disagree with the authors. End with questions to guide the discussion.

Prepare for the **10-minute discussion** by identifying points worth debating and questions the audience may have. Keep the presentation within 30 minutes so that the discussion has its own time. Use examples and select material carefully rather than speaking faster to fit more content.

Generating and moderating class discussion is a key part of the presentation. Think about what will interest your audience, engage them actively, and create ample opportunities for discussion throughout your presentation. When attending other students' talks, participate actively in return.

### AI policy

⚠️ Students must create their own presentation slides. AI-generated slides are not accepted.

Further information about the use of AI tools in this seminar will be added later.

---

## Registration

To apply for the seminar, complete both steps:

1. Send an email to [Marius Mosbach](mailto:marius.mosbach@uni-saarland.de) with your three preferred papers from the list below and a brief explanation of why you would like to take the seminar and how your background has prepared you for it. You may also suggest another relevant paper. Use **[Continually Learning Agents]** in the subject line.
2. Register for the seminar in the [Course Management System](https://cms.sic.saarland/cla/).

---

## Preliminary Schedule

Initial assignments are listed below and remain preliminary. In sessions with two papers, presenters are listed in the same order as their papers.

| # | Date | Topic | Papers | Presenters |
|---:|---|---|---|---|
| 1 | 14 Oct 2026 | Kick-off meeting: introduction and course logistics ([slides](slides/kick-off.pdf)) | — | — |
| 2 | 21 Oct 2026 | No class | — | — |
| 3 | 28 Oct 2026 | Catastrophic forgetting ([slides](slides/Lecture01_Overcoming%20catastrophic%20forgetting.pdf)) | [Overcoming catastrophic forgetting in neural networks](https://doi.org/10.1073/pnas.1611835114) | Marius Mosbach |
| 4 | 04 Nov 2026 | Retention and adaptation ([slides](slides/Lecture_2_To%20Retain%20or%20to%20Adapt_%20Generalizing%20Continual%20Learning%20-%20presentation%204_11_26.pdf)) | [To Retain or to Adapt? Generalizing Continual Learning](https://arxiv.org/abs/2607.05609) | Jaleel Ahmed Radhu Khwaja |
| 5 | 11 Nov 2026 | Maintaining plasticity ([slides](slides/Loss%20of%20Plasticity%20in%20Continual%20Deep%20Learning_compressed.pdf)) | [Loss of plasticity in deep continual learning](https://doi.org/10.1038/s41586-024-07711-7) | Nazanin Zarei Rad |
| 6 | 18 Nov 2026 | Learning representations for adaptation ([slides](slides/Lecture04_Meta_Learning_Representations.pdf)) | [Meta-Learning Representations for Continual Learning](https://arxiv.org/abs/1905.12588) | Liliia Maiorova |
| 7 | 25 Nov 2026 | Continual adaptation in LLMs ([slides](slides/Lecture05_Learning_Fast_and_Slow.pdf)) ([slides](slides/Self_Distillation_Hussein.pdf))| [Learning, Fast and Slow: Towards LLMs That Adapt Continually](https://arxiv.org/abs/2605.12484) <br>[Self-Distillation Enables Continual Learning](https://arxiv.org/abs/2601.19897) | Zhanyu Chen<br>Paulina Emily Hussein |
| 8 | 02 Dec 2026 | Learning from self-generated supervision | [Teaching Models to Teach Themselves: Reasoning at the Edge of Learnability](https://arxiv.org/abs/2601.18778) | Shadmehr Salehi |
| 9 | 09 Dec 2026 | Modular memory for continual learning agents ([slides](slides/position_modular_memory_dorovatas_etal_2026_presented_by_nathanael_möcking.sent.pdf)) | [Position: Modular Memory is the Key to Continual Learning Agents](https://arxiv.org/abs/2603.01761) | Nathanael Möcking |
| 10 | 16 Dec 2026 | Efficient context memory ([slides](slides/Week10AttentionMatching.pdf)) ([video](https://drive.google.com/drive/folders/1vTnrgImogrtPKLeCUXkq8nZrEmLxejnJ?usp=sharing))| [Fast KV Compaction via Attention Matching](https://arxiv.org/abs/2602.16284) | Haejin Cho |
| 11 | 06 Jan 2027 | Evolving agent contexts | [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618) | Fabian Waller |
| 12 | 13 Jan 2027 | Adaptation beyond model parameters | [Harness Continual Learning: Continual Adaptation Beyond Model Parameters](https://arxiv.org/abs/2608.19013) | Bardia Mohammadi |
| 13 | 20 Jan 2027 | Lifelong skill acquisition and evaluation | [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291)<br>[SkillFlow: Benchmarking Lifelong Skill Discovery and Evolution for Autonomous Agents](https://arxiv.org/abs/2604.17308) | Fatemeh Mana Ahmadi<br>Malaika Joan Schmit |
| 14 | 27 Jan 2027 | Long-horizon retention | [Continual Learning Mechanisms Compose for Long-Horizon Memorization](https://arxiv.org/abs/2609.06986) | Esha Afzal |
| 15 | 03 Feb 2027 | Evaluating continual learning and calibration | [Continual Learning Bench: Evaluating Frontier AI Systems in Real-World Stateful Environments](https://arxiv.org/abs/2606.05661)<br>[Evaluating Persistent Calibration under Evolving Model Knowledge](https://arxiv.org/abs/2609.38797) | Yonghua Huang<br>Samuel BK |

---

## Preliminary List of Papers

The readings below form a pool of presentation choices.

### 2026

- **Asawa et al., [Continual Learning Bench: Evaluating Frontier AI Systems in Real-World Stateful Environments](https://arxiv.org/abs/2606.05661)** — *arXiv preprint*
- **Chakraborty et al., [Pedagogical RL: Teaching Models to Teach Themselves from Privileged Information](https://noahziems.com/pedagogical-rl)** — *Research blog post*
- **Dery et al., [SkillSmith: Learning to Compose Parametric Skills and Textual Knowledge](https://arxiv.org/abs/2607.27497)** — *arXiv preprint*
- **Dorovatas et al., [Position: Modular Memory is the Key to Continual Learning Agents](https://arxiv.org/abs/2603.01761)** — *ICML 2026 Position Track Spotlight*
- **Kang et al., [Harness Continual Learning: Continual Adaptation Beyond Model Parameters](https://arxiv.org/abs/2608.19013)** — *arXiv preprint*
- **Lanzillotta et al., [To Retain or to Adapt? Generalizing Continual Learning](https://arxiv.org/abs/2607.05609)** — *arXiv preprint*
- **Li et al., [Machine Studying](https://jacobxli.com/blog/2026/machine-studying/)** — *Blog post*
- **Liu et al., [Test-Time Training with KV Binding Is Secretly Linear Attention](https://arxiv.org/abs/2602.21204)** — *ICML 2026*
- **Pari et al., [Dynamic Compression in Recurrent Networks](https://arxiv.org/abs/2608.17896)** — *arXiv preprint*
- **Patil et al., [Loss Smoothing for Stable Adaptation Under Distribution Shift](https://arxiv.org/abs/2607.00634)** — *arXiv preprint*
- **Shenfeld et al., [Self-Distillation Enables Continual Learning](https://arxiv.org/abs/2601.19897)** — *arXiv preprint*
- **Singh et al., [Agent Plasticity: Measuring Self-Improvement Through Experience](https://arxiv.org/abs/2610.08902)** — *arXiv preprint*
- **Sundaram et al., [Teaching Models to Teach Themselves: Reasoning at the Edge of Learnability](https://arxiv.org/abs/2601.18778)** — *ICML 2026*
- **Tiwari et al., [Learning, Fast and Slow: Towards LLMs That Adapt Continually](https://arxiv.org/abs/2605.12484)** — *arXiv preprint*
- **Wang et al., [Evaluating Persistent Calibration under Evolving Model Knowledge](https://arxiv.org/abs/2609.38797)** — *arXiv preprint*
- **Wu et al., [Off-Policy Merging Beats On-Policy Self-Distillation for Continual Learning](https://arxiv.org/abs/2610.05872)** — *arXiv preprint*
- **Zhang et al., [Continual Learning Mechanisms Compose for Long-Horizon Memorization](https://arxiv.org/abs/2609.06986)** — *arXiv preprint*
- **Zhang et al., [SkillFlow: Benchmarking Lifelong Skill Discovery and Evolution for Autonomous Agents](https://arxiv.org/abs/2604.17308)** — *arXiv preprint*
- **Zweiger et al., [Fast KV Compaction via Attention Matching](https://arxiv.org/abs/2602.16284)** — *arXiv preprint*

### 2025

- **Letta, [Continual Learning in Token Space](https://www.letta.com/blog/continual-learning/)** — *Blog post*
- **Tandon et al., [End-to-End Test-Time Training for Long Context](https://arxiv.org/abs/2512.23675)** — *arXiv preprint*
- **Zhang et al., [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618)** — *ICLR 2026*
- **Zheng et al., [SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills](https://arxiv.org/abs/2504.07079)** — *arXiv preprint*

### 2024

- **Dohare et al., [Loss of plasticity in deep continual learning](https://doi.org/10.1038/s41586-024-07711-7)** — *Nature*

### 2023

- **Wang et al., [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291)** — *arXiv preprint*

### 2019

- **Javed and White, [Meta-Learning Representations for Continual Learning](https://arxiv.org/abs/1905.12588)** — *NeurIPS 2019*
- **van de Ven and Tolias, [Three scenarios for continual learning](https://arxiv.org/abs/1904.07734)** — *arXiv preprint; extended from the NeurIPS Continual Learning Workshop 2018*

### 2017

- **Kirkpatrick et al., [Overcoming catastrophic forgetting in neural networks](https://doi.org/10.1073/pnas.1611835114)** — *Proceedings of the National Academy of Sciences (PNAS)*
- **Lopez-Paz and Ranzato, [Gradient Episodic Memory for Continual Learning](https://arxiv.org/abs/1706.08840)** — *NeurIPS 2017*
- **Shin et al., [Continual Learning with Deep Generative Replay](https://arxiv.org/abs/1705.08690)** — *NeurIPS 2017*

### 1995

- **McClelland, McNaughton, and O'Reilly, [Why There Are Complementary Learning Systems in the Hippocampus and Neocortex](https://web.stanford.edu/~jlmcc/papers/McCMcNaughtonOReilly95.pdf)** — *Psychological Review*

---

## Repository

Seminar materials will be added to this repository throughout the semester.

```bash
git clone https://github.com/at-lab-uds/continually-learning-agents-seminar.git
cd continually-learning-agents-seminar
```

---

## Contact

For questions about the seminar, contact [Marius Mosbach](mailto:marius.mosbach@uni-saarland.de).
