# เนื้อหาคอร์ส (Course Outline) หลักสูตรปรับปรุงใหม่ — 13 รายวิชา

> แบ่งตามระดับชั้นและภาคเรียน พร้อมระบุผู้สอน (**ครู WSA** / **ครู WT**) ขอบเขตเนื้อหาหลัก และชิ้นงานปลายวิชา

---

## มัธยมศึกษาปีที่ 4 ภาคเรียนที่ 1 (3 รายวิชา)

### 1. Prompt Engineer (ครู WSA — ว31285 · 40 ชม. / 1.0 นก.)
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: **AI Literacy** & รู้จัก AI, Generative AI, การทำงานของ LLM และข้อจำกัด (Hallucination)
  - หน่วยที่ 2: โครงสร้าง Prompt 5 องค์ประกอบ (Role, Context, Task, Format, Constraint) และเทคนิคขั้นสูง (Few-shot, Chain-of-Thought, Self-Verification, Fact-checking)
  - หน่วยที่ 3: **Structured Prompt (JSON/Workflow)**, **Generative AI สำหรับผลิตสื่อ** (ภาพ, เสียง, วิดีโอ, สไลด์) และ **Prompt-to-ESP32-S3 (Vibe Coding & JSON Output)** `[เสริม]`
  - หน่วยที่ 4: **AI Ethics** (อคติข้อมูล, PDPA เบื้องต้น, ลิขสิทธิ์, Deepfake) และการจัดทำ Prompt Library + AI Use Policy
- **ชิ้นงานหลัก:** คลัง Prompt ส่วนบุคคล + ชุดสื่อดิจิทัล + ต้นแบบ **ESP32-S3 สั่งงานด้วย Prompt/JSON** + กติกาการใช้ AI ของห้องเรียน

### 2. Python for AI (ครู WT — ครูอริสา)
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ตั้งค่า Google Colab, `print()`, ตัวแปร, ชนิดข้อมูล, `input()`, ตัวดำเนินการ, f-string
  - หน่วยที่ 2: โครงสร้างควบคุม (เงื่อนไข `if/elif/else`, ลูป `for/while` และ `range`)
  - หน่วยที่ 3: โครงสร้างข้อมูลและฟังก์ชัน (`list`, `dict`, `def/parameter/return`)
  - หน่วยที่ 4: การจัดการข้อมูลและดีบัก (อ่าน CSV ด้วย `pandas` เบื้องต้น, วาดกราฟด้วย `matplotlib`, การอ่าน Error และดีบักร่วมกับ AI)
- **ชิ้นงานหลัก:** โปรแกรม Python ใช้งานจริง 1 ชิ้น (เช่น โปรแกรมคำนวณค่าใช้จ่าย/วิเคราะห์ข้อมูลเบื้องต้น)

### 3. วงจรไฟฟ้า (ครู WT — การงานอาชีพ · 40 ชม. / 1.0 นก.)
- **ชุดอุปกรณ์หลัก:** Keyestudio KS5012 ESP32 Learning Kit Basic Edition + มัลติมิเตอร์
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ความปลอดภัยทางไฟฟ้า, กฎของโอห์ม และ **การใช้มัลติมิเตอร์วัดค่าแรงดัน กระแส ความต้านทานอย่างละเอียด**
  - หน่วยที่ 2: **การจำลองวงจรด้วย Tinkercad Circuits** `[เสริม]` ควบคู่กับการต่ออุปกรณ์ชุด KS5012 (ตัวต้านทาน 220Ω/1KΩ/10KΩ, LED 5 สี & RGB, ปุ่มกด, Breadboard 830)
  - หน่วยที่ 3: บอร์ด ESP32, ขา GPIO, Digital I/O (ไฟจราจร, Buzzer, Tilt Switch) และ Analog/PWM (Potentiometer 10KΩ, หรี่ไฟ RGB)
  - หน่วยที่ 4: การเชื่อมต่อและอ่านค่าเซนเซอร์ในชุด (LDR แสง, 10K Thermistor อุณหภูมิ, Flame Sensor ตรวจจับเปลวไฟ)
- **ชิ้นงานหลัก:** แบบจำลองวงจร Tinkercad + ต้นแบบวงจรไฟและระบบเตือนภัยอัจฉริยะจากชุด KS5012

---

## มัธยมศึกษาปีที่ 4 ภาคเรียนที่ 2 (3 รายวิชา)

### 4. Robotic Engineer (ครู WSA)
- **ชุดอุปกรณ์หลัก:** NULLLAB Maker-ESP32-Pro + Red 2WD Aluminum Smart Robot Car Chassis Kit
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ส่วนประกอบหุ่นยนต์, โครงสร้างบอร์ด Maker-ESP32-Pro (ชิปขับมอเตอร์ SS6625E ในตัว, ช่อง PH2.0/GH1.25, สวิตช์ Motor/IO, ช่อง Servo)
  - หน่วยที่ 2: การประกอบแชสซีอะลูมิเนียม 2WD, มอเตอร์ DC เกียร์ 4.5–6V, ล้อ 60mm และวงจรกำลัง (แบตเตอรี่ 6V–16V)
  - หน่วยที่ 3: การควบคุมทิศทาง ความเร็ว (PWM) และการเลี้ยวของหุ่นยนต์ 2WD รวมถึงการใช้งานเซอร์โวมอเตอร์
  - หน่วยที่ 4: หุ่นยนต์อัตโนมัติ (หลบสิ่งกีดขวางด้วย Ultrasonic, State Machine เบื้องต้น, เดินตามเส้น IR หรือแขนกลเซอร์โว)
- **ชิ้นงานหลัก:** หุ่นยนต์ 2WD อะลูมิเนียมขับเคลื่อนอัตโนมัติด้วย Maker-ESP32-Pro 1 ตัว

### 5. Machine Learning (ครู WSA — 40 ชม. / 1.0 นก.) *(สอนคู่ขนานกับ Data Literacy)*
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: พื้นฐาน AI/ML/DL, Rule-based vs Data-driven และความสำคัญของคุณภาพข้อมูล (เชื่อม Data Cleaning จาก Data Literacy)
  - หน่วยที่ 2: ขั้นตอน ML Workflow และการเตรียมชุดข้อมูล CSV/SQLite จาก Data Literacy + No-Code ML (Teachable Machine)
  - หน่วยที่ 3: ML ด้วยโค้ด (`scikit-learn`: Decision Tree / k-NN / Regression) กับข้อมูลจริงและข้อมูลเซนเซอร์
  - หน่วยที่ 4: การวัดผลโมเดล (Overfitting, Confusion Matrix) และส่งออกโมเดลเชื่อม **FastAPI + ระบบแจ้งเตือน** ของวิชา Data Literacy (Joint Project)
- **ชิ้นงานหลัก:** โมเดล ML ที่ฝึกจากข้อมูลจริง (รวมถึงข้อมูล IMU ท่าทางจาก **Waveshare ESP32-S3-Touch-LCD-1.28**) และเชื่อมต่อกับ FastAPI/ระบบแจ้งเตือนได้

### 6. Data Literacy (ครู WT — ครูเหมัน · 40 ชม. / 1.0 นก.) *(สอนคู่ขนานกับ Machine Learning)*
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ชนิดของข้อมูล, การทำความสะอาดข้อมูลในสเปรดชีต (ค่าว่าง, ข้อมูลซ้ำ, รูปแบบผิด) และสถิติพื้นฐาน (ค่าเฉลี่ย, มัธยฐาน, ฐานนิยม, Outlier)
  - หน่วยที่ 2: การเลือกกราฟ, Data Storytelling, การเก็บข้อมูลจริงด้วยแบบสอบถาม และจัดทำไฟล์ CSV **พร้อมส่งต่อให้วิชา Machine Learning ใช้ฝึกโมเดล**
  - หน่วยที่ 3: ฐานข้อมูลเบื้องต้น (Database: SQLite) — การออกแบบตาราง บันทึก และสืบค้นข้อมูล `[เสริม]`
  - หน่วยที่ 4: Backend API (FastAPI เบื้องต้น) และการส่งการแจ้งเตือนจริง (LINE / Telegram / Discord Webhook) **รับผลทำนายจากโมเดล ML** `[เสริม]`
- **ชิ้นงานหลัก:** รายงานสรุปผลข้อมูล + ชุดข้อมูล CSV/SQLite + ระบบ Backend API แจ้งเตือนอัตโนมัติ (Joint Project กับ Machine Learning)

---

### แผนเชื่อมโยงการสอนคู่ขนาน ม.4 เทอม 2 (Data Literacy ↔ Machine Learning)

