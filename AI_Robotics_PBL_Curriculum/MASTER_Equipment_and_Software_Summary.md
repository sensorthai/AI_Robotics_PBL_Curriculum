# สรุปรายการอุปกรณ์ ฮาร์ดแวร์ และโปรแกรมที่ต้องใช้รวม 2 หลักสูตร (Master Equipment & Software)

> เอกสารกลางสำหรับฝ่ายวิชาการ ฝ่ายพัสดุ และทีมผู้สอน รวบรวมเครื่องมือและอุปกรณ์ทั้งหมดของ **AI_next_gen_M4-6 (13 วิชา)** และ **Com_Sci_M4-6 (11 วิชา)** รวมทั้งสิ้น **24 รายวิชา**

---

## 1. เครื่องมือซอฟต์แวร์และแพลตฟอร์มเว็บเบส (ใช้ร่วมกันและแยกเฉพาะทาง)

| หมวดหมู่ | แพลตฟอร์ม / เครื่องมือ (เน้น Web-Based) | ใช้ในหลักสูตร `AI_next_gen` | ใช้ในหลักสูตร `Com_Sci` |
|---|---|---|---|
| **AI & Coding บนเว็บ** | Google Colab (CPU/GPU), Replit, GitHub Codespaces | ม.4/1 – ม.6/1 (Python, ML, DL, CV, IS 1) | ม.4/1, ม.5/2 (Python, Web App) |
| **Generative AI & API** | ChatGPT/Gemini/Claude, **Google AI Studio (Gemini API)**, Canva AI/Gamma/Suno/Runway | ม.4/1 (Prompt), ม.6/1 (IS 1) | ม.6/1 (`ว33289` Google AI Studio) |
| **UI/UX, Mobile & Graphic** | **Figma (Web)**, **Canva (Web)**, **Google Stitch**, MIT App Inventor / FlutterFlow / Expo Snack, **Photopea (Web)**, Framer/Notion | ม.5/2 – ม.6/2 (Business, Pitch, Portfolio) | ม.4/1, ม.4/2, ม.6/1, ม.6/2 |
| **Database & Backend** | **SQLite Online**, **Supabase**, **dbdiagram.io / draw.io**, Python (`FastAPI`, `sqlite3`, `uvicorn`) | ม.4/2 (`Data Literacy`), ม.5/2 (`AIoT`) | ม.5/1 (`ว32293`), ม.5/2 (`Web App`) |
| **IoT & Hardware IDE** | **Wokwi (Web)**, **ViperIDE (WebSerial)**, Thonny IDE (MicroPython), Arduino IDE, Tinkercad Circuits, MQTT (Mosquitto), Node-RED/Blynk/Grafana | ม.4/1 (`KS5012`), ม.4/2 (`Maker-ESP32-Pro`), ม.5/1 (`Arduino`), ม.5/2 (`ESP32-P4`) | ม.4/2 (`KS5020 MicroPython`) |
| **DevOps, Security & PM** | **GitHub + GitHub Projects (Kanban)**, **GitHub Actions (CI/CD)**, **Vercel / Render**, **Play with Docker / Cloud Run**, **n8n Cloud / Make**, **TryHackMe / PortSwigger** | ม.6/1 – ม.6/2 (Capstone GitHub/Kanban) | ม.5/1 – ม.6/1 (Security, DevOps, Automation) |

---

## 2. สรุปชุดอุปกรณ์ฮาร์ดแวร์ทั้งหมด (1 ชุดต่อผู้เรียน 2 คน)

### ก. ฮาร์ดแวร์เฉพาะหลักสูตร `AI_next_gen_M4-6`
1. **ม.4/1 วงจรไฟฟ้า:** **Keyestudio KS5012 ESP32 Learning Kit Basic Edition** + **มัลติมิเตอร์ดิจิทัล** (จัดหาเพิ่มนอกชุด)
2. **ม.4/1 Prompt Engineer:** **ESP32-S3 DevKit** + LED + ตัวต้านทาน + Breadboard + สาย USB-C
3. **ม.4/2 ML + ม.5/1 DL (ใช้ซ้ำ 2 วิชา):** **Waveshare ESP32-S3-Touch-LCD-1.28** (จอสัมผัสวงกลม + QMI8658 6-axis IMU) + สาย USB-C Data
3. **ม.4/2 Robotic Engineer:** **NULLLAB Maker-ESP32-Pro** (ชิปขับมอเตอร์ SS6625E ในตัว) + **Red 2WD Aluminum Smart Robot Car Chassis Kit** + เซนเซอร์ Ultrasonic (HC-SR04) / IR Line Tracking + สาย PH2.0 + แบตเตอรี่ Li-ion 2S
4. **ม.5/1 Computer Vision → Arduino:** **Arduino Uno R3/Nano** + Breadboard + สายจัมเปอร์ + **Servo SG90** + **Relay 5V** + LED/220Ω + Active Buzzer + Adapter 5V 2A + เว็บแคม USB *(ถ้าคอมพ์ยังไม่มี)*
5. **ม.5/2 AIoT:** **Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5** + กล้อง **OV5647 (MIPI-CSI)** + เซนเซอร์ **3.3V/I2C** (SHT30/BME280, BH1750, SGP30, Capacitive Soil Moisture, PIR AM312) + Relay 3.3V Optocoupler + ปั๊มน้ำ/พัดลม + แบต Li-Po 3.7V MX1.25
6. **ม.6/1–6/2 Capstone Project (อุปกรณ์กลาง):** Raspberry Pi 5 (8GB) / Jetson Orin Nano + กล้อง IP/USB + LiPo 3S (3–5 ชุดกลางต่อห้อง)

### ข. ฮาร์ดแวร์เฉพาะหลักสูตร `Com_Sci_M4-6`
1. **ม.4/2 การเขียนโปรแกรมควบคุมอุปกรณ์อัจฉริยะ:** **Keyestudio KS5020 IoT Learning Kit for ESP32** (ESP32 PLUS, Breadboard 830, จอ OLED/7-Segment/8x8 Dot Matrix, 74HC595, Servo, Stepper, DC Fan, เซนเซอร์ Ultrasonic/DHT11/LM35/LDR/Flame/Sound/PIR, 4x4 Keypad, IR Remote, RFID)
2. **ม.4/2 การพัฒนาแอพฯ บนอุปกรณ์พกพา:** สมาร์ตโฟน Android/iOS สำหรับทดสอบติดตั้งแอปจริง

---

## 3. เช็กลิสต์เตรียมห้องเรียนและงบประมาณอ้างอิง
- **งบประมาณจัดซื้อ (BOQ):** ดูรายละเอียดราคาต่อชุดและงบ 15–20 ชุดได้ที่ [BOQ_Budget_Summary.md](BOQ_Budget_Summary.md)
- **รายละเอียดแยกรายวิชา:** [AI_next_gen Equipment](AI_next_gen_M4-6/Updated_Curriculum_Structure/05_Required_Equipment_and_Software.md) · [Com_Sci Equipment](Com_Sci_M4-6/Updated_Curriculum_Structure/05_Required_Equipment_and_Software.md)
