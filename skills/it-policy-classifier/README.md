# 🛡️ IT Policy & Outline Classifier

The **IT Policy & Outline Classifier** is an AI-powered skill designed to help Policy Analysts and Auditors reorganize legacy IT policy documents (Original Source) into a new, structured format (Target Outline). It automatically evaluates and categorizes content into **[Must]**, **[Should]**, and **[May]** classifications.

This skill is specifically engineered with an **Interactive Workflow** and **Batch Processing** logic, making it ideal for use in **NotebookLM** to handle large documents while ensuring no content is missed (**Zero-Drop Guarantee**).

---

## ✨ Key Features
- **Source-Driven Tracking**: Tracks progress based on the original document structure to ensure 100% content migration.
- **Batch Processing**: Processes 5-10 sections per round to prevent AI hallucination and maintain high classification accuracy.
- **Human-in-the-Loop (HITL)**: Features a dedicated agent to provide reasoning and spot-checks after every batch.
- **NotebookLM Optimized**: Delivers "Phased Output" designed for easy copy-pasting into NotebookLM Notes.

---

## 📂 Directory Structure
To ensure the skill functions correctly, organize your files as follows:

```text
it-policy-classifier/
├── README.md                      # This guide
├── SKILL.md                       # Core workflow and classification logic
├── agents/
│   ├── outline-extractor.md       # Agent for extracting source structure
│   └── hitl-grader.md             # Agent for human-in-the-loop review
├── references/
│   └── progress_schema.md         # Progress tracking standard
└── evals/
    └── evals.json                 # System test cases
```

---

## 🚀 How to Use in NotebookLM

### 1. Prerequisites
Before starting, upload the following as **Sources** in your NotebookLM:
1. **System Files**: `SKILL.md`, `outline-extractor.md`, `hitl-grader.md`, and `progress_schema.md`.
2. **Original Source**: The raw IT policy document (e.g., `legacy_policy.pdf`).
3. **Target Outline**: The desired new structure (e.g., `new_standard_v2.md`).

### 2. Initialization
Type the following prompt in the chat:
> *"I have uploaded the Original Source, Target Outline, and all skill system files. Please begin the process as defined in SKILL.md."*

### 3. Interactive Workflow
The system will guide you through several phases. It will **STOP & WAIT** for your input at critical steps:
- **Phase 2 (Mapping):** The AI extracts the source structure. Copy the output and save it as a Note named `source-outline.md`.
- **Phase 3 (Tracking):** The AI generates a tracking file. Copy the output and save it as a Note named `progress.md`.
- **Phase 4 (Execution):** Type *"Start Batch 1"* to begin the actual classification.

### 4. Handling Output
At the end of each batch, the AI provides a 3-part response separated by horizontal lines (`---`):
- **Part 1: Policy Content** -> 📝 Copy this to your new Policy Note.
- **Part 2: Updated Progress** -> 🔄 Copy this and overwrite your existing `progress.md` Note.
- **Part 3: HITL Review** -> 🔍 Review the AI's reasoning and type *"Proceed with next batch"* if satisfied.

---

## 🏷️ Classification Taxonomy
The skill follows standard compliance definitions:
* **[Must]**: Mandatory requirements (Shall, Must, Required). Non-negotiable or legally binding.
* **[Should]**: Best practices (Should, Recommended). Expected unless there is a valid reason not to.
* **[May]**: Optional guidelines (May, Optional). Provided for efficiency or convenience.

---

## ⚙️ Customization
To adjust the number of sections processed per batch:
1. Open `SKILL.md`.
2. Locate **Phase 4: Batch Execution**.
3. Edit the line: `Batch Size: Process only 5-10 sections per batch`.

--- 
*Created by Skill Creator | Streamlining Compliance and Audit Workflows.*

---