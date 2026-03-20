# Source-Driven Progress Tracking Schema

เอกสารนี้กำหนดมาตรฐานการเขียนและอ่านไฟล์ `progress.md` เพื่อให้ Agent ทุกตัว (Skill, Extractor, HITL-Grader) เข้าใจสถานะการทำงานชุดเดียวกัน โดยยึดหลักการทำงานแบบ **Source-Driven** (อ้างอิงความคืบหน้าจากไฟล์ต้นฉบับ)

## 1. Core Concept (หลักการสำคัญ)
เราใช้ไฟล์ `source-outline.md` (ที่ได้จาก Outline Extractor) เป็น "คัมภีร์หลัก" ในการติดตามงาน 
- **เป้าหมาย:** ทุกบรรทัด/ทุกหัวข้อใน Source ต้องถูกย้ายไปประมวลผลและวางใน Target Outline อย่างครบถ้วน (Zero-Drop Guarantee)
- **สถานะ:**
  - `[ ]` (Pending): เนื้อหาต้นฉบับส่วนนี้ยังไม่ได้ถูกประมวลผล
  - `[x]` (Completed): เนื้อหาต้นฉบับส่วนนี้ได้รับการจัดหมวดหมู่ (Must/Should/May) และนำไปวางใน Target Outline เรียบร้อยแล้ว

## 2. Metadata Structure (ส่วนหัวเอกสาร)
ส่วนบนสุดของไฟล์ต้องระบุข้อมูลอ้างอิง เพื่อให้ AI ทราบถึงบริบทการทำงาน:
- **Source Outline**: `source-outline.md` (ไฟล์แผนที่ต้นฉบับ)
- **Target Outline**: [ชื่อไฟล์โครงสร้างใหม่ที่ต้องการ]
- **Last Updated**: [วัน/เวลาที่อัปเดตล่าสุด]
- **Current Batch**: [ลำดับ Batch ล่าสุดที่เพิ่งทำเสร็จ]

## 3. Instructions for Agents (คำแนะนำสำหรับ AI)

### สำหรับ Skill (The Executor):
1. **Read**: สแกนหาบรรทัดที่มี `[ ]` ลำดับแรกสุด เพื่อเลือกมาทำใน Batch ปัจจุบัน (จำกัด 5-10 หัวข้อต่อรอบ)
2. **Execute**: ดึงเนื้อหาจาก Source ตามหัวข้อที่เลือก ไปจัดหมวดหมู่และวางลงใน Target Outline
3. **Update**: เมื่อทำเสร็จ ให้เปลี่ยนเครื่องหมายจาก `[ ]` เป็น `[x]` และส่งข้อมูลออกทางหน้า Console ตามรูปแบบ Phase 5 (Phased Output)

### สำหรับ HITL-Grader (The Reviewer):
1. **Count**: นับจำนวน `[x]` เทียบกับ `[ ]` เพื่อสรุปความคืบหน้า (% Progress) ให้ผู้ใช้ทราบในตอนท้ายของแต่ละ Batch

---

## 4. Example of a valid progress.md (ตัวอย่างไฟล์ที่ถูกต้อง)
```markdown
# Project Progress: IT Policy Transformation
- **Source Outline**: `source-outline.md`
- **Target Outline**: `it_standard_v2.md`
- **Last Updated**: 2024-05-20T14:30:00Z
- **Current Batch**: 1

## Original Source Outline
- [x] 1. Introduction & Scope
- [x] 2. User Responsibilities
- [x] 3. General Security Principles
- [x] [Unlabeled Section: ย่อหน้าอธิบายเรื่องการใช้ VPN ลอยๆ]
- [x] 4. Password Policy
- [ ] 4.1 Password Complexity (Next to process)
- [ ] 4.2 Password Rotation
- [ ] 5. Physical Access Control
- [ ] 6. Data Backup Guidelines
```
---