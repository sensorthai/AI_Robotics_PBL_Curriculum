# แนวทางการพัฒนาห้องเรียนและโครงสร้างพื้นฐาน (Classroom & Infrastructure Guide) — AI_next_gen_M4-6

> คู่มือออกแบบสภาพแวดล้อมห้องปฏิบัติการสำหรับหลักสูตร **AI & Robotics (13 รายวิชา · 520 คาบ)** รองรับทั้งงานซอฟต์แวร์ AI บน Google Colab (GPU), ชุดอุปกรณ์อิเล็กทรอนิกส์/หุ่นยนต์/AIoT และการพัฒนาโครงงาน **Capstone Project**

---

## 1. การจัดผังห้องเรียนและพื้นที่ทำงานร่วมกัน (PBL & Maker Spaces)

1. **โซนประมวลผล AI & Coding (Coding & Colab Zone):**
   - คอมพิวเตอร์ 1 เครื่องต่อผู้เรียน 1 คน (RAM ≥ 8–16GB, เว็บแคม USB สำหรับวิชา *Machine Learning / Computer Vision*)
   - จัดโต๊ะแบบกลุ่มย่อย 4–6 ที่นั่งเพื่อให้ทำ Pair Programming (เช่น *Data Literacy ↔ Machine Learning*) และตรวจโค้ดร่วมกับผู้ช่วยสอนได้สะดวก
2. **โซนประกอบฮาร์ดแวร์และทดสอบหุ่นยนต์ (Hardware & Robotics Workbench):**
   - โต๊ะปฏิบัติการปูแผ่นรองกันไฟฟ้าสถิต/กันรอย (ESD Mat), ปลั๊กพ่วงมีสวิตช์ตัดไฟแยกจากรางไฟคอมพิวเตอร์ และสาย USB-C / Micro-USB ชนิด Data+Power ประจำสถานี
   - **ลานทดสอบหุ่นยนต์ (Robotics Arena):** พื้นที่โล่งขนาดอย่างน้อย 2×3 เมตร สำหรับวางสนามหลบสิ่งกีดขวาง (Ultrasonic) และสนามเดินตามเส้น (IR Line Tracking) ของรถ **Red 2WD + Maker-ESP32-Pro**
   - **จุดชาร์จแบตเตอรี่ปลอดภัย (Li-Po / Li-ion Charging Station):** ถุงกันไฟ (LiPo Safe Bag) และเครื่องชาร์จสำหรับแบตเตอรี่ Li-ion 2S (Robotic Engineer) และ Li-Po 3.7V (ESP32-S3 / ESP32-P4)
3. **โซน Capstone & Pitching Stage:**
   - กระดานไวท์บอร์ด/บอร์ด Kanban สำหรับทีม Capstone ม.6 และจอโปรเจกเตอร์สำหรับซ้อม Pitch 3 นาทีและ Live Demo

---

## 2. การบริหารจัดการชุดอุปกรณ์ (1 ชุดต่อผู้เรียน 2 คน + อะไหล่สำรอง 10–15%)
- แยกกล่องพลาสติกใสมีฝาล็อกและ QR Code Checklist ประจำชุดตามรายวิชา:
  - ม.4/1: **Keyestudio KS5012** + มัลติมิเตอร์ (วิชาวงจรไฟฟ้า) และ **ESP32-S3 DevKit + LED + Breadboard + USB-C** (วิชา Prompt Engineer)
  - ม.4/2–ม.5/1: **Waveshare ESP32-S3-Touch-LCD-1.28** (ใช้ต่อเนื่อง ม.4/2 ML → ม.5/1 DL) และ **NULLLAB Maker-ESP32-Pro + Red 2WD Aluminum Chassis** (Robotic Engineer)
  - ม.5/1: **ชุด Arduino Uno/Nano + Servo/Relay/LED/Buzzer** (Computer Vision → Arduino)
  - ม.5/2: **Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5 + กล้อง OV5647 + เซนเซอร์ 3.3V/I2C**
- แนะนำให้มี **ผู้ช่วยสอน 1 คนต่อห้อง** ในภาคเรียนที่ใช้ฮาร์ดแวร์หนัก (ม.4/1 วงจรไฟฟ้า, ม.4/2 หุ่นยนต์, ม.5/2 AIoT, ม.6 Capstone)

---

## 3. โครงสร้างพื้นฐานเครือข่าย (Network & Security Requirements)
- **อินเทอร์เน็ตหลัก (300–500 Mbps):** รองรับการเปิด **Google Colab (GPU)**, **Teachable Machine**, ดาวน์โหลดชุดข้อมูลภาพ/โมเดล (MobileNet/YOLO) และ **MQTT Broker** พร้อมกันทั้งห้อง
- **Dedicated IoT Wi-Fi (2.4GHz WPA2-PSK):** สร้าง SSID แยกเฉพาะที่ **ไม่มีหน้า Captive Portal** สำหรับบอร์ด ESP32-S3 และ ESP32-P4/C6 ในวิชา Prompt Engineer, AIoT และ Capstone
- **Firewall Whitelist:** เปิดสิทธิ์โดเมนสำคัญ (`colab.research.google.com`, `teachablemachine.withgoogle.com`, `github.com`, `aistudio.google.com`, `huggingface.co`, `tinkercad.com`, `wokwi.com`, และพอร์ต MQTT `1883`/`8883`)
