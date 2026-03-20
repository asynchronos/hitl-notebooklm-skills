# 🧠 Applying Skills to NotebookLM

The fundamental principle of applying an AI Skill from this system to **NotebookLM** is transforming **"Instructions"** into **"Sources."** This creates a system that follows a Standard Operating Procedure (SOP) with military-grade precision.

### 💡 The Core Principle: "System-as-a-Source"

In NotebookLM, the AI treats uploaded Sources as the "ground truth." Instead of feeding long, complex instructions into the chat window (where they might be truncated or forgotten), we **embed the logic** directly into the source material:

1.  **Skill as the Command Center (SKILL.md):** This acts as the "Brain" or the master manual that the AI must consult before every single response.
2.  **Agents as Specialists (agents/):** These are "Dedicated Personnel" that the AI calls upon only when reaching specific phases of the workflow.
3.  **Progress as Persistent Memory (progress.md):** Since AI is naturally "stateless" (it forgets past interactions once the context window shifts), we use a **NotebookLM Note** as a manual memory bank to track what has been done.

---

### 🛠️ Step-by-Step Implementation

1.  **Inject Knowledge:** Upload your system files (`SKILL.md`, `agents/`, `references/`) as Sources.
2.  **Establish State:** Create a new Note within the Notebook and name it as required by the skill (e.g., `progress.md`). This becomes your editable memory unit.
3.  **Trigger the Workflow:** Wake up the skill with a targeted prompt:
    > *"Referencing SKILL.md, please begin the analysis process for the original source in Batch 1."*
4.  **The Feedback Loop:** Once the AI finishes a batch, copy the "Updated Progress" section from the chat and paste it over your old `progress.md` Note. This instantly updates the AI’s "memory" for the next round.

---

### 🚀 Why This Strategy Wins

* **Context Control:** By offloading instructions to files, the AI doesn't get "overwhelmed" by long prompts, leaving more room for it to focus on your large documents.
* **Zero-Drop Guarantee:** The combination of a Progress Note and Batch Processing allows you to manage projects that take days or weeks without losing a single line of data.
* **Human-in-the-Loop:** The system is hard-coded to **"STOP & WAIT."** This ensures you remain the ultimate authority (The Reviewer), checking the AI's work before it proceeds.

---
