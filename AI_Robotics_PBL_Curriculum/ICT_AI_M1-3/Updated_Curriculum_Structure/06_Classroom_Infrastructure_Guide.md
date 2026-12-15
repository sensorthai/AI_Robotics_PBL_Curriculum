# แนวทางจัดการห้องเรียนและโครงสร้างพื้นฐาน (Classroom & Infrastructure Guide) — ICT-AI ม.1 – ม.3

1. **โซนการเรียนรู้ 3 โซน:**
   - **โซนคอมพิวเตอร์ & Coding/Design:** รองรับ MakeCode, OnlineGDB, CiRA CORE, Figma, 3D CAD และตัดต่อวิดีโอ (ควรมีคอมพิวเตอร์ที่รองรับ **CiRA CORE** ใน ม.1/2 และ 3D Modeling/Video ใน ม.3/1)
   - **โซนปฏิบัติการหุ่นยนต์ & อิเล็กทรอนิกส์ (Robotics & Electronics Arena):** โต๊ะปูแผ่นกันรอย พร้อม **สนามหุ่นยนต์** (เส้นดำ/ทางแยก/เขาวงกต) สำหรับ `DFRobot Maqueen` (ม.1) และ `หุ่นยนต์ C/C++` (ม.2) รวมถึงจุดชาร์จแบตเตอรี่อย่างปลอดภัย
   - **โซน IoT & 3D Printing Maker:** พื้นที่วาง **Warp IoT Board** ที่มีปลั๊กไฟปลอดภัยและพื้นที่ระบายอากาศสำหรับ **เครื่องพิมพ์ 3 มิติ (FDM)**
2. **โครงสร้างพื้นฐานเครือข่าย:**
   - **Wi-Fi 2.4 GHz แยกเฉพาะสำหรับ IoT (Dedicated SSID ไม่มี Captive Portal)** เพื่อเชื่อมต่อ **Warp IoT Board (ESP32)** เข้ากับ **Blynk IoT Cloud** ในวิชา `ว23206 IoT 2` ได้เสถียรทั้งห้อง
   - เปิดสิทธิ์ Firewall สำหรับ `makecode.microbit.org`, `tinkercad.com`, `teachablemachine.withgoogle.com`, `onlinegdb.com`, `wokwi.com`, `figma.com`, `blynk.cloud`
3. **ความปลอดภัยสำหรับนักเรียน ม.ต้น:**
   - ตรวจเช็กวงจรบน Breadboard (`ว22203`) และขั้วแบตเตอรี่ก่อนเปิดสวิตช์ทุกครั้ง
   - ห้ามสัมผัสหัวฉีด (Nozzle ~200°C) และฐานทำความร้อนของเครื่องพิมพ์ 3 มิติระหว่างทำงาน
