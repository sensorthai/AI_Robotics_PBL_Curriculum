# คู่มือพัฒนาห้องเรียนและโครงสร้างพื้นฐานรวม 3 หลักสูตร (Master Classroom & Infrastructure Guide — ม.1–ม.6)

> ออกแบบเพื่อรองรับการเรียนการสอนแบบ Project-Based Learning (PBL) สำหรับทั้ง **หลักสูตร ICT_AI_M1-3** (18 วิชา · 720 ชม.), **หลักสูตร AI_next_gen_M4-6** (13 วิชา · 520 ชม.) และ **หลักสูตร Com_Sci_M4-6** (11 วิชา · 440 ชม.) รวม **42 รายวิชา · 1,680 ชั่วโมง** ในห้องปฏิบัติการเดียวกันหรือแยกห้องตามแผนการเรียน

---

## 1. การจัดโซนห้องเรียนแบบยืดหยุ่น (4 โซนหลัก)

| โซนห้องเรียน | ฟังก์ชันการใช้งาน | มาตรฐานการจัดเตรียม |
|---|---|---|
| **1. Coding & Web-Based Pods** *(ใช้ร่วมกันทั้ง 3 หลักสูตร)* | เขียนโปรแกรมบนเว็บ (Scratch, MakeCode, OnlineGDB, CiRA CORE, Colab, Replit, Codespaces, Tinkercad 3D, Figma, Google Stitch, Google AI Studio, Supabase, Photopea) และ Pair Programming | • คอมพิวเตอร์ **1 เครื่อง/คน** (RAM ≥ 8–16GB, จอสีมาตรฐาน)<br>• โต๊ะกลุ่ม **4–6 ที่นั่ง** มีปลั๊กไฟประจำกลุ่ม<br>• เว็บแคม USB สำหรับงาน CV / CiRA CORE / Teachable Machine |
| **2. Hardware, IoT & 3D Fabrication Bench** *(รองรับ micro:bit, Warp IoT Board, L298N, KS5012, KS5020, ESP32-S3/P4, Arduino, 3D Printer)* | ต่อวงจร Breadboard, แฟลชโค้ด C/C++/MicroPython (Arduino IDE/ViperIDE/Thonny), ทดสอบเซนเซอร์, เชื่อม Blynk/Serial และพิมพ์ชิ้นงาน 3 มิติ (`ว23204`) | • แผ่นรองโต๊ะกันไฟฟ้าสถิต/กันรอย (ESD Mat) และมัลติมิเตอร์<br>• พื้นที่วาง **เครื่องพิมพ์ 3 มิติ (FDM/PLA)** ที่อากาศถ่ายเทสะดวก พร้อมป้ายเตือนจุดร้อน (`~200°C`)<br>• สาย **USB-C & Micro-USB ชนิด Data+Power** ประจำทุกสถานี และไดรเวอร์ **CP2102 / CH340** |
| **3. Robotics Arena & Charging Corner** *(รองรับ ICT-AI ม.1–ม.2 & AI_next_gen ม.4/2, ม.6)* | ทดสอบหุ่นยนต์ **DFRobot micro:Maqueen**, หุ่นยนต์ C++ (`ว22204`) และ **Red 2WD + Maker-ESP32-Pro** พร้อมชาร์จแบตเตอรี่อย่างปลอดภัย | • พื้นที่โล่ง **2×3 เมตร** (สนามหลบสิ่งกีดขวาง & เส้นดำ Line Tracking)<br>• **LiPo Safe Bag** และจุดชาร์จแบต Li-ion 2S / Li-Po 3.7V / ถ่าน AA-AAA แยกต่างหาก |
| **4. Design Thinking & Pitching Stage** *(ใช้ร่วมกัน ม.1–ม.6)* | ทำ Sprint Planning, Kanban, วาด ER-Diagram/Architecture และซ้อม **Project & Startup Pitch Deck** | • ไวท์บอร์ด/กระจกเขียนได้ประจำกลุ่ม<br>• จอโปรเจกเตอร์/Smart TV ที่ต่อไร้สาย/HDMI ได้เร็ว |

---

## 2. มาตรฐานการจัดเก็บและบริหารอุปกรณ์ (1 ชุดต่อผู้เรียน 2 คน)
- **ระบบกล่องอุปกรณ์:** ใช้กล่องพลาสติกใสมีฝาล็อก ติดรหัสชุดและ **QR Code / Checklist อะไหล่ในกล่อง** (ตรวจนับก่อนคืนทุกคาบ)
- **คลังอะไหล่สำรองกลาง:** สำรองบอร์ด (micro:bit, Warp IoT Board, ESP32-S3), สายจัมเปอร์, ตัวต้านทาน, เส้น Filament PLA และเซนเซอร์ยอดนิยมไว้ **10–15%**
- **บุคลากรสนับสนุน:** ภาคเรียนที่มีปฏิบัติฮาร์ดแวร์หนาแน่น ควรจัดผู้ช่วยสอน **1 คนต่อห้อง**

---

## 3. โครงสร้างพื้นฐานเครือข่ายและความปลอดภัย (Network & Security)

1. **อินเทอร์เน็ตหลัก:** ความเร็ว **300–500 Mbps (Up/Down)** ต่อสาย LAN หรือติดตั้ง Access Point Wi-Fi 6 ในห้องเรียนโดยตรง เพื่อรองรับการเปิด Web-Based Platforms พร้อมกัน 30–40 เครื่อง
2. **Dedicated IoT Wi-Fi (2.4GHz WPA2-PSK):**
   - บอร์ดตระกูล ESP32 (`Warp IoT Board`, `KS5012`, `KS5020`, `Maker-ESP32-Pro`, `ESP32-S3`, `ESP32-P4/C6`) **รองรับย่าน 2.4GHz และไม่รองรับหน้าล็อกอิน Captive Portal**
   - ให้ฝ่าย IT ตั้ง **SSID แยกเฉพาะในห้องปฏิบัติการ** สำหรับบอร์ด IoT และสมาร์ตโฟนทดสอบแอป (Blynk / Mobile App)
3. **Firewall Whitelist & Lab VLAN:**
   - **Whitelist โดเมนหลัก:** `scratch.mit.edu`, `makecode.microbit.org`, `onlinegdb.com`, `blynk.cloud`, `colab.research.google.com`, `aistudio.google.com`, `stitch.withgoogle.com`, `teachablemachine.withgoogle.com`, `github.com`, `figma.com`, `canva.com`, `wokwi.com`, `supabase.com`, `vercel.com`, `render.com`, `tryhackme.com`, `portswigger.net`, `huggingface.co`, `tinkercad.com` และพอร์ต MQTT (`1883`/`8883`)
   - **แยก VLAN ห้องแล็บ** ออกจากเครือข่ายบริหาร/การเงินของโรงเรียน เพื่อความปลอดภัยระหว่างเรียนวิชา *Cybersecurity* และ *DevOps*
