# 🛡️ IT Policy & Outline Classifier

**IT Policy & Outline Classifier** คือระบบ AI Skill ที่ออกแบบมาเพื่อช่วยนักวิเคราะห์นโยบาย (Policy Analyst) หรือผู้ตรวจสอบ (Auditor) ในการนำเอกสารนโยบาย IT ฉบับดั้งเดิม (Original Source) มาจัดระเบียบใหม่ตามโครงสร้างที่ต้องการ (Target Outline) พร้อมทำการประเมินและประทับตราความสำคัญของเนื้อหาเป็น **[Must]**, **[Should]**, และ **[May]**

สกิลนี้ถูกออกแบบมาเป็นพิเศษให้ทำงานแบบ **Interactive Workflow** และ **Batch Processing** ซึ่งเหมาะอย่างยิ่งสำหรับการใช้งานร่วมกับ **NotebookLM** เพื่อจัดการกับเอกสารขนาดใหญ่โดยไม่ให้เนื้อหาตกหล่นแม้แต่บรรทัดเดียว (Zero-Drop Guarantee)

---

## ✨ Key Features (จุดเด่น)
- **Source-Driven Tracking**: ยึดเนื้อหาจากต้นฉบับเป็นหลัก เพื่อให้มั่นใจว่าเนื้อหาถูกย้ายไปโครงสร้างใหม่ครบ 100%
- **Batch Processing**: แบ่งการทำงานเป็นรอบ (รอบละ 5-10 หัวข้อ) ป้องกันปัญหา AI อาการหลอน (Hallucination) หรือการตัดทอนเนื้อหาเมื่อเจอเอกสารยาว
- **Human-in-the-Loop (HITL)**: มี Agent ช่วยสุ่มตรวจ (Spot-check) และอธิบายเหตุผล (Reasoning) ของ AI ทุกครั้งที่จบรอบ
- **NotebookLM Optimized**: ออกแบบการแสดงผลให้ผู้ใช้ก๊อปปี้ไปสร้างเป็น Note ได้ง่าย แบ่งเป็นสัดส่วนชัดเจน

---

## 📂 Directory Structure (โครงสร้างไฟล์)
เพื่อให้สกิลทำงานได้อย่างสมบูรณ์ โปรดจัดเตรียมไฟล์ให้อยู่ในโครงสร้างดังนี้:

```text
it-policy-classifier/
├── README.md                      # คู่มือการใช้งาน (ไฟล์นี้)
├── SKILL.md                       # ไฟล์คำสั่งหลักและ Workflow Logic
├── agents/
│   ├── outline-extractor.md       # Agent สำหรับสกัดโครงสร้างต้นฉบับ
│   └── hitl-grader.md             # Agent สำหรับช่วยมนุษย์ตรวจสอบคุณภาพ
├── references/
│   └── progress_schema.md         # มาตรฐานการเขียนไฟล์ติดตามสถานะ (Progress)
└── evals/
    └── evals.json                 # ชุดทดสอบระบบ (Test cases)
```

---

## 🚀 How to Use (วิธีใช้งานใน NotebookLM)

### 1. เตรียมไฟล์ตั้งต้น (Prerequisites)
ก่อนเริ่มสนทนากับ AI ให้คุณอัปโหลดไฟล์ต่อไปนี้เข้าสู่ระบบ (หรือตั้งเป็น Source ใน NotebookLM):
1. **ไฟล์โครงสร้างระบบทั้งหมด**: `SKILL.md`, `agents/outline-extractor.md`, `agents/hitl-grader.md`, และ `references/progress_schema.md`
2. **Original Source**: ไฟล์เนื้อหานโยบาย IT ต้นฉบับ (เช่น `old_it_policy.pdf` หรือ `.txt`)
3. **Target Outline**: ไฟล์โครงสร้างหัวข้อใหม่ที่ต้องการ (เช่น `new_standard_outline.md`)

### 2. เริ่มต้นสั่งงาน (Initialization)
พิมพ์คำสั่งนี้ในหน้าแชท:
> *"ฉันได้เตรียมไฟล์ Original Source: <old_it_policy.txt>, Target Outline: <new_standard_outline.md> และโครงสร้างสกิลไว้ครบแล้ว โปรดเริ่มการทำงานตามขั้นตอนใน SKILL.md ได้เลย"*

### 3. ทำตาม Interactive Workflow (การตอบโต้ทีละสเตป)
ระบบจะพาดำเนินการไปทีละเฟส (Phases) โดยจะ **หยุดรอ (STOP & WAIT)** ให้คุณทำตามคำแนะนำ:
- **Phase 2 (สร้างแผนที่):** AI จะสกัดหัวข้อจากต้นฉบับ และบอกให้คุณก๊อปปี้ไปเซฟเป็น Note ชื่อ `source-outline.md`
- **Phase 3 (สร้างระบบติดตาม):** AI จะสร้างไฟล์สถานะ และบอกให้คุณก๊อปปี้ไปเซฟเป็น Note ชื่อ `progress.md`
- **Phase 4 (เริ่มประมวลผล):** พิมพ์ *"เริ่ม Batch 1"* เพื่อให้ AI เริ่มจัดหมวดหมู่เนื้อหา

### 4. การจัดการผลลัพธ์ (Handling Output)
เมื่อจบแต่ละ Batch AI จะส่งผลลัพธ์ออกมาเป็น 3 ส่วนกั้นด้วยเส้นคั่น (`---`):
- **Part 1: Policy Content** -> 📝 ให้นำไปเซฟเป็น Note เนื้อหาใหม่
- **Part 2: Updated Progress** -> 🔄 ให้นำไปก๊อปปี้ทับ Note `progress.md` เดิม
- **Part 3: HITL Review** -> 🔍 อ่านและตอบ AI ว่า "โอเค ดำเนินการ Batch ถัดไป" หรือสั่งแก้ไข

---

## 🏷️ Classification Taxonomy (เกณฑ์การแบ่งหมวดหมู่)
สกิลนี้ใช้มาตรฐานการแบ่งระดับความสำคัญของเอกสาร Compliance ดังนี้:
* **[Must]**: ข้อบังคับเด็ดขาด (Shall, Must, Required) ละเมิดไม่ได้เด็ดขาด
* **[Should]**: ข้อควรปฏิบัติ (Should, Recommended) เป็น Best Practice ที่ควรทำเว้นแต่มีเหตุผลอันควร
* **[May]**: ข้อแนะนำ (May, Optional, Guidelines) เพื่อเป็นทางเลือกเพิ่มเติม

---

## ⚙️ Customization (การปรับแต่ง)
หากต้องการปรับลด/เพิ่ม จำนวนหัวข้อในการประมวลผลต่อ 1 Batch:
- เปิดไฟล์ `SKILL.md`
- ไปที่หัวข้อ **Phase 4: Batch Execution**
- แก้ไขตัวเลขในบรรทัด: `จำกัดปริมาณ: เลือกทำเพียง 5-10 หัวข้อ ต่อหนึ่ง Batch เท่านั้น` เป็นตัวเลขที่คุณต้องการ

--- 
*สร้างขึ้นโดยระบบ Skill Creator | ออกแบบมาเพื่อลดภาระงาน Compliance และ Audit*