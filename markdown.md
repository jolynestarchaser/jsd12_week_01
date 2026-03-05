##### Most Common Terminal Commands
ls -> list all files / directories
mkdir -> create directory
cd -> change directory
touch -> create blank file
mv -> move file / directory
rm -> remove file / directory
pwd -> where we are

## Template folder name
YYYY-MM-DD_project-or-topic_v major>.minor
= 2025-06-11_network-tools_v2.3


## Template file name
YYYY-MM-DD_topic_vmajor.minor.ext
= 2025-06-11_tcp-ip_cheatsheet_v1.0.pdf

# สร้างโฟลเดอร์ Week_00 และสร้างไฟล์ Markup.md กับ Markdown.md ไว้ข้างในพร้อมกัน
mkdir -p Week_00 && touch Week_00/Markup.md Week_00/Markdown.md

# รูปแบบ: mv [ชื่อเดิม] [ชื่อใหม่]
mv Week_03 Week_04

# 📂 Bash Terminal Cheatsheet: การจัดการ Folder & File

สรุปคำสั่งพื้นฐานสำหรับการใช้งาน Terminal (Bash) ใน VS Code

---

### 1. การสร้างโฟลเดอร์ (Create Directory)

* **สร้างโฟลเดอร์เดียว:**
  ```bash
  mkdir ชื่อโฟลเดอร์

  mkdir folder1 folder2 folder3
  mkdir -p src/Week_01

### 2. การสร้างโฟลเดอร์พร้อมไฟล์
  mkdir -p Week_01 && touch Week_01/Markup.md Week_01/Markdown.md

### 3. การลบโฟลเดอร์ (Remove)
โฟลเดอร์เปล่า : rmdir ชื่อโฟลเดอร์
กรณีมีไฟล์อยู่ข้างใน (ลบทั้งหมด): rm -r ชื่อโฟลเดอร์
ลบแบบปลอดภัย (ถามยืนยันก่อนลบ): rm -ri ชื่อโฟลเดอร์

### 4.การเปลี่ยนชื่อหรือย้าย (Move/Rename)
mv ชื่อเดิม ชื่อใหม่