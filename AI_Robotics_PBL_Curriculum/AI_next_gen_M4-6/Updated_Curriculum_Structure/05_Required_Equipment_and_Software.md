# สรุปรายการอุปกรณ์ ฮาร์ดแวร์ และโปรแกรมที่จำเป็นต้องใช้ (13 รายวิชา — ฉบับอัปเดตรุ่นอุปกรณ์จริง)

> เอกสารสรุปสำหรับฝ่ายวิชาการ ฝ่ายพัสดุ และครูผู้สอน อัปเดตตามบอร์ดและชุดอุปกรณ์จริงที่โรงเรียนเลือกใช้ พร้อมคำแนะนำเซนเซอร์ที่เข้ากันได้ (Compatibility)

---

## 1. มาตรฐานห้องเรียนและทรัพยากรพื้นฐาน
- **คอมพิวเตอร์:** 1 เครื่องต่อผู้เรียน 1 คน พร้อมอินเทอร์เน็ตเสถียร และบัญชี Google
- **ชุดอุปกรณ์ฮาร์ดแวร์:** 1 ชุดต่อผู้เรียน 2 คน (รายวิชาปฏิบัติฮาร์ดแวร์แนะนำให้มีผู้ช่วยสอน 1 คนต่อห้อง)
- **การประมวลผล AI (ม.5/1 และ ม.6/1):** ใช้ **Google Colab (GPU)** เพื่อลดภาระการจัดซื้อคอมพิวเตอร์ที่มีการ์ดจอแยก

---

## 2. รายการแยกตามระดับชั้นและรายวิชา

### ระดับชั้นมัธยมศึกษาปีที่ 4 (6 รายวิชา)

| ภาคเรียน | รายวิชา (ผู้สอน) | โปรแกรม / แพลตฟอร์ม (Software) | ฮาร์ดแวร์ / อุปกรณ์ (Hardware) |
|---|---|---|---|
| **เทอม 1** | **Prompt Engineer** (ครู WSA - ว31285) | ChatGPT / Gemini / Claude, Google Docs / Slides, **Canva AI / Gamma / Suno / Runway**, Wokwi / Arduino IDE `[เสริม]` | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต + **ESP32-S3 DevKit + LED + ตัวต้านทาน + Breadboard + สาย USB-C** `[เสริม]` |
| **เทอม 1** | **Python for AI** (ครู WT - ครูอริสา) | Google Colab (Python 3), VS Code (ทางเลือก) | คอมพิวเตอร์ 1 เครื่องต่อคน |
| **เทอม 1** | **วงจรไฟฟ้า** (ครู WT - การงาน) | Arduino IDE / Thonny IDE (MicroPython), Tinkercad Circuits `[เสริม]` | **Keyestudio KS5012 ESP32 Learning Kit Basic Edition** (ESP32, Breadboard 830, สายจัมเปอร์, LED 5 สี×10 + RGB, ตัวต้านทาน 220Ω/1KΩ/10KΩ, ปุ่มกด×4, Potentiometer 10KΩ, Active/Passive Buzzer, Tilt Switch, LDR×3, Flame Sensor, 10K Thermistor) + **มัลติมิเตอร์** (จัดหาเพิ่มนอกชุด) |
| **เทอม 2** | **Robotic Engineer** (ครู WSA) | Thonny IDE (MicroPython) / Arduino IDE, Git/GitHub เบื้องต้น `[เสริม]` | **NULLLAB Maker-ESP32-Pro** (มีชิปขับมอเตอร์ SS6625E 4 ช่องในตัว, ช่อง PH2.0/GH1.25, ช่อง Servo 4 ช่อง, ไฟเลี้ยง 6–16V) + **Red 2WD Aluminum Smart Robot Car Chassis Kit** (โครงอะลูมิเนียม, มอเตอร์ DC 4.5–6V×2, ล้อ 60mm×2, ล้ออิสระ, รางถ่าน 4×AA) + เซนเซอร์เสริม (Ultrasonic HC-SR04, IR Line Tracking) + สาย PH2.0/แบต Li-ion 2S `[เสริม]` |
| **เทอม 2** | **Machine Learning** (ครู WSA) | Google Teachable Machine, Google Colab (`scikit-learn`, `pandas`), Arduino IDE / Thonny IDE `[เสริม]` | คอมพิวเตอร์, เว็บแคม / ไมโครโฟน + **Waveshare ESP32-S3-Touch-LCD-1.28** (ใช้ QMI8658 6-axis IMU เก็บข้อมูลท่าทาง) `[เสริม]` |
| **เทอม 2** | **Data Literacy** (ครู WT - ครูเหมัน) | Google Sheets / Microsoft Excel, Google Forms, Looker Studio `[เสริม]`, **Python (`fastapi`, `uvicorn`, `sqlite3`), Telegram/LINE/Discord Webhook** `[เสริม]` | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต |

---

### ระดับชั้นมัธยมศึกษาปีที่ 5 (4 รายวิชา)

| ภาคเรียน | รายวิชา (ผู้สอน) | โปรแกรม / แพลตฟอร์ม (Software) | ฮาร์ดแวร์ / อุปกรณ์ (Hardware) |
|---|---|---|---|
| **เทอม 1** | **Deep Learning** (ครู WSA) | Google Colab (เปิดใช้งาน GPU), TensorFlow / Keras, TFLite Micro, TensorFlow Playground | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต (บัญชี Google) + **Waveshare ESP32-S3-Touch-LCD-1.28** (รัน MNIST บนจอสัมผัส & TinyML 1D CNN) `[เสริม]` |
| **เทอม 1** | **Computer Vision** (ครู WSA) | Google Colab (GPU), OpenCV, Ultralytics YOLO, MobileNet, Streamlit / Gradio, **Python (`pyserial`), Arduino IDE** `[เสริม]` | คอมพิวเตอร์, เว็บแคม / กล้องสมาร์ตโฟน + **ชุด Arduino ควบคุมอุปกรณ์ภายนอก** (Arduino Uno R3/Nano, สาย USB, Breadboard, สายจัมเปอร์, Servo SG90, Relay 5V, LED+220Ω, Buzzer, แหล่งจ่ายไฟ 5V) `[เสริม]` |
| **เทอม 2** | **AIoT** (ครู WT - ครูสิทธิชัย) | ESP-IDF / Arduino IDE, MQTT Broker (Mosquitto), Node-RED / Blynk / Grafana, Python (`pandas`, TFLite / ESP-DL) | **Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5** (จอสัมผัส 3.5", Wi-Fi 6 + BLE 5 ผ่าน ESP32-C6, ไมค์/ลำโพง, ช่องกล้อง MIPI-CSI, MicroSD, ช่องแบต MX1.25) + กล้อง **OV5647 (MIPI-CSI)** + เซนเซอร์ 3.3V/I2C ที่แนะนำด้านล่าง + รีเลย์ 3.3V / ปั๊มน้ำ / พัดลม |
| **เทอม 2** | **AI for Business** (ครู WSA) | Google Workspace, Canva, Miro / FigJam `[เสริม]`, **n8n (Self-hosted Docker / n8n Cloud) + Google Gemini API (Credential ครู) + Telegram/Discord** `[เสริม n8n]` | คอมพิวเตอร์, อุปกรณ์บันทึกเสียง/จดบันทึกสำหรับสัมภาษณ์ผู้ใช้ |

---

### ระดับชั้นมัธยมศึกษาปีที่ 6 (3 รายวิชา)

| ภาคเรียน | รายวิชา (ผู้สอน) | โปรแกรม / แพลตฟอร์ม (Software) | ฮาร์ดแวร์ / อุปกรณ์ (Hardware) |
|---|---|---|---|
| **เทอม 1** | **IS 1: AI Next Gen & Professional Skills** (ครู WT - ครูสิทธิชัย) | **Google Colab (สร้างและฝึก Model AI)**, Google Workspace, GitHub / LinkedIn Profile | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต (บัญชี Google) |
| **เทอม 1** | **Capstone Project** (ครู WSA) | GitHub, Trello / Notion (Kanban), Google Colab / IDE และซอฟต์แวร์ตามโจทย์ของทีม | ชุดอุปกรณ์ฮาร์ดแวร์ เซนเซอร์ และบอร์ดประมวลผลตามโครงงานของแต่ละทีม |
| **เทอม 2** | **IS 2: Entrepreneur** (ครู WSA) | Canva / Google Slides / PowerPoint, เครื่องมือทำเว็บพอร์ตโฟลิโอ (GitHub Pages / Notion / Google Sites / Canva) | ต้นแบบ Capstone Project ฉบับสมบูรณ์สำหรับทดสอบและสาธิตสด (Live Demo) |

---

## 3. สรุปชุดเรียนรู้ (UP SKILL Learning Kits)

| ลำดับ | ชื่อชุดเรียนรู้ | วิชา / ชั้นที่ใช้ | อุปกรณ์ในชุด |
| :---: | :--- | :--- | :--- |
| **1** | **UP SKILL PromptSpark: ESP32-S3 Starter Kit** | Prompt Engineer (ม.4/1) | ESP32-S3 DevKit + LED + ตัวต้านทาน + Breadboard + สายจัมเปอร์ + สาย USB-C |
| **2** | **UP SKILL SparkLab: Circuit & Sensor Kit** | วงจรไฟฟ้า (ม.4/1) | Keyestudio KS5012 ESP32 Learning Kit Basic Edition (ESP32, Breadboard 830, สายจัมเปอร์, LED 5 สี+RGB, ตัวต้านทาน, ปุ่มกด, Potentiometer, Buzzer, Tilt, LDR, Flame, Thermistor) + มัลติมิเตอร์ + สาย USB สำรอง |
| **3** | **UP SKILL TinyAI Orb: Edge & Gesture Kit** | Machine Learning (ม.4/2) · Deep Learning (ม.5/1) | Waveshare ESP32-S3-Touch-LCD-1.28 (จอสัมผัสวงกลม 1.28", QMI8658 6-axis IMU) + สาย USB-C Data |
| **4** | **UP SKILL RoboDrive Pro: 2WD AI Rover Kit** | Robotic Engineer (ม.4/2) | NULLLAB Maker-ESP32-Pro (ไดรเวอร์มอเตอร์ SS6625E ในตัว) + Red 2WD Aluminum Smart Robot Car Chassis Kit + Ultrasonic HC-SR04 + IR Line Tracking + สาย PH2.0 + แบตเตอรี่ Li-ion 2S (7.4V) |
| **5** | **UP SKILL VisionAct: Smart Vision & Control Kit** | Computer Vision (ม.5/1) | เว็บแคม + ชุด Arduino ควบคุมอุปกรณ์ภายนอก (Arduino Uno R3/Nano, สาย USB, Breadboard, สายจัมเปอร์, Servo SG90, Relay 5V, LED+220Ω, Buzzer, แหล่งจ่ายไฟ 5V) |
| **6** | **UP SKILL NexCore P4: AIoT & Edge Vision Hub** | AIoT (ม.5/2) · ต่อยอด Capstone (ม.6/1) | Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5 + กล้อง OV5647 (MIPI-CSI) + เซนเซอร์ 3.3V/I2C (SHT30/BME280, BH1750, SGP30/CCS811, PIR AM312, Capacitive Soil Moisture, DS18B20) + Relay 3.3V / ปั๊มน้ำ / พัดลม + แบต Li-Po 3.7V MX1.25 |

---

## 4. คำแนะนำเชิงเทคนิคและเซนเซอร์ที่เข้ากันได้ (Compatibility Guide)

### ก. วิชา วงจรไฟฟ้า (ม.4/1): Keyestudio KS5012
- **จุดแข็ง:** อุปกรณ์พื้นฐานครบมากสำหรับสอนกฎของโอห์ม, Breadboard, LED, ปุ่มกด, Buzzer, LDR และ Thermistor (ไม่ต้องซื้อแยก)
- **สิ่งที่ต้องจัดซื้อเพิ่ม:** **มัลติมิเตอร์** (ในชุด KS5012 ไม่มีให้) และสาย USB Type-C/Micro-USB สำรอง

### ข. วิชา Robotic Engineer (ม.4/2): Maker-ESP32-Pro + Red 2WD Aluminum Chassis
- **ไม่ต้องซื้อไดรเวอร์มอเตอร์แยก:** บอร์ด Maker-ESP32-Pro มีชิปขับมอเตอร์ **SS6625E** ในตัว (ขับได้ 4 ช่อง สูงสุด 3A/ช่อง) พร้อมช่องต่อ **Servo 4 ช่อง** (GPIO 25, 26, 32, 33) และสวิตช์เลือกโหมด Motor/IO
- **จุดที่ต้องเตรียมเพิ่ม (สำคัญ):**
  1. **หัวต่อสาย PH2.0:** มอเตอร์ในชุด Red 2WD เป็นสายเปลือย แต่บอร์ด Maker-ESP32-Pro ใช้ขั้วต่อ **PH2.0** จึงต้องเตรียมสายหัวต่อ PH2.0 สำหรับบัดกรี/ย้ำเข้ากับมอเตอร์
  2. **แหล่งจ่ายไฟ:** รางถ่าน 4×AA (6V) ในชุดอยู่ตรงขอบล่างของแรงดันรับเข้าบอร์ด (6–16V) แนะนำใช้ **แบตเตอรี่ Li-ion 2S (7.4V)** พร้อมหัว DC Jack 5.5×2.1mm เพื่อให้ขับมอเตอร์และ ESP32 ได้เสถียร
  3. **เซนเซอร์สำหรับภารกิจหุ่นยนต์:** จัดหา **Ultrasonic (HC-SR04 หรือรุ่น 3.3V)** และ **IR Line Tracking Module** เพิ่มเติม

### ค. วิชา AIoT (ม.5/2): คำแนะนำเซนเซอร์สำหรับ Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5
บอร์ด **Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5** ใช้ระบบไฟลอจิก **3.3V** และมีการจองขา GPIO ภายในไว้สำหรับจอภาพ (SPI), ระบบสัมผัส (I2C: GPIO 7 SDA / GPIO 8 SCL), PMIC (AXP2101), เสียง (ES8311), SDIO (Wi-Fi C6 / MicroSD) และกล้อง (MIPI-CSI) ดังนั้น **แนะนำให้ใช้เซนเซอร์แบบ I2C และโมดูล 3.3V** เพื่อประหยัดขาและป้องกันปัญหาแรงดันเกิน:

| กลุ่มงาน (Smart System) | เซนเซอร์ / อุปกรณ์ที่แนะนำ | การเชื่อมต่อ / เหตุผลที่แนะนำ |
|---|---|---|
| **Smart Classroom / Environment** | **SHT30** หรือ **BME280** (อุณหภูมิ, ความชื้น, ความกดอากาศ) | **I2C (3.3V)** — แม่นยำกว่า DHT11 และใช้สายสัญญาณร่วมกับบัส I2C ได้ |
| | **BH1750** (วัดความเข้มแสง Lux) | **I2C (3.3V)** — อ่านค่าเป็น Lux ได้ตรง ไม่ต้องแปลง Analog |
| | **SGP30** หรือ **CCS811** (วัดคุณภาพอากาศ eCO2 / TVOC) | **I2C (3.3V)** — เหมาะกับโครงงานคุณภาพอากาศในห้องเรียน |
| | **PIR Motion Sensor รุ่น AM312** (ตรวจจับคน) | **Digital 3.3V** — ใช้ไฟ 3.3V โดยตรง (ต่างจาก HC-SR501 ที่มักต้องใช้ 5V) |
| **Smart Farm** | **Capacitive Soil Moisture Sensor v1.2/v2.0** | **Analog (3.3V)** — ทนการกัดกร่อน ไม่เป็นสนิมเหมือนแบบขั้วโลหะ |
| | **DS18B20** (วัดอุณหภูมิดิน/น้ำ แบบกันน้ำ) | **1-Wire (3.3V)** พร้อมตัวต้านทาน Pull-up 4.7kΩ |
| **Actuator (สั่งงานอุปกรณ์)** | **Relay Module 3.3V (แบบมี Optocoupler)** + ปั๊มน้ำ DC 5V/12V หรือพัดลม | ใช้ Relay ที่รองรับทริกเกอร์ **3.3V** เพื่อความปลอดภัยของขา GPIO บน ESP32-P4 |
| **Vision & Voice Edge AI** | **กล้อง OV5647 (5MP MIPI-CSI)** + ไมโครโฟน/ลำโพงที่มีบนบอร์ด | เสียบเข้าพอร์ต MIPI-CSI บนบอร์ดได้ทันที ใช้ร่วมกับจอสัมผัส 3.5" สร้างระบบ AIoT Edge Vision/Voice โดยไม่ต้องซื้อ ESP32-CAM แยก |
| **พลังงานพกพา** | **แบตเตอรี่ Li-Po 3.7V** หัวต่อ **MX1.25 2-Pin** | เสียบเข้าขั้วแบตบนบอร์ดได้ทันที (มี IC จัดการชาร์จ AXP2101 ในตัว) |
