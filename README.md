# 65050531_Build-Multi-Agent-Systems-with-ADK

---

# 🤖 Agent Responsibilities

## 1️⃣ Initializer
- เรียก `init_defaults`
- ตั้งค่า state เริ่มต้น เช่น:
  - topic
  - pos_data
  - neg_data
  - loop_count
  - max_loops
  - keyword เริ่มต้น

---

## 2️⃣ Inquiry Agent
- ขอให้ผู้ใช้ระบุ "บุคคลทางประวัติศาสตร์" หรือ "เหตุการณ์ทางประวัติศาสตร์"
- ปฏิเสธ:
  - Celebrity ปัจจุบัน
  - บุคคลที่ยังมีชีวิต
- บันทึก topic ลง state

---

## 3️⃣ Admirer Agent (Positive Side)
ค้นหาข้อมูลด้าน:
- achievements
- legacy
- reforms
- contributions
- impact

เงื่อนไข:
- ต้องใช้ wikipedia_search อย่างน้อย 3 ครั้ง
- ต้องสร้างอย่างน้อย 3 bullet points
- บันทึกผลใน `pos_data`

---

## 4️⃣ Critic Agent (Negative Side)
ค้นหาข้อมูลด้าน:
- controversy
- criticism
- allegations
- human rights issues
- political failures

เงื่อนไข:
- ใช้ wikipedia_search อย่างน้อย 3 ครั้ง
- อย่างน้อย 3 bullet points
- บันทึกผลใน `neg_data`

---

## 5️⃣ Judge Agent (Loop Control)
หน้าที่:
- ตรวจสอบจำนวน bullet ทั้งสองฝั่ง
- หากฝั่งใดมีน้อยกว่า 3 ประเด็น → refine keywords
- จำกัด loop ไม่เกิน 3 รอบ
- ใช้ `exit_loop()` เพื่อออกจาก Loop เท่านั้น

---

## 6️⃣ Verdict Writer
สร้างรายงานตามโครงสร้าง:

1. Introduction (2–4 ประโยค)
2. Key Achievements (Bullets)
3. Criticisms / Controversies (Bullets)
4. Balanced Assessment (2–4 ย่อหน้า)
5. Conclusion (เป็นกลาง)

จากนั้นบันทึกลง state:
