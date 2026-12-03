# โครงสร้างหลักสูตร AI & Robotics (ฉบับปรับปรุงใหม่) ม.4 – ม.6

> เอกสารฉบับนี้รวบรวมโครงสร้างหลักสูตรที่ปรับปรุงใหม่โดยแบ่งเป็น **13 รายวิชาเพิ่มเติม** ตลอด 6 ภาคเรียน พร้อมระบุผู้รับผิดชอบการสอน (**ครู WSA** และ **ครู WT**) ครบทั้ง 6 หัวข้อสำคัญ: พื้นฐานที่ต้องมี, โปรแกรมที่ต้องใช้, เนื้อหาคอร์ส, Intro/ประชาสัมพันธ์และเส้นทางเรียนต่อ, Outcome แต่ละชั้นปี, และคำอธิบายรายวิชา + โครงสร้าง + ผลการเรียนรู้

---

## 1. ภาพรวมโครงสร้างรายวิชาใหม่ (ม.4 – ม.6)

| ชั้นปี / ภาคเรียน | รายวิชา | ทีมผู้สอน / ครูผู้รับผิดชอบ | บทบาทในเส้นทางเรียนรู้ |
|---|---|---|---|
| **ม.4 เทอม 1** | 1. **Prompt Engineer** | ครู WSA | ใช้ Generative AI อย่างมีประสิทธิภาพ รู้เท่าทัน และมีจริยธรรม |
| **ม.4 เทอม 1** | 2. **Python for AI** | ครู WT (**ครูอริสา**) | ปูพื้นฐานการเขียนโปรแกรม Python สำหรับงานข้อมูลและ AI |
| **ม.4 เทอม 1** | 3. **วงจรไฟฟ้า** | ครู WT (**การงาน**) | ปูพื้นฐานไฟฟ้า อิเล็กทรอนิกส์ เบื้องต้น และการใช้เซนเซอร์ก่อนต่อยอดสู่หุ่นยนต์ |
| **ม.4 เทอม 2** | 4. **Robotic Engineer** | ครู WSA | ผสาน Python (MicroPython) + วงจรไฟฟ้า สร้างและควบคุมหุ่นยนต์ |
| **ม.4 เทอม 2** | 5. **Machine Learning** | ครู WSA | เข้าใจหลักการ AI และฝึกสร้างโมเดล ML จากข้อมูลจริง |
| **ม.4 เทอม 2** | 6. **Data Literacy** | ครู WT (**ครูเหมัน**) | การอ่าน ทำความสะอาด วิเคราะห์สถิติ และเล่าเรื่องด้วยข้อมูล |
| **ม.5 เทอม 1** | 7. **Deep Learning** | ครู WSA | โครงข่ายประสาทเทียม, CNN และ Transfer Learning |
| **ม.5 เทอม 1** | 8. **Computer Vision** | ครู WSA | ประมวลผลภาพ (OpenCV), เก็บชุดข้อมูลภาพ, Object Detection (YOLO) |
| **ม.5 เทอม 2** | 9. **AIoT** | ครู WT (**ครูสิทธิชัย**) | เชื่อมต่อฮาร์ดแวร์ ESP32 + Cloud/MQTT + AI ควบคุมระบบอัจฉริยะ |
| **ม.5 เทอม 2** | 10. **AI for Business** | ครู WSA | วิเคราะห์โจทย์ธุรกิจด้วย AI และ Design Thinking เตรียมพร้อมก่อนทำ Capstone |
| **ม.6 เทอม 1** | 11. **IS 1 (AI Next Gen & Professional Skills)** | ครู WT (**ครูสิทธิชัย**) | เทคโนโลยี AI ยุคใหม่ ทักษะการทำงานเป็นทีม การสื่อสาร และเตรียมความพร้อมศึกษาต่อ |
| **ม.6 เทอม 1** | 12. **Capstone Project** | ครู WSA | วางแผน ออกแบบ และพัฒนาโครงงานนวัตกรรม AI/Robotics เชิงลึก |
| **ม.6 เทอม 2** | 13. **IS 2 (Entrepreneur)** | ครู WSA | พัฒนาโมเดลธุรกิจ การ Pitching ปิดโครงงานสมบูรณ์ และจัดทำ Portfolio |

> **หมายเหตุการสอนคู่ขนาน (Co-Teaching Sync):** ทุกวิชาเรียน **40 ชั่วโมง (1.0 หน่วยกิต)** โดยจัดลำดับเนื้อหาให้สอนเชื่อมโยงกัน 2 คู่หลัก ได้แก่ **ม.4/2: Data Literacy ↔ Machine Learning** (ส่งต่อ CSV/SQLite และเชื่อมโมเดลเข้า FastAPI) และ **ม.5/1: Deep Learning ↔ Computer Vision** (เตรียมภาพ OpenCV/Dataset คู่กับการฝึก CNN/MobileNet และ Deploy จริง) — ดูตาราง Sync Map ได้ใน [01_Course_Contents_and_Schedule.md](01_Course_Contents_and_Schedule.md)

---

## 2. Intro / ประชาสัมพันธ์หลักสูตร & เรียนต่ออะไรได้บ้าง

### ทำไมต้องเรียนหลักสูตร AI & Robotics?
หลักสูตรนี้ถูกออกแบบมาเพื่อปั้นผู้เรียนสายเทคโนโลยีและนวัตกรรมแบบ **ลงมือทำจริง (Project-Based Learning)** ตั้งแต่มัธยมศึกษาปีที่ 4 โดย **ไม่จำเป็นต้องมีพื้นฐานเขียนโปรแกรมหรือต่อวงจรมาก่อน** ผู้เรียนจะได้เรียนรู้ครบวงจรตั้งแต่:
1. **การสื่อสารกับ AI และเขียนโค้ด (ม.4):** ใช้ AI ช่วยคิด วิเคราะห์ข้อมูล เขียน Python และต่อวงจรไฟฟ้า
2. **การสร้างหุ่นยนต์และระบบมองเห็นของ AI (ม.4–ม.5):** สร้างหุ่นยนต์ที่หลบสิ่งกีดขวางได้ ฝึก AI ให้มองเห็นและแยกแยะภาพ และเชื่อมต่ออุปกรณ์อัจฉริยะผ่านอินเทอร์เน็ต (AIoT)
3. **การสร้างนวัตกรรมและผู้ประกอบการ (ม.5–ม.6):** นำเทคโนโลยี AI มาแก้ปัญหาธุรกิจจริง พัฒนา **Capstone Project** ของตัวเอง พร้อมทักษะการ Pitching และ Portfolio ที่แข็งแกร่งสำหรับยื่นเข้ามหาวิทยาลัย (TCAS รอบ 1 Portfolio) หรือต่อยอดสู่เวทีประกวดระดับประเทศ

### จุดเด่นของหลักสูตร
- เรียนรู้กับทีมครูผู้เชี่ยวชาญเฉพาะทาง (**ครู WSA** ด้าน AI/Robotics/Entrepreneurship และ **ครู WT** ด้าน Python/การงานฯ-วงจร/Data/AIoT/IS)
- ทุกคาบเน้นการลงมือปฏิบัติจริง ได้ชิ้นงานจับต้องได้ทุกภาคเรียน
- มีผลงานระดับ Capstone Project และแฟ้มสะสมผลงาน (Portfolio) พร้อมใช้สมัครเรียนต่อตั้งแต่จบ ม.6 เทอม 1–2

### เรียนจบหลักสูตรนี้แล้ว เรียนต่ออะไรได้บ้าง?
| กลุ่มคณะ / สาขาวิชา (ระดับอุดมศึกษา) | สายอาชีพในอนาคต |
|---|---|
| **วิศวกรรมศาสตร์:** วิศวกรรมคอมพิวเตอร์, วิศวกรรมปัญญาประดิษฐ์ (AI), วิศวกรรมหุ่นยนต์และระบบอัตโนมัติ (Robotics & Automation), วิศวกรรมไฟฟ้า/อิเล็กทรอนิกส์, วิศวกรรมเมคคาทรอนิกส์ | AI Engineer, Robotics Engineer, Embedded / IoT Systems Engineer, Automation Engineer |
| **วิทยาศาสตร์และเทคโนโลยีสารสนเทศ:** วิทยาการคอมพิวเตอร์ (CS), วิทยาศาสตร์ข้อมูลและการวิเคราะห์ (Data Science), เทคโนโลยีสารสนเทศ (IT), นวัตกรรมดิจิทัล | Data Scientist, Data Analyst, Machine Learning Engineer, Computer Vision Engineer, Software Developer |
| **บริหารธุรกิจและนวัตกรรม:** บริหารธุรกิจเทคโนโลยี (Tech Business), การเป็นผู้ประกอบการ (Entrepreneurship), นวัตกรรมและการจัดการดิจิทัล, พาณิชยศาสตร์และการบัญชี (สาย Business Analytics) | Tech Startup Founder, AI Product Manager, Business Analyst, Digital Transformation Consultant |
| **สหวิทยาการสมัยใหม่:** เทคโนโลยีการเกษตรอัจฉริยะ (Smart Agriculture), เทคโนโลยีทางการแพทย์ (HealthTech / Biomedical Engineering), สถาปัตยกรรมและเมืองอัจฉริยะ | Smart Systems Specialist, AI Solutions Architect, EdTech / AgriTech Innovator |

---

## 3. พื้นฐานที่ต้องมี (Prerequisites)

### พื้นฐานก่อนเข้าเรียน ม.4 เทอม 1
- **ด้านวิชาการ:** คณิตศาสตร์ระดับ ม.ต้น (ร้อยละ, สมการพื้นฐาน, กราฟเบื้องต้น), ภาษาอังกฤษพื้นฐานสำหรับอ่านคำสั่งโปรแกรมเบื้องต้น
- **ด้านทักษะดิจิทัล:** การใช้งานคอมพิวเตอร์ เบราว์เซอร์ อีเมล และการพิมพ์สัมผัสเบื้องต้น
- **ด้านการเขียนโปรแกรม/อิเล็กทรอนิกส์:** **ไม่จำเป็นต้องมีพื้นฐานมาก่อน** (เริ่มสอนจากศูนย์)

### ความเชื่อมโยงพื้นฐานระหว่างชั้นปี (Prerequisite Map)
| รายวิชา / ชั้นปี | พื้นฐานที่ต้องผ่านมาก่อน |
|---|---|
| **ม.4 เทอม 2: Robotic Engineer** | ต้องผ่าน **Python for AI** (ตัวแปร, เงื่อนไข, ลูป, ฟังก์ชัน) และ **วงจรไฟฟ้า** (กฎของโอห์ม, Breadboard, LED/ปุ่ม/เซนเซอร์พื้นฐาน) จาก ม.4 เทอม 1 |
| **ม.4 เทอม 2: Machine Learning** | ต้องผ่าน **Prompt Engineer** และ **Python for AI** เบื้องต้น |
| **ม.5 เทอม 1: Deep Learning & Computer Vision** | ต้องผ่าน **Python for AI**, **Data Literacy** และ **Machine Learning** จาก ม.4 |
| **ม.5 เทอม 2: AIoT** | ต้องผ่าน **วงจรไฟฟ้า** + **Robotic Engineer** (การใช้ ESP32/MicroPython) และ **Machine Learning / Deep Learning** |
| **ม.5 เทอม 2: AI for Business** | ต้องผ่านพื้นฐาน AI จาก ม.4 และ ม.5 เทอม 1 เพื่อประเมินความเป็นไปได้ของเทคโนโลยีกับโจทย์ธุรกิจ |
| **ม.6 เทอม 1: Capstone Project** | ต้องผ่าน **AI for Business** (โจทย์/Business Model/Design Thinking) และทักษะเทคนิคจาก ม.4–ม.5 |
| **ม.6 เทอม 2: IS 2 (Entrepreneur)** | ต้องผ่าน **Capstone Project** (ต้นแบบระบบ) และ **IS 1** (ทักษะสื่อสาร/การทำงานเป็นทีม) จาก ม.6 เทอม 1 |

