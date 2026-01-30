# 🎓 Academic Agent Suite

> **Structured Intelligence for Rigorous Research.**
> A modular agent orchestration system that turns generic LLM interactions into a disciplined academic workflow.

![Version](https://img.shields.io/badge/version-1.0.0-blue)

---

## 📋 Table of Contents

- [Why Academic Agent Suite?](#-why-academic-agent-suite)
- [Target Audience (Who is this for?)](#-who-is-this-for)
- [System Architecture](#-system-architecture)
- [Agent & Tag Matrix](#-agent--tag-matrix)
- [Usage Guide](#-usage-guide)
  - [Mode 1: Natural Language Routing](#mode-1-natural-language-routing-the-virtual-mentor)
  - [Mode 2: Power Tags (The Command Line)](#mode-2-power-tags-the-command-line)
  - [Tag Reference Library](#-tag-reference-library-full-list)
- [Quick Start](#-quick-start)
- [Configuration](#-configuration-for-developers)
- [Troubleshooting](#-troubleshooting)
- [Acknowledgments](#-acknowledgments)
---

## 🎯 Who is this for? (Is this suite for me?)

**Academic Agent Suite** is not a general-purpose chatbot. It is a specialized workflow engine. Check if you fit one of these profiles:

### 1. The "Stuck" Graduate Student 
* **The Struggle:** You have a vague phenomenon you want to study (e.g., "Why do people hate algorithms?"), but you struggle to formalize it into a theoretical framework with Independent and Dependent Variables.
* **The Goal:** You need to turn a loose idea into a defendable thesis proposal.
* **Why this fits:** The **[01 Dialectical Architect]** acts as your mentor, forcing you to define Mediators (Mechanisms) and Moderators (Boundary Conditions) before you write a single word.

### 2. The Empirical Researcher 
* **The Struggle:** You know *what* to study, but designing a rigorous experiment or writing Python code for data analysis (LDA, Regressions) is time-consuming and error-prone.
* **The Goal:** You need reproducible code and a "bulletproof" study design that avoids common pitfalls like Common Method Bias.
* **Why this fits:** Use the `method/` and `code/` tags. The **[06 Prompt Engineer]** will generate precise experimental protocols and executable Python scripts tailored for social science data.

### 3. The Pre-Submission Scholar 
* **The Struggle:** You have a finished draft, but you are terrified of "Reviewer #2." You are too close to your own work to see the logical holes or endogeneity threats.
* **The Goal:** You want a harsh, adversarial critique *before* you submit to a journal.
* **Why this fits:** The **[05 Gatekeeper]** simulates a critical peer reviewer. It doesn't just compliment you; it attacks your validity claims, giving you a chance to fix them first.

---


## 🚀 Why Academic Agent Suite?

Generic Language Models are prone to "hallucinations" and often favor fluent prose over logical rigor. In academic research, a convincing argument is useless if the underlying methodology is flawed.

**Academic Agent Suite** solves this by breaking the "Lone Wolf" LLM paradigm. Based on the `academic_director` configuration, we deploy a **Team of Specialists** managed by a central Orchestrator. The agent generating the idea is not the same one validating it—ensuring adversarial rigor.

---

## ✅ Best For

* **Graduate Researchers** needing structure for loosely defined ideas.
* **Interdisciplinary Scholars** bridging theory and empirical validation.
* **Pre-Submission Review** to stress-test logical consistency.
* **Workflow Automation** for precise prompt engineering via tags.
* Specifically, this skill is more suitable for people engaged in social science research.

---

## 🏗 System Architecture

The system logic is defined in `config.yaml`. The **00_academic_classification** acts as the main entry point and routes tasks to **6 specialized tools** based on user input.

```text
User Input -> [00_academic_classification]
                    |
                    +--- (Tag Match: */) ---> [06_Prompt_Engineer]
                    |
                    +--- (Intent: Theory) --> [01_Dialectical_Architect]
                    |
                    +--- (Intent: Review) --> [02_Synoptic_Cartographer]
                    |
                    +--- (Intent: Method) --> [03_Methodological_Strategist]
                    |
                    +--- (Intent: Write) ---> [04_Academic_Artisan]
                    |
                    +--- (Intent: Critique)-> [05_Gatekeeper]

```

---

## 📊 Agent & Tag Matrix

The core routing logic (`academic_director`) determines whether to use **Semantic Routing** or **Tag-Based Optimization**.

| Agent Tool Name | Skill Path | Trigger / Logic | Function |
| --- | --- | --- | --- |
| **optimize_prompt** | `../06_prompt_engineer` | **Tags ending in `/**` | **Precision Mode**. Bypasses chat to optimize prompts for Code, Viz, or Stats. |
| **consult_architect** | `../01_dialectical_architect` | *Semantic: Theory* | **Mechanism Mining**. Builds Macro-Micro links, derives Hypotheses. |
| **consult_cartographer** | `../02_synoptic_cartographer` | *Semantic: Review* | **Synthesis**. Maps "Schools of Thought" and identifies gaps. |
| **consult_strategist** | `../03_methodological_strategist` | *Semantic: Method* | **Design**. Operationalizes variables into scales/experiments. |
| **consult_artisan** | `../04_academic_artisan` | *Semantic: Writing* | **Refining**. Elevates tone, removes colloquialisms, ensures APA style. |
| **consult_gatekeeper** | `../05_gatekeeper` | *Semantic: Critique* | **Red Teaming**. Simulates "Reviewer #2" to attack Validity. |

---

## 🚀 Usage Guide

### Mode 1: Natural Language Routing

*Logic: The `academic_director` analyzes the semantic intent of your query to select tools 01-05.*

> **User Input:** "I want to come up with a theoretical model for why remote work causes burnout."
> **System Action:**
> * *Intent:* Theory & Hypothesis.
> * *Tool Call:* `consult_architect`.
> * *Output:* Constructs a model with "Boundary Blurring" as a mediator.
> 
> 

### 🎶🎶Mode 1: Natural Language Routing (The Virtual Mentor)

**"Just talk to it. The system figures out the rest."**

In this mode, you do not need to memorize any tags or commands. You simply describe your research problem, current struggle, or goal in plain English (or Chinese). The **Director (00)** analyzes the *semantic intent* of your request and silently transfers you to the most qualified specialist.

#### 🧠 How It Works (The Routing Logic)

When you send a message, the Director performs a real-time assessment:

1.  **Intent Analysis:** "Is the user trying to *build* a theory, *design* a study, or *fix* their writing?"
2.  **Specialist Mapping:** Matches your intent to one of the 5 personas (Architect, Cartographer, Strategist, Artisan, Gatekeeper).
3.  **Context Handoff:** Passes your query to that specialist, who then responds using their specific academic protocols.

#### 🗣️ Usage Scenario: From Vague Idea to Concrete Model

*Imagine you are stuck at the very beginning of a project.*

**User Input:**
> "I'm interested in how remote work impacts employee burnout, but I don't really have a solid theory yet. It feels like it's about the lack of boundaries."

**System Action (Behind the Scenes):**
* **Director:** Detects keywords: "theory," "impact," "don't have a solid theory."
* **Decision:** Routes to **01 Dialectical Architect**.

**System Response (The Architect):**
> "I understand you are exploring the relationship between **Remote Work** (IV) and **Burnout** (DV).
>
> To build a rigorous model, we need to formalize your intuition about 'lack of boundaries.'
>
> Here is a proposed theoretical framework:
> * **Theoretical Lens:** **Boundary Theory** (Nippert-Eng) and **Conservation of Resources Theory** (Hobfoll).
> * **Mediator (The Mechanism):** **Psychological Detachment**. (Logic: Remote work reduces the physical ability to detach, leading to resource depletion).
> * **Moderator (The Condition):** **Permeability Preference**. (Logic: This effect might be stronger for employees who prefer strict segmentation between work and life).
>
> Would you like to formulate Hypotheses based on this model?"

#### ✅ When to use Mode 1?
* **Brainstorming:** When you have a general direction but no specific plan.
* **Exploration:** When you don't know which method is best (e.g., "Should I do a survey or an experiment?").
* **Workflow Progression:** When you want to move naturally from one step to the next (e.g., "Okay, that model looks good. Now how do I test it?").

### 🎶🎶Mode 2: Power Tags (The Command Line)
*Logic: The `academic_director` detects a specific tag pattern at the START of your input.*

To use this mode, **start your message** with a tag that ends in a slash (`/`).

**Correct Syntax:** `[Tag]/ [Your Request]`
* ✅ `method/ Design a study...`
* ❌ `method Design a study...` (Missing slash)
* ❌ `Design a study method/` (Wrong position)

## ⚡ The Logic Behind Tags (Prompt Optimization)

You might wonder: *What exactly does adding a `/` do?*

The tags are not magic; they are **Prompt Optimization Triggers**. They function as a translation layer between your raw intent and the AI's execution.

When you use a tag, the system intercepts your message and wraps it in a **High-Context "Super-Prompt"** before sending it to the model. This ensures that even a 5-word command yields a result that adheres to strict academic standards.

### 🔍 Under the Hood: A Comparison

Here is what happens when you type a command versus what the AI actually receives.

#### Scenario: Computational Analysis

| Component | Content |
| :--- | :--- |
| **Your Input** | `code/ Python script for LDA topic modeling` |
| **System Action** | 🛑 **STOP.** Detects `code/` tag. <br> 🔄 **REWRITE.** Injecting "Computational Social Scientist" persona. |
| **Actual Prompt Sent to AI** | *"You are an expert in Computational Social Science. Write a Python script for Latent Dirichlet Allocation (LDA). <br> Requirements: <br> 1. Use `gensim` and `nltk`. <br> 2. Include preprocessing steps (stop-word removal, lemmatization). <br> 3. Add comments explaining how the algorithm relates to social science theory construction. <br> 4. Do not use placeholder data; generate a dummy dataset."* |

---
### 🏷️ Tag Reference Library (Full List)

The **Prompt Engineer (Skill 06)** supports 12 distinct optimization protocols. Using these tags ensures the model adopts the specific mindset required for that task.

| Tag | Optimization Goal | What it does to your prompt |
| :--- | :--- | :--- |
| **`academic/`** | **Deep Inquiry** | Demands a structured response (Background -> Theory -> Evidence) grounded in foundational and empirical literature. |
| **`theory/`** | **Mechanism Extraction** | Forces the identification of **Mediators** (Why) and **Moderators** (When/Who) to build robust theoretical frameworks. |
| **`abstract/`** | **Literature Mapping** | Organizes papers into "Thematic Clusters" or "Schools of Thought" rather than a simple chronological list. |
| **`new/`** | **SOTA Tracking** | Restricts the knowledge base to the **last 3 years**, prioritizing pre-prints and conference proceedings to find the cutting edge. |
| **`method/`** | **Operationalization** | Converts abstract concepts into concrete **Scales**, **Experimental Stimuli**, or **Behavioral Proxies**. |
| **`code/`** | **Computational Execution** | Generates Python/R scripts with comments explaining the **algorithmic logic** relative to research questions. |
| **`stat/`** | **Statistical Interpretation**| Explains quantitative outputs (Effect Sizes, CIs, P-values) and checks for model **Assumptions**. |
| **`qual/`** | **Qualitative Analysis** | Suggests **Coding Schemes** (Open/Axial/Selective) or Thematic Analysis steps for text/interview data. |
| **`critic/`** | **Adversarial Attack** | Switches persona to **"Reviewer #2"** to aggressively hunt for Endogeneity, Sampling Bias, and Validity threats. |
| **`polish/`** | **Tone Elevation** | Removes colloquialisms, improves flow, and strictly adheres to **Academic Style Guidelines** (e.g., APA). |
| **`reply/`** | **Strategic Rebuttal** | Drafts polite but firm responses to reviewers using the "Sandwich Method" (Thank -> Defend -> Concede/Adjust). |
| **`viz/`** | **Visual Communication** | Generates code for **Mermaid.js** flowcharts or Python plotting (Matplotlib/Seaborn) suitable for publication. |

> **Note:** If you do *not* use a tag (e.g., just typing *"Help me with my theory"*), the system uses **Natural Language Routing** to find the best agent, but it relies on the agent's default persona rather than a hyper-optimized specific instruction.

---

## ⚡ Quick Start

### 1) Clone the repo

```bash
git clone https://github.com/qinlaob-jpg/academic_research_skills.git
cd academic_research_skills
```
2) Install
Copy the academic_research_suite folder into your Agent Platform's skills directory (e.g., for AntiGravity).

3) Verify it works
In your CLI or Agent Chat Interface, run:

User: "Do I have the 01_dialectical_architect skill?" (或者中文: "我是否有01_dialectical_architect这个skill？")

Expected Output: The Academic Director (00) should respond by confirming that it acts as the orchestrator and has access to the Dialectical Architect (01) for theoretical tasks.

---

## ⚙️ Configuration (For Developers)

If you want to customize the "brain" or the "skills" of this system, edit the `00_academic_classification/config.yaml` file.

* **Change the Brain (`model`)**: defaults to `gemini or other models` for maximum reasoning capability. You can change this to other supported models if you prefer faster or cheaper inference.
* **Register New Skills (`tools`)**: If you write a new Agent (e.g., a "Data Visualizer"), you must add it to the `tools` list here. Otherwise, the Director will not know this agent exists and cannot assign tasks to it.

```yaml
# Example: Registering the Prompt Engineer in config.yaml
tools:
  - name: "optimize_prompt"
    skill_path: "../06_prompt_engineer"
    description: "Triggered ONLY by tags ending in /"

```

---

## 🔧 Troubleshooting

If the system isn't behaving as expected, check these common issues:

### 1. Tag Not Triggering?

* **Symptom:** You typed `method: design an experiment`, but the system just chatted with you instead of running the specialized protocol.
* **Cause:** Incorrect symbol usage.
* **Fix:** You **MUST** use a **Forward Slash (`/`)** at the end of the tag.
* ❌ `method: ...` (Wrong: used a colon)
* ❌ `method ...` (Wrong: forgot the symbol)
* ✅ `method/ ...` (Correct)



### 2. Wrong Agent Selected?

* **Symptom:** You wanted "Research Design," but the Director sent you to the "Theorist" (who gave you abstract concepts instead of concrete steps).
* **Cause:** Your natural language request was too vague.
* **Fix:** Add specific **academic keywords** to your request.
* *Vague:* "Help me with this study."
* *Clear:* "Please **design** an **experiment** and define the **measures**." (This triggers the Methodologist).

🙌 Acknowledgments
Special thanks to Gemini 3 Pro. Acting as both a co-pilot and an adversary, its advanced reasoning capabilities were instrumental in architectural design, code generation, and the refinement of these agent personas.

🤫🤫🤫🍳🐔🫚🤫🤫🤫
I’m that piece of old ginger in the dry pot chicken—looks like a godsend, but hides a volcano of heat. You’ll never see me coming, because I’m cloaked in oil from the very start. I’m the hunter in the shadows; you’re the caged beast. If you think you’re guarded, I’ll show you what real cunning and venom taste like. The moment you pick me up with your chopsticks—the hunter becomes the hunted. Just like that, your culinary surprise is served.
```
