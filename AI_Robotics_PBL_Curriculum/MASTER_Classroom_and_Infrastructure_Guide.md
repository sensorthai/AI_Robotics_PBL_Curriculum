# คู่มือพัฒนาห้องเรียนและโครงสร้างพื้นฐานรวม 2 หลักสูตร (Master Classroom & Infrastructure Guide)

> ออกแบบเพื่อรองรับการเรียนการสอนแบบ Project-Based Learning (PBL) สำหรับทั้ง **หลักสูตร AI_next_gen_M4-6** (13 วิชา · 520 ชม.) และ **หลักสูตร Com_Sci_M4-6** (11 วิชา · 440 ชม.) ในห้องปฏิบัติการเดียวกันหรือแยกห้องตามแผนการเรียน

---

## 1. การจัดโซนห้องเรียนแบบยืดหยุ่น (4 โซนหลัก)

| โซนห้องเรียน | ฟังก์ชันการใช้งาน | มาตรฐานการจัดเตรียม |
|---|---|---|
| **1. Coding & Web-Based Pods** *(ใช้ร่วมกันทั้ง 2 หลักสูตร)* | เขียนโปรแกรมบนเว็บ (Colab, Replit, Codespaces, Figma, Google Stitch, Google AI Studio, Supabase, Photopea) และ Pair Programming | • คอมพิวเตอร์ **1 เครื่อง/คน** (RAM ≥ 8–16GB, จอสีมาตรฐาน)<br>• โต๊ะกลุ่ม **4–6 ที่นั่ง** มีปลั๊กไฟประจำกลุ่ม<br>• เว็บแคม USB สำหรับงาน CV / Teachable Machine |
| **2. Hardware & IoT Workbench** *(รองรับ KS5012, KS5020, ESP32-S3, ESP32-P4, Arduino)* | ต่อวงจร Breadboard, แฟลช MicroPython (ViperIDE/Thonny), ทดสอบเซนเซอร์ และเชื่อม Serial (`pyserial`) | • แผ่นรองโต๊ะกันไฟฟ้าสถิต/กันรอย (ESD Mat)<br>• รางปลั๊กไฟมีสวิตช์ตัดไฟแยกต่างหาก<br>• สาย **USB-C & Micro-USB ชนิด Data+Power** ประจำทุกสถานี<br>• ไดรเวอร์ **CP2102 / CH340** ติดตั้งล่วงหน้าในเครื่อง |
| **3. Robotics Arena & Charging Corner** *(เฉพาะ AI_next_gen ม.4/2 & ม.6)* | ทดสอบรถหุ่นยนต์ **Red 2WD + Maker-ESP32-Pro** และชาร์จแบตเตอรี่อย่างปลอดภัย | • พื้นที่โล่ง **2×3 เมตร** (สนามหลบสิ่งกีดขวาง & เดินตามเส้น)<br>• **LiPo Safe Bag** และจุดชาร์จแบต Li-ion 2S / Li-Po 3.7V แยกต่างหาก |
| **4. Design Thinking & Pitching Stage** *(ใช้ร่วมกัน ม.5–ม.6)* | ทำ Sprint Planning, Kanban, วาด ER-Diagram/Architecture และซ้อม **Startup Pitch Deck** | • ไวท์บอร์ด/กระจกเขียนได้ประจำกลุ่ม<br>• จอโปรเจกเตอร์/Smart TV ที่ต่อไร้สาย/HDMI ได้เร็ว |

---

## 2. มาตรฐานการจัดเก็บและบริหารอุปกรณ์ (1 ชุดต่อผู้เรียน 2 คน)
- **ระบบกล่องอุปกรณ์:** ใช้กล่องพลาสติกใสมีฝาล็อก ติดรหัสชุดและ **QR Code / Checklist อะไหล่ในกล่อง** (ตรวจนับก่อนคืนทุกคาบ)
- **คลังอะไหล่สำรองกลาง:** สำรองบอร์ด สายจัมเปอร์ ตัวต้านทาน และเซนเซอร์ยอดนิยมไว้ **10–15%**
- **บุคลากรสนับสนุน:** ภาคเรียนที่มีปฏิบัติฮาร์ดแวร์หนาแน่น ควรจัดผู้ช่วยสอน **1 คนต่อห้อง**

---

## 3. โครงสร้างพื้นฐานเครือข่ายและความปลอดภัย (Network & Security)

1. **อินเทอร์เน็ตหลัก:** ความเร็ว **300–500 Mbps (Up/Down)** ต่อสาย LAN หรือติดตั้ง Access Point Wi-Fi 6 ในห้องเรียนโดยตรง เพื่อรองรับการเปิด Web-Based Platforms พร้อมกัน 30–40 เครื่อง
2. **Dedicated IoT Wi-Fi (2.4GHz WPA2-PSK):**
   - บอร์ดตระกูล ESP32 (`KS5012`, `KS5020`, `Maker-ESP32-Pro`, `ESP32-S3`, `ESP32-P4/C6`) **รองรับย่าน 2.4GHz และไม่รองรับหน้าล็อกอิน Captive Portal**
   - ให้ฝ่าย IT ตั้ง **SSID แยกเฉพาะในห้องปฏิบัติการ** สำหรับบอร์ด IoT และสมาร์ตโฟนทดสอบแอป
3. **Firewall Whitelist & Lab VLAN:**
   - **Whitelist โดเมนหลัก:** `colab.research.google.com`, `aistudio.google.com`, `stitch.withgoogle.com`, `teachablemachine.withgoogle.com`, `github.com`, `figma.com`, `canva.com`, `wokwi.com`, `supabase.com`, `vercel.com`, `render.com`, `tryhackme.com`, `portswigger.net`, `huggingface.co`, `tinkercad.com` และพอร์ต MQTT (`1883`/`8883`)
   - **แยก VLAN ห้องแล็บ** ออกจากเครือข่ายบริหาร/การเงินของโรงเรียน เพื่อความปลอดภัยระหว่างเรียนวิชา *Cybersecurity* และ *DevOps*