---

## 4. โปรแกรมและอุปกรณ์ที่ต้องใช้

| ระดับ / รายวิชา | ซอฟต์แวร์ / แพลตฟอร์ม (Software & Tools) | ฮาร์ดแวร์ / อุปกรณ์ (Hardware) |
|---|---|---|
| **ม.4/1: Prompt Engineer** | ChatGPT / Gemini / Claude, Google Docs / Slides, **Canva AI / Gamma / Suno / Runway (ผลิตสื่อ AI)** `[เสริม]`, Wokwi / Arduino IDE `[เสริม]` | คอมพิวเตอร์ / แท็บเล็ตเชื่อมต่ออินเทอร์เน็ต, **Waveshare ESP32-S3-Touch-LCD-1.28 + สาย USB-C Data** `[เสริม]` |
| **ม.4/1: Python for AI** | Google Colab (Python 3), VS Code (ทางเลือก) | คอมพิวเตอร์ 1 เครื่องต่อคน |
| **ม.4/1: วงจรไฟฟ้า** | Arduino IDE / Thonny IDE (MicroPython), Tinkercad Circuits `[เสริม]` | **Keyestudio KS5012 ESP32 Learning Kit Basic Edition** (ESP32, Breadboard 830, LED 5 สี+RGB, ตัวต้านทาน, ปุ่ม, Potentiometer, Buzzer, LDR, Thermistor, Flame Sensor, Tilt Switch) + มัลติมิเตอร์ (จัดหาเพิ่ม) |
| **ม.4/2: Robotic Engineer** | Thonny IDE (MicroPython) / Arduino IDE, Git/GitHub เบื้องต้น `[เสริม]` | **NULLLAB Maker-ESP32-Pro** (มีไดรเวอร์มอเตอร์ SS6625E ในตัว) + **Red 2WD Aluminum Smart Robot Car Chassis Kit** + เซนเซอร์ (Ultrasonic HC-SR04, IR Line Tracking) + สาย PH2.0 / แบตเตอรี่ Li-ion 2S `[เสริม]` |
| **ม.4/2: Machine Learning** | Google Teachable Machine, Google Colab (scikit-learn, pandas), Arduino IDE `[เสริม]` | เว็บแคม / ไมโครโฟน + **Waveshare ESP32-S3-Touch-LCD-1.28** (QMI8658 IMU เก็บข้อมูลท่าทาง) `[เสริม]` |
| **ม.4/2: Data Literacy** | Google Sheets / Microsoft Excel, Google Forms, Looker Studio `[เสริม]`, **Python (FastAPI, SQLite), Telegram/LINE/Discord Webhook** `[เสริม]` | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต |
| **ม.5/1: Deep Learning** | Google Colab (เปิดใช้งาน GPU), TensorFlow / Keras, TFLite Micro, TensorFlow Playground | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต (บัญชี Google) + **Waveshare ESP32-S3-Touch-LCD-1.28** (MNIST จอสัมผัส / TinyML) `[เสริม]` |
| **ม.5/1: Computer Vision** | Google Colab (GPU), OpenCV, Ultralytics YOLO, MobileNet, Streamlit / Gradio, **Python `pyserial` + Arduino IDE** `[เสริม]` | เว็บแคม / กล้องสมาร์ตโฟน + **บอร์ด Arduino Uno R3 (หรือ Nano), Breadboard, สายจัมเปอร์, Servo (SG90), Relay 5V, LED/ตัวต้านทาน 220Ω, Buzzer, แหล่งจ่ายไฟ 5V** `[เสริม]` |
| **ม.5/2: AIoT** | ESP-IDF / Arduino IDE, MQTT Broker (Mosquitto), Node-RED / Blynk / Grafana, Python (pandas, TFLite) | **Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5** (จอสัมผัส 3.5", Wi-Fi 6, ไมค์/ลำโพง) + กล้อง OV5647 (MIPI-CSI) + เซนเซอร์ 3.3V/I2C (SHT30/BME280, BH1750, SGP30, Capacitive Soil Moisture, PIR AM312) + รีเลย์ 3.3V / ปั๊มน้ำ / พัดลม |
| **ม.5/2: AI for Business** | Google Workspace, Canva, Miro / FigJam (สำหรับ Canvas & Design Thinking) `[เสริม]`, **n8n (Workflow Automation) + Google Gemini API + Telegram/Discord** `[เสริม n8n]` | คอมพิวเตอร์ / อุปกรณ์สำหรับสัมภาษณ์ผู้ใช้ |
| **ม.6/1: IS 1 (AI Next Gen & Prof. Skills)** | **Google Colab (สร้างและฝึก Model AI)**, Google Workspace, LinkedIn / GitHub Profile | คอมพิวเตอร์เชื่อมต่ออินเทอร์เน็ต (บัญชี Google) |
| **ม.6/1: Capstone Project** | GitHub, Trello / Notion (Kanban), Google Colab / IDE และเครื่องมือตามโจทย์ทีม | ชุดอุปกรณ์ฮาร์ดแวร์/เซนเซอร์/บอร์ดประมวลผลตามโครงงานของแต่ละทีม |
| **ม.6/2: IS 2 (Entrepreneur)** | Canva / Google Slides / PowerPoint, เครื่องมือสร้างเว็บพอร์ตโฟลิโอ (เช่น GitHub Pages / Notion / Google Sites / Canva) | ต้นแบบ Capstone Project ฉบับสมบูรณ์สำหรับสาธิตสด |

---

## 5. Outcome แต่ละชั้นปี (Grade-Level Learning Outcomes)

### มัธยมศึกษาปีที่ 4: "Foundation Builder" (ผู้สร้างพื้นฐานดิจิทัล AI และหุ่นยนต์)
เมื่อจบชั้น ม.4 ผู้เรียนสามารถ:
1. สื่อสารและสั่งงาน Generative AI ด้วยเทคนิค Prompt Engineering อย่างมีวิจารณญาณและตระหนักถึงจริยธรรม AI
2. เขียนโปรแกรมภาษา Python เพื่อแก้ปัญหา วิเคราะห์ข้อมูลเบื้องต้น และต่อยอดเป็น MicroPython ควบคุมฮาร์ดแวร์ได้
3. อ่านแบบวงจร ต่อวงจรไฟฟ้าเบื้องต้นบน Breadboard ใช้มัลติมิเตอร์วัดค่า และประกอบหุ่นยนต์ที่รับรู้ผ่านเซนเซอร์และเคลื่อนที่ได้
4. จัดการทำความสะอาดข้อมูล วิเคราะห์สถิติพื้นฐาน นำเสนอด้วยกราฟ และสร้างโมเดล Machine Learning อย่างง่าย (Teachable Machine / scikit-learn) ได้
- **ผลงานเด่นประจำปี:** โปรแกรมวิเคราะห์ข้อมูลด้วย Python, ชุดข้อมูลของห้องเรียน, หุ่นยนต์/อุปกรณ์อัจฉริยะต้นแบบ 1 ชิ้น

### มัธยมศึกษาปีที่ 5: "Intelligent System Creator" (ผู้สร้างระบบ AI อัจฉริยะและ AIoT)
เมื่อจบชั้น ม.5 ผู้เรียนสามารถ:
1. ออกแบบและฝึกโมเดล Deep Learning (CNN และ Transfer Learning) รวมถึงประมวลผลภาพและตรวจจับวัตถุด้วย OpenCV และ YOLO ได้
2. เก็บและจัดการชุดข้อมูลภาพและข้อมูลอนุกรมเวลาจากเซนเซอร์ รวมถึงประเมินและปรับปรุงประสิทธิภาพโมเดลได้
3. เชื่อมต่อระบบฮาร์ดแวร์ ESP32 กับเครือข่าย (Wi-Fi/MQTT) แดชบอร์ด และโมเดล AI (Cloud/Edge) พร้อมกลไกความปลอดภัย (Fail-Safe) เป็นระบบ Smart System ครบวงจรได้
4. วิเคราะห์ปัญหาธุรกิจด้วยแนวคิด AI for Business และ Design Thinking เพื่อนำไปสู่โจทย์โครงงานนวัตกรรมได้
- **ผลงานเด่นประจำปี:** ระบบ AI จำแนกภาพใช้งานจริง, ระบบ AIoT (Smart Farm / Smart Classroom / Smart Environment), และข้อเสนอโจทย์นวัตกรรมธุรกิจ

### มัธยมศึกษาปีที่ 6: "AI Innovator & Future Entrepreneur" (นวัตกรและผู้ประกอบการ AI แห่งอนาคต)
เมื่อจบชั้น ม.6 ผู้เรียนสามารถ:
1. ประยุกต์ใช้เครื่องมือ AI ยุคใหม่ (AI Next Gen) ร่วมกับทักษะวิชาชีพ การบริหารจัดการเวลา การสื่อสารเชิงเทคนิค และการทำงานเป็นทีมได้อย่างมืออาชีพ
2. วางแผน พัฒนา ทดสอบกับผู้ใช้จริง และส่งมอบโครงงาน **Capstone Project** ที่แก้ปัญหาจริงได้อย่างครบวงจรและเสถียร
3. แปลงโครงงานเทคโนโลยีให้เป็นโมเดลธุรกิจ (Lean Canvas, ต้นทุน-จุดคุ้มทุน, กฎหมาย PDPA/ทรัพย์สินทางปัญญาเบื้องต้น) และนำเสนอ (Pitching) ต่อคณะกรรมการได้อย่างน่าเชื่อถือ
4. จัดทำ Portfolio ผลงานระดับมืออาชีพพร้อมสำหรับการยื่นศึกษาต่อ (TCAS) หรือการแข่งขันนวัตกรรม
- **ผลงานเด่นประจำปี:** Capstone Project ฉบับสมบูรณ์พร้อมคู่มือ/โค้ดบน GitHub, แผนธุรกิจและ Pitch Deck, และ Portfolio ส่วนบุคคล

---

## 6. เอกสารที่เกี่ยวข้องในชุดหลักสูตร
- [01_Course_Contents_and_Schedule.md](01_Course_Contents_and_Schedule.md) — เนื้อหาคอร์ส 13 วิชา & แผนสอนคู่ขนาน (Sync Map)
- [02_Course_Descriptions_M4.md](02_Course_Descriptions_M4.md) · [03_Course_Descriptions_M5.md](03_Course_Descriptions_M5.md) · [04_Course_Descriptions_M6.md](04_Course_Descriptions_M6.md) — คำอธิบายรายวิชาและโครงสร้าง ม.4–ม.6
- [05_Required_Equipment_and_Software.md](05_Required_Equipment_and_Software.md) — อุปกรณ์ ฮาร์ดแวร์ และโปรแกรม
- [06_Classroom_Infrastructure_Guide.md](06_Classroom_Infrastructure_Guide.md) — แนวทางพัฒนาห้องเรียนและเครือข่าย
- [07_Career_Paths_and_Capabilities.md](07_Career_Paths_and_Capabilities.md) — เส้นทางอาชีพและสมรรถนะผู้สำเร็จการศึกษา
- [WorkShop.md](WorkShop.md) — แผน Workshop ปิดเทอมและค่าย 3 วัน 2 คืน (ล่วงหน้า 3 ปี)
- [Form_01_Prompt_Engineer.md](Form_01_Prompt_Engineer.md) — แบบฟอร์มโครงการสอนโรงเรียนวชิรธรรมสาธิต
- [สารบัญแผนการสอนรายคาบ (520 คาบ)](../README.md)
