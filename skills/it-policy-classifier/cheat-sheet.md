# Cheat Sheet

This "Cheat Sheet" is designed to act as the remote control for your **IT Policy & Outline Classifier** within NotebookLM. These prompts are engineered to ensure the AI treats your uploaded files as the "operating system" and the Notes as the "active memory."

---

## 🚀 Phase 1: The Initial Launch
Use this prompt as your very first message after uploading all the system files, your Original Source, and your Target Outline.

> **Prompt:**
> "I have uploaded the system architecture (SKILL.md, agents/, and references/) along with my Original Source and Target Outline. Please initialize the **'it-policy-classifier'** skill by performing the **Phase 1: Pre-flight Check**. Do not proceed to classification until all prerequisites are confirmed."

---

## 🗺️ Phase 2 & 3: Setting Up the "Map"
Once the AI gives you the outline or the progress checklist, use these to move through the setup phases.

**To trigger Phase 2 (Outline Extraction):**
> "Prerequisites confirmed. Please execute **Phase 2** to extract the source outline. I am ready to save the output as `source-outline.md`."

**To move to Phase 3 (Progress Init) after saving the Note:**
> "I have created the `source-outline.md` Note and selected it as a source. Please proceed to **Phase 3** to initialize the `progress.md` file."

---

## ⚙️ Phase 4 & 5: The Batch Loop
This is the "Engine Room" of the skill. You will repeat these prompts for every 5-10 sections of your document.

**To start a new Batch:**
> "I have updated the `progress.md` Note and selected it as a source. Please **Start Batch [Number]**. Follow the Phased Output Delivery format (Parts 1, 2, and 3) as defined in SKILL.md."

**If the AI gets "lazy" and tries to do too much at once:**
> "Stop. You are exceeding the recommended batch size. Please stick to the **5-10 sections** limit defined in Phase 4 of SKILL.md to ensure classification accuracy. Redo the current batch within this limit."

---

## 🛠️ Troubleshooting & Refinement
If the AI loses its way or forgets the taxonomy, use these "Corrective" prompts.

**To remind it of the Taxonomy [Must/Should/May]:**
> "Refer to the **Core Logic** in SKILL.md. Ensure you are looking for specific modal verbs (Shall, Must, Should) in the Original Source before assigning a category. Provide your reasoning in the HITL Review Part."

**To fix a specific classification after a Spot-check:**
> "I disagree with the classification for [Section Name]. In the Original Source, this is a legal requirement. Please change it from [Should] to **[Must]** and regenerate the Updated Progress for this batch."

---

### 💡 Pro-Tip for NotebookLM
Every time the AI gives you an **"Updated Progress"** block, don't just read it—**copy and paste it into your `progress.md` Note.** NotebookLM's "Source" feature is what allows the AI to "see" that you've finished a task. If you don't update the Note, the AI will keep trying to redo the same first 5 sections because its "memory" (the Note) hasn't changed.
