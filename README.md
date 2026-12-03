<div align="center">

![my-skills](assets/banner.svg)

# 📦 my-skills

**รวม skill ที่ผมเขียนไว้ใช้กับ AI agent เอง แชร์ไว้เผื่อใครอยากใช้ด้วย**

![Status](https://img.shields.io/badge/status-ready-brightgreen)
![Skills](https://img.shields.io/badge/skills-1-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Format](https://img.shields.io/badge/format-Agent%20Skills-lightgrey)

</div>

## TL;DR

**Verdict:** 🟢 ใช้ได้เลย — ติดตั้งคำสั่งเดียว แต่ผมยังไม่ได้ลองครบทุก agent

- 🚀 **ติดตั้งง่าย:** รัน `npx skills add kanasanan-th/my-skills` แล้วเลือก agent ที่ใช้
- ⚠️ **ยังไม่ได้ลอง:** ตำแหน่งโฟลเดอร์ของ agent นอกจาก Claude Code ผมเขียนตามที่เข้าใจ ถ้าไม่ตรงกับเครื่องคุณ ให้ดูเอกสารของ agent นั้นเป็นหลัก
- ➡️ **ถ้าเจอปัญหา:** เปิด issue ใน repo นี้ได้เลย

## Scorecard การติดตั้ง

| Metric | Target | Actual | Progress | Status |
| --- | ---: | ---: | :--- | :---: |
| 🎯 คำสั่งที่ใช้ติดตั้งแบบเร็ว | ≤ 1 | 1 | ▰▰▰▰▰▰▰▰▰▰ 100% | 🟢 |
| 🎯 Agent ที่เขียนวิธีไว้ให้ | 5 | 5 | ▰▰▰▰▰▰▰▰▰▰ 100% | 🟢 |
| 🎯 วิธีติดตั้งที่ผมทดสอบแล้ว | 2 | 0 | ▱▱▱▱▱▱▱▱▱▱ 0% | 🔴 |

<sub>Source: เนื้อหา repo ณ ปัจจุบัน · Status: 🟢 met · 🟡 within 10% · 🔴 missed</sub>

## มี skill อะไรบ้าง

- 🚀 **upsert-skills:** ไว้ใช้ตอนจะสร้าง อัปเดต หรือรีวิว skill ตัวอื่น มันจะถามความต้องการก่อน แล้วไปค้นข้อมูลจากเอกสาร official มาสรุปเป็น best practice ช่วยเลือก license และลองทดสอบให้ด้วย ([SKILL.md](skills/upsert-skills/SKILL.md))

```text
my-skills/
├── LICENSE
└── skills/
    └── upsert-skills/
        └── SKILL.md
```

## ติดตั้ง

> [!NOTE]
> ไม่ว่าจะใช้วิธีไหน เป้าหมายเดียวกันคือเอาโฟลเดอร์ skill (เช่น `upsert-skills`) ไปวางในโฟลเดอร์ skills ที่ agent ของคุณอ่านได้

```mermaid
flowchart LR
    A[เลือกวิธี] --> B[ติดตั้ง]
    B --> C[เปิด session ใหม่]
    C --> D[ตรวจสอบ]
```

### วิธีที่ 1: `npx skills` (ผมแนะนำวิธีนี้)

ต้องมี [Node.js](https://nodejs.org) ในเครื่องก่อน

```powershell
npx skills add kanasanan-th/my-skills
```

ระหว่างติดตั้งมันจะถามว่าจะลงให้ agent ตัวไหน และลงเฉพาะโปรเจกต์หรือทั้งเครื่อง

### วิธีที่ 2: คัดลอกเอง (Claude Code)

โหลด repo มาก่อน

```powershell
git clone https://github.com/kanasanan-th/my-skills.git
```

แล้วคัดลอก skill ไปไว้ในโฟลเดอร์ skills ของ Claude Code

```powershell
Copy-Item -Recurse .\my-skills\skills\upsert-skills "$HOME\.claude\skills\upsert-skills"
```

<details>
<summary>อยากลงเฉพาะโปรเจกต์ หรือลงทุก skill รวดเดียว</summary>

ลงเฉพาะโปรเจกต์ (รันที่โฟลเดอร์รากของโปรเจกต์):

```powershell
New-Item -ItemType Directory -Force .claude\skills | Out-Null
Copy-Item -Recurse <path-to>\my-skills\skills\upsert-skills .claude\skills\upsert-skills
```

ลงทุก skill รวดเดียว:

```powershell
Copy-Item -Recurse .\my-skills\skills\* "$HOME\.claude\skills\"
```

</details>

<details>
<summary>ใช้ agent ตัวอื่น</summary>

ตำแหน่งโฟลเดอร์ด้านล่างผมเขียนตามที่เข้าใจ และอาจเปลี่ยนตามเวอร์ชัน ถ้าไม่ตรงให้ยึดเอกสารของ agent นั้น แต่โครงสร้างข้างในต้องเป็น `<โฟลเดอร์ skills>/<ชื่อ-skill>/SKILL.md` เหมือนกันหมด

| Agent | ตัวอย่างตำแหน่ง |
| --- | --- |
| Claude Code | `~/.claude/skills/` หรือ `.claude/skills/` |
| Codex | `~/.codex/skills/` หรือ `.agents/skills/` |
| Gemini CLI | `~/.gemini/skills/` หรือ `.gemini/skills/` |
| OpenCode | `~/.config/opencode/skills/` หรือ `.opencode/skills/` |
| Cursor | `.cursor/skills/` |

</details>

## เช็กว่าลงสำเร็จไหม

- ✅ **เปิด session ใหม่:** agent จะโหลด skill ตอนเริ่ม session
- ✅ **เช็กไฟล์:** รัน `Test-Path "$HOME\.claude\skills\upsert-skills\SKILL.md"` ถ้าได้ `True` แปลว่าไฟล์อยู่ถูกที่
- ✅ **ลองเรียกใช้:** พิมพ์ว่า "ช่วยสร้าง skill ใหม่ให้หน่อย" หรือเรียก `/upsert-skills` ใน Claude Code

## อัปเดตและถอนการติดตั้ง

- 🔧 **อัปเดต:** `git pull` ใน repo แล้วคัดลอกทับ ด้วย `Copy-Item -Recurse -Force .\skills\upsert-skills "$HOME\.claude\skills\"`
- 🔧 **ถอนการติดตั้ง:** ลบโฟลเดอร์ทิ้งด้วย `Remove-Item -Recurse -Force "$HOME\.claude\skills\upsert-skills"`

## Next steps

| Action | Owner | Due |
| --- | --- | --- |
| ทดสอบ `npx skills add` และวิธีคัดลอกบนเครื่องจริง | kanasanan-th | n/a |
| เช็กตำแหน่งโฟลเดอร์ของ Codex, Gemini CLI, OpenCode, Cursor ให้ตรง | kanasanan-th | n/a |

## Open questions

- ยังไม่ได้กำหนดวันทดสอบ จึงใส่ Due เป็น `n/a`

## License

[MIT](LICENSE) © 2026 kanasanan-th — เอาไปใช้ แก้ หรือแจกต่อได้ตามสบาย