| ช่วงเวลา | Data Literacy (ครู WT - ครูเหมัน) | Machine Learning (ครู WSA) | จุดเชื่อมโยงร่วมกัน (Sync Point) |
|---|---|---|---|
| **สัปดาห์ 1–4** | ชนิดข้อมูล, Data Cleaning, สถิติพื้นฐาน & Outlier | AI/ML/DL, Rule-based vs ML, ML Workflow | ใช้ชุดข้อมูลตัวอย่างเดียวกันอธิบายผลกระทบของข้อมูลสกปรกต่อโมเดล |
| **สัปดาห์ 5–8** | เก็บข้อมูลจริงด้วยแบบสอบถาม → ส่งออกไฟล์ **CSV ที่สะอาด** | เตรียมฟีเจอร์/ติดป้ายข้อมูล + Teachable Machine | **ส่งต่อไฟล์ CSV** จาก Data Literacy ไปใช้ฝึกโมเดลใน Machine Learning |
| **สัปดาห์ 9–14** | ออกแบบตาราง **SQLite Database** + บันทึก/สืบค้นข้อมูล | ฝึกโมเดล **`scikit-learn`** (Decision Tree / k-NN / Regression) | ใช้ข้อมูลจาก CSV/SQLite มาเทรนและปรับปรุงโมเดล |
| **สัปดาห์ 15–18** | สร้าง **FastAPI Backend + ระบบแจ้งเตือน** (Telegram/LINE) | วัดผล (Confusion Matrix) + **Export โมเดล (`joblib`)** | **Joint Project:** นำโมเดล ML ใส่ใน FastAPI เพื่อทำนายและแจ้งเตือนอัตโนมัติ |

---

## มัธยมศึกษาปีที่ 5 ภาคเรียนที่ 1 (2 รายวิชา)

### 7. Deep Learning (ครู WSA — 40 ชม. / 1.0 นก.) *(สอนคู่ขนานกับ Computer Vision)*
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ทบทวน ML Workflow (`scikit-learn`, `pandas`, `numpy` ในฐานะ Matrix ภาพ) และตั้งค่า Google Colab GPU
  - หน่วยที่ 2: จาก ML สู่ DL, เซลล์ประสาทเทียม, โครงข่ายหลายชั้น, Activation, Loss, Optimizer และ Keras (MNIST)
  - หน่วยที่ 3: การแก้ปัญหา Overfitting (Dropout, Early Stopping, Data Augmentation) และโครงข่าย CNN (Convolution, Pooling)
  - หน่วยที่ 4: Transfer Learning ด้วยโมเดลสำเร็จรูป (MobileNet) กับ **Dataset ภาพจากวิชา Computer Vision** และ Export โมเดล (รวมถึงทดลอง TinyML / วาดเลข MNIST บน **Waveshare ESP32-S3-Touch-LCD-1.28** `[เสริม]`)
- **ชิ้นงานหลัก:** โมเดล Deep Learning จำแนกภาพ + ต้นแบบ TinyML/MNIST บนจอสัมผัส ESP32-S3 `[เสริม]`

### 8. Computer Vision (ครู WSA — 40 ชม. / 1.0 นก.) *(สอนคู่ขนานกับ Deep Learning)*
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ภาพดิจิทัล (พิกเซล/NumPy Array) และ OpenCV Preprocessing (RGB/Gray, Resize/Crop, Threshold, Canny, HSV)
  - หน่วยที่ 2: งาน Computer Vision (Classification, Detection, Segmentation) และการเก็บ/ติดป้าย Dataset ภาพ (≥ 100 ภาพ/คลาส)
  - หน่วยที่ 3: นำ **โมเดล CNN/Transfer Learning จากวิชา Deep Learning** มาฝึก-ประเมินผล (Confusion Matrix, Precision/Recall, Error Analysis)
  - หน่วยที่ 4: Object Detection ด้วยโมเดลสำเร็จรูป (YOLO), **Deploy โมเดลใช้งานจริงร่วมกับการส่งคำสั่งผ่าน Serial (`pyserial`) ไปยังบอร์ด Arduino ควบคุมอุปกรณ์ภายนอก (Servo/Relay/LED/Buzzer)** `[เสริม]` และ Privacy/Bias
- **ชิ้นงานหลัก:** ระบบ AI Computer Vision จำแนก/ตรวจจับวัตถุจากกล้องที่ส่งคำสั่งควบคุมอุปกรณ์ผ่าน **Arduino** ได้จริง

---

