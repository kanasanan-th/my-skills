---
name: upsert-skills
description: Use when creating, updating, or reviewing agent skills.
---

# Instruction

ิข้อกำหนดและการทำงานเบื้องต้นสามารถปฏิบัติตามไฟล์นี้ได้แต่ให้ตรวจสอบข้อมูลจาก official จาก [agentskills.io](https://agentskills.io/home) ถ้ามีหลักการไหนที่ขัดแย้งกันให้ยึดจาก official เป็นหลัก

## Workflow

1. ถามความต้องการของผู้ใช้ว่าต้องการสร้าง skill เกี่ยวกับอะไร
2. ถามเจาะลึกว่าอยากให้ skill ทำอะไรกับส่วนที่เกี่ยวข้อง
3. ถามผู้ใช้ว่ามีอ้างอิง License ไหมหรือต้องการเปิดให้ใช้งานได้ฟรี
4. ถ้าผู้ใช้เลือกให้เปิดใช้งานได้ฟรีให้ทำตัวเลือกของ open-source license พร้อมอธิบายสั้นๆ ว่าแต่ละ open-source license ต่างกันยังไงเป็นแบบไหนโดยเริ่มต้นที่ license ดังนี้
   - [MIT License](https://mit-license.org)
   - [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)
   - `GPL / LGPL / AGPL`

5. ทำการ research ข้อมูลจากแหล่งเอกสาร official ในเรื่องนั้นรวมถึงเอกสารที่มีความเกี่ยวข้องต่างๆ เช่น เอกสารที่พูดในเรื่องของ KPI, เอกสารขั้นตอนในการทำงานจริง, เอกสารหลักฐานและการประเมินผล
6. สกัดข้อมูลที่ได้จากการ research ในขั้นตอนที่ 5 ออกมาเป็น best practice โดยมีหัวข้อเป็นดังต่อไปนี้
   - จุดเด่นและปัญหารวมถึงการแก้ที่ได้ผล
   - ตั้งเป้าหมาย KPI เพื่อตรวจสอบสิ่งที่ทำ
   - ขั้นตอน workflow ในการทำ
   - อื่นๆ

7. สอบถามผู้ใช้งานว่าต้องการทดสอบ skill ที่สร้างไหม
8. ถ้าต้องการทดสอบ skill ให้ผู้ใช้เลือกขนาดและความฉลาดของ model รวมถึงเคสที่แนะนำด้วย
9. สรุปผลและแสดงตัวอย่างของการทดสอบ
10. ลบขยะและผลทดสอบรวมถึงสิ่งที่ไม่ได้ใช้งานแล้ว

## Rule For Interview

1. ถามจุดประสงค์ต่อการทำ skill ต่อผู้ใช้ก่อนว่าต้องการสร้าง, อัพเดตหรือแก้ไขถ้าผู้ใช้ไม่บอก

2. เมื่อต้องการสอบถามผู้ใช้ให้ใช้งานเครื่องมือถามตอบแบบตัวเลือกและรับคำตอบแบบปลายเปิดจากผู้ใช้ด้วย
   - Claude Code `AskUserQuestion`
   - Codex `request_user_input`
   - Gemini CLI `ask_user`
   - OpenCode `question`
   - Cursor `AskQuestion`

3. เมื่อต้องการที่จะสืบค้นข้อมูลหรือ research เอกสารเพิ่มเติมให้ใช้งานเครื่องมือการค้น web browser
   - Claude Code `WebSearch`
   - Codex `web_search`
   - Gemini CLI `google_web_search`
   - OpenCode `websearch`

4. ปฏิบัติตามข้อจำกัดของ skill ตามที่ official ได้กำหนด เช่น
   - [ข้อจำกัดการเขียน Field](https://agentskills.io/specification)
   - [รูปแบบการเขียนตามลักษณะของการทำ skill ในแต่ละงาน](https://agentskills.io/skill-creation/best-practices)
   - [การปรับปรุงการ activate skill](https://agentskills.io/skill-creation/optimizing-descriptions)
   - [การประเมินผลลัพธ์จากการใช้งาน skill](https://agentskills.io/skill-creation/evaluating-skills)
   - [การใช้งาน script](https://agentskills.io/skill-creation/using-scripts)

5. เมื่อมีส่วนเกี่ยวข้องที่เกี่ยวกับ code ให้ทำเป็น scripts/

6. เมื่อ instruction มีความยาวเกิน 500 บรรทัดหรือ 5000 token ให้ใช้งาน references/ อ้างอิงตามสิ่งที่ Agent จำเป็นต้องใช้งานเมื่อจำเป็น

7. เมื่อมีการสร้างไฟล์รายงานหรือ template ให้เน้นใช้งาน html, css หรือ pdf เป็นหลัก
