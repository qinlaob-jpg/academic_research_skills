
# 🎓 Academic Agent Suite

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Platform](https://img.shields.io/badge/Agent-Orchestration-blue)
![Version](https://img.shields.io/badge/version-1.0.0-purple)

> **The "Virtual Principal Investigator" for rigorous researchers.**
> An open-source, multi-agent orchestration framework designed to enforce logic, validity, and critical thinking throughout the academic research lifecycle.

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [The Agent Team](#-the-agent-team)
- [🚀 Usage Guide (Important)](#-usage-guide)
  - [Mode 1: Natural Language Routing](#mode-1-natural-language-routing)
  - [Mode 2: Tag-Based Power Tools](#mode-2-tag-based-power-tools)
- [Installation](#-installation)
- [Contributing](#-contributing)
- [License](#-license)

---

## 📖 Overview

**Academic Agent Suite** solves the problem of "hallucinations" and "shallow reasoning" in generic LLMs. Instead of a single chatbot, this system deploys a **Team of Specialists** managed by a central **Orchestrator (The Director)**.

Whether you are conceptualizing a theoretical framework, designing a complex experiment, or preparing a manuscript for top-tier peer review, this suite ensures that every output adheres to strict academic standards (e.g., falsifiability, construct validity, ecological validity).

---

## 🌟 Key Features

* **🧠 Intelligent Intent Routing:** A regex-enhanced orchestrator that automatically detects your research phase and dispatches the task to the most suitable specialist (e.g., Theory Architect vs. Methodologist).
* **⚡ Dual-Mode Interaction:** Supports both **Natural Language** (for general guidance) and **Tag-Based Commands** (for precise prompt engineering).
* **🛡️ Adversarial Logic ("Red Teaming"):** Built-in protocols where agents self-correct hypotheses and simulate harsh peer reviews (The "Reviewer #2" persona) to find flaws before you submit.
* **🔬 Domain-Agnostic Rigor:** Applicable to any field requiring empirical evidence and theoretical consistency, from Social Sciences to Natural Sciences.
* **🧩 Modular Architecture:** Each agent is a standalone module, making the system easy to extend or customize.

---

## 📂 System Architecture

The project is structured into modular skill directories, managed by a central router (00).

```text
/academic_research_suite/
├── 00_academic_classification/    # [CORE] The Router / Principal Investigator
├── 01_dialectical_architect/      # [Theory] Generates robust frameworks & hypotheses
├── 02_synoptic_cartographer/      # [Review] Synthesizes literature & identifies gaps
├── 03_methodological_strategist/  # [Methods] Designs experiments & data pipelines
├── 04_academic_artisan/           # [Writing] Polishes tone & ensures precision
├── 05_gatekeeper/                 # [Critique] Simulates adversarial peer review
└── 06_prompt_engineer/            # [Tool] Optimizes prompts via tags

```

---

## 🤖 The Agent Team

| Agent | Role | Capability |
| --- | --- | --- |
| **00 Director** | **Orchestrator** | Analyzes intent and routes tasks. The only agent you talk to. |
| **01 Architect** | **Theorist** | Builds "Macro-Micro" links, defines mechanisms (Mediators), and boundary conditions (Moderators). |
| **02 Cartographer** | **Reviewer** | Maps "Schools of Thought" and spots structural research gaps. |
| **03 Strategist** | **Engineer** | Operationalizes abstract concepts into concrete metrics and experimental designs. |
| **04 Artisan** | **Editor** | Refines drafts for flow, objectivity, and academic standard (e.g., APA style). |
| **05 Gatekeeper** | **Critic** | Finds "fatal flaws" (Endogeneity, Sampling Bias) and challenges the "So What?" |
| **06 Engineer** | **Optimizer** | Rewrites raw inputs into high-context super-prompts based on specific tags. |

---

## 🚀 Usage Guide

You interact **exclusively** with the **Academic Classification Skill (00)**. It handles the rest.

### Mode 1: Natural Language Routing

*Best for: General inquiries, brainstorming, and workflow progression.*

Simply describe what you want to do. The Director will analyze your intent and activate the correct specialist.

> **User:** "I have a vague idea that [X] might cause [Y], but I need a theoretical explanation."
> **System:** *Detects 'Theory Construction' -> Routes to [01 Dialectical Architect]*
> **Output:** Generates a conceptual model with IV, DV, and Hypotheses.

> **User:** "I've designed this study. Can you roast it and tell me why it might get rejected?"
> **System:** *Detects 'Critique' -> Routes to [05 Gatekeeper]*
> **Output:** Delivers a harsh "Reviewer #2" report highlighting validity threats.

### Mode 2: Tag-Based Power Tools

*Best for: Precise control, code generation, and prompt optimization.*

Use specific **Tags** ending in `/` at the start of your message to bypass semantic routing and trigger the **Prompt Engineer (06)** directly.

| Tag | Function | Example Input |
| --- | --- | --- |
| `academic/` | **Deep Inquiry**<br>

<br>Demands structured, cited, foundational responses. | `academic/ impact of remote work on productivity` |
| `theory/` | **Mechanism Extraction**<br>

<br>Focuses on mediators and moderators. | `theory/ why does gamification increase engagement?` |
| `method/` | **Study Design**<br>

<br>Focuses on operationalization and validity. | `method/ design a 2x2 experiment for ad effectiveness` |
| `code/` | **Computational Scripts**<br>

<br>Generates Python/R code for analysis. | `code/ python script for sentiment analysis using BERT` |
| `stat/` | **Statistical Help**<br>

<br>Explains effect sizes, p-values, assumptions. | `stat/ how to interpret interaction effects in regression` |
| `viz/` | **Visualization**<br>

<br>Generates code for charts/diagrams. | `viz/ draw a mermaid.js flowchart for my procedure` |
| `critic/` | **Red Teaming**<br>

<br>Adversarial review of a specific text. | `critic/ check this abstract for logical fallacies` |
| `polish/` | **Refining**<br>

<br>Rewrites text to top-tier journal standards. | `polish/ rewrite this paragraph to be more objective` |
| `reply/` | **Rebuttal**<br>

<br>Drafts polite responses to reviewers. | `reply/ reviewer says my sample size is too small` |

**Example of Tag Usage:**

> **User Input:** `viz/ draw a path model for X -> M -> Y`
> **System Action:** The Director sees `viz/`, invokes the **Prompt Engineer**, which rewrites your request into a detailed instruction for generating Mermaid.js code, ensuring academic aesthetics.

---

## 🔧 Installation

1. **Clone the Repository:**
```bash
git clone [https://github.com/yourusername/academic-agent-suite.git](https://github.com/yourusername/academic-agent-suite.git)

```


2. **Deploy to Your Platform:**
* Copy the `academic_research_suite` folder to your Agent/LLM framework's skill directory.
* Ensure the `config.yaml` files in each folder match your environment's path structure.


3. **Configuration:**
* This suite is designed for large context window models (e.g., Gemini 1.5 Pro, GPT-4).
* No external Python dependencies are required *within* the prompts, but the `code/` tag outputs Python code for you to run locally.



---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/NewAgent`)
3. Commit your Changes (`git commit -m 'Add a Data Visualization Agent'`)
4. Push to the Branch (`git push origin feature/NewAgent`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<p align="center">
<i>Built for the pursuit of knowledge.</i>
</p>

```

```