### แผนเชื่อมโยงการสอนคู่ขนาน ม.5 เทอม 1 (Deep Learning ↔ Computer Vision)

| ช่วงเวลา | Deep Learning (ครู WSA) | Computer Vision (ครู WSA) | จุดเชื่อมโยงร่วมกัน (Sync Point) |
|---|---|---|---|
| **สัปดาห์ 1–4** | ทบทวน ML, `numpy` Array, ตั้งค่า Colab GPU | ภาพดิจิทัล (Pixel = Matrix), OpenCV Preprocessing | เข้าใจตรงกันว่าภาพจาก OpenCV คือ `numpy` Array ที่ป้อนเข้าโครงข่ายประสาทเทียม |
| **สัปดาห์ 5–8** | Neural Network, Activation/Loss/Optimizer, Keras (MNIST) | ประเภทงาน CV + **เก็บ & เตรียม Dataset ภาพ (≥ 100 ภาพ/คลาส)** | เตรียม Dataset ของทีมให้พร้อมและสะอาดด้วย OpenCV ก่อนเข้าสู่ช่วงฝึกโมเดล |
| **สัปดาห์ 9–13** | Overfitting, Dropout, Augmentation และ **CNN (Conv/Pool)** | ฝึกโมเดลด้วย Dataset ทีม + **Confusion Matrix / Error Analysis** | นำเทคนิค Augmentation และ CNN จาก DL มาแก้จุดทายผิดที่พบใน Error Analysis |
| **สัปดาห์ 14–18** | **Transfer Learning (MobileNet)** + Export โมเดล | **YOLO Object Detection** + **Deploy เว็บแคม/Gradio** + Privacy | นำโมเดล MobileNet ที่ฝึกเสร็จจาก DL มาประกอบเป็นเว็บแอป/กล้องเรียลไทม์ใน CV |

---

## มัธยมศึกษาปีที่ 5 ภาคเรียนที่ 2 (2 รายวิชา)

### 9. AIoT (ครู WT — ครูสิทธิชัย)
- **ชุดอุปกรณ์หลัก:** Waveshare ESP32-P4-WIFI6-Touch-LCD-3.5 + เซนเซอร์ 3.3V/I2C
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: IoT Fundamentals & สถาปัตยกรรม ESP32-P4 + ESP32-C6 (Wi-Fi 6), การจัดการขา GPIO/I2C (GPIO 7/8) ไม่ให้ชนกับจอ/PMIC และ MQTT Pub/Sub
  - หน่วยที่ 2: AIoT Systems & Touch UI (แสดงผลบนจอสัมผัส 3.5" ในตัว + แดชบอร์ด Node-RED/Blynk, เก็บข้อมูล Time-Series, Edge AI บน ESP32-P4 กับ Cloud AI, กลไก Fail-Safe)
  - หน่วยที่ 3: Applied ML กับข้อมูลเซนเซอร์ (Data Cleaning, Sliding Window, โมเดลทำนาย, Anomaly Detection และการแจ้งเตือน)
  - หน่วยที่ 4: Smart System Integration (เชื่อมต่อเซนเซอร์ 3.3V/I2C เช่น SHT30/BME280, BH1750, Capacitive Soil Moisture, PIR, กล้อง OV5647, รีเลย์ 3.3V, Watchdog/Reconnect)
- **ชิ้นงานหลัก:** ระบบ Smart System ที่มีหน้าจอสัมผัสควบคุมในตัว (Smart Farm / Smart Classroom / Smart Environment) ครบวงจร

### 10. AI for Business (ครู WSA)
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: กรณีศึกษาการใช้ AI ในธุรกิจ (เกษตร, ค้าปลีก, บริการ, การศึกษา) และการประเมินปัญหาที่ควร/ไม่ควรใช้ AI
  - หน่วยที่ 2: Value Proposition Canvas, Business Model Canvas, ต้นทุน-ผลประโยชน์ และจริยธรรม/ความเสี่ยงทางธุรกิจ
  - หน่วยที่ 3: Design Thinking 5 ขั้นตอน (Empathize, Define, Ideate, Prototype, Test) กับโจทย์จริง
  - หน่วยที่ 4: การสร้างต้นแบบต้นทุนต่ำ (Paper Prototype) **และต้นแบบระบบ AI Automation ด้วย n8n (Workflow + Gemini API + Human-in-the-Loop, คาบที่ 32–34)** `[เสริม n8n]` เพื่อทดสอบกับกลุ่มเป้าหมายและเตรียมโจทย์ Capstone
- **ชิ้นงานหลัก:** ข้อเสนอแนวคิดนวัตกรรม AI เพื่อธุรกิจพร้อม Business Model Canvas, **n8n AI Automation MVP** และต้นแบบทดสอบแนวคิด

---

## มัธยมศึกษาปีที่ 6 ภาคเรียนที่ 1 (2 รายวิชา)

### 11. IS 1: AI Next Gen & Professional Skills (ครู WT — ครูสิทธิชัย)
- **เครื่องมือหลัก:** Google Colab (สำหรับสร้างและฝึก Model AI)
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: AI Next Gen และ **การสร้าง Model AI ด้วย Google Colab** (Fine-tuning / Custom AI Model / เชื่อมต่อ API หรือ Hugging Face/scikit-learn/Keras ตามโจทย์ยุคใหม่) `[เสริม]`
  - หน่วยที่ 2: การทำงานเป็นทีม การบริหารเวลา และเครื่องมือจัดการงาน (Kanban/Gantt)
  - หน่วยที่ 3: การสื่อสารเชิงเทคนิค (เขียนรายงาน/อีเมลกระชับ), การให้-รับข้อเสนอแนะ และการจัดการความขัดแย้ง
  - หน่วยที่ 4: ร่องรอยดิจิทัล โปรไฟล์วิชาชีพที่เหมาะกับวัย และการเตรียมตัวศึกษาต่อ (สัมภาษณ์และแฟ้มผลงาน)
- **ชิ้นงานหลัก:** โมเดล AI บน Google Colab ที่สร้างและทดสอบได้จริง + โปรไฟล์วิชาชีพดิจิทัล + แผนเตรียมศึกษาต่อ

### 12. Capstone Project (ครู WSA)
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ตั้งทีม 2–4 คน, Problem Statement, สถาปัตยกรรมระบบ, แผนงานและ Proof-of-Concept (PoC), นำเสนอ Proposal
  - หน่วยที่ 2: Sprint 0–1 (ตั้ง GitHub Repo, พัฒนาส่วนแกนของระบบ และ Review รอบที่ 1)
  - หน่วยที่ 3: Sprint 2–3 (เชื่อมโมเดล AI/ฮาร์ดแวร์, รวมระบบและหน้าจอ/แดชบอร์ด, ทดสอบกับผู้ใช้จริง)
  - หน่วยที่ 4: สรุปผลและประเมินต้นแบบ (Peer Review, รายงานการพัฒนาฉบับต้นแบบ และแผนต่อยอดสู่ภาคเรียนที่ 2)
- **ชิ้นงานหลัก:** Capstone Project ฉบับต้นแบบที่ใช้งานได้จริงบน GitHub พร้อมรายงานการพัฒนา

---

## มัธยมศึกษาปีที่ 6 ภาคเรียนที่ 2 (1 รายวิชา)

### 13. IS 2: Entrepreneur (ครู WSA)
- **ขอบเขตเนื้อหา:**
  - หน่วยที่ 1: ผู้ประกอบการและสตาร์ทอัพ AI, **JTBD**, Lean Canvas, **North Star Metric / Retention**, การทดสอบตลาด, ต้นทุน-ราคา-จุดคุ้มทุน, ทรัพย์สินทางปัญญา/PDPA เบื้องต้น, แหล่งทุน และ **บทบาททีมผู้ร่วมก่อตั้ง** `[เสริม]`
  - หน่วยที่ 2: Capstone Project Finalization (Sprint 4–5: ปรับปรุงความแม่นยำและความเสถียร, ทดสอบผู้ใช้จริงรอบ 2, เอกสารคู่มือและ README, Technical Review)
  - หน่วยที่ 3: AI Product & Business Pitching (โครงสร้าง Pitch 3 นาที, สคริปต์และสไลด์, เทคนิคการพูด, ซ้อมกลุ่มย่อยและรอบคัดเลือก)
  - หน่วยที่ 4: Portfolio & Final Presentation (จัดทำพอร์ตโฟลิโอเว็บ/เอกสาร, Reflection, Mock Panel และ Final Presentation ต่อคณะกรรมการ)
- **ชิ้นงานหลัก:** Capstone Project ฉบับสมบูรณ์ + แผนธุรกิจ/Pitch Deck + Portfolio รายบุคคลพร้อมยื่นศึกษาต่อ/ประกวด
