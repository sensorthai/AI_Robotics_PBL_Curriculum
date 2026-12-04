# สมรรถนะและความรู้ความสามารถของผู้สอนรายวิชา (Instructor Competencies) — หลักสูตร AI_next_gen_M4-6

> เอกสารฉบับนี้สรุป **ความรู้เชิงวิชาการ ทักษะเชิงปฏิบัติ เครื่องมือ/ชุดเรียนรู้ และสมรรถนะการโค้ช PBL** ที่ครูผู้สอนต้องมีในแต่ละรายวิชาทั้ง **13 รายวิชา (520 ชั่วโมง)** เพื่อใช้สำหรับคัดเลือกผู้สอน จัดตารางสอนร่วม (Co-Teaching) และวางแผนอบรมพัฒนาครู (Teacher Upskilling)

---

## 1. สมรรถนะแกนกลางของผู้สอนทุกวิชา (Core PBL Instructor Competencies)
1. **การสอนแบบ Project-Based Learning (PBL):** บริหารเวลาให้ผู้เรียนลงมือสร้างชิ้นงานปลายคาบได้จริง **≥ 40% ของเวลาเรียน** (≥ 20 นาที/คาบ), ตั้ง Rubric ย่อ 10 คะแนน และให้ Feedback เชิงสร้างสรรค์ได้ทันเวลา
2. **การช่วยแก้ปัญหาเฉพาะหน้า (Scaffolding & Debugging):** มี Starter Code / Template / ชุดข้อมูลสำรองพร้อมช่วยกลุ่มที่ติดขัด ไม่ปล่อยให้ผู้เรียนติด Error จนทำชิ้นงานไม่ทันคาบ
3. **ความปลอดภัยและจริยธรรม:** ดูแลความปลอดภัยทางไฟฟ้า (5V/Li-Po/Li-ion), การจัดการข้อมูลส่วนบุคคล (PDPA), ลิขสิทธิ์สื่อ/โมเดล และการใช้ AI อย่างรับผิดชอบ

---

## 2. ความรู้และความสามารถของผู้สอนแยกตามรายวิชา (13 รายวิชา)

### ระดับชั้นมัธยมศึกษาปีที่ 4 (6 รายวิชา)

| ลำดับ | รายวิชา (ชั้น/เทอม · ผู้สอน) | ความรู้เชิงวิชาการที่ผู้สอนต้องมี (Knowledge) | ทักษะปฏิบัติและเครื่องมือที่ต้องใช้คล่อง (Skills & Tools) |
| :---: | :--- | :--- | :--- |
| **1** | **ว31285 การออกแบบคำสั่งสำหรับปัญญาประดิษฐ์ (Prompt Engineering)**<br>*(ม.4/1 · ครู WSA)* | • หลักการทำงานเบื้องต้นของ GenAI/LLM, Hallucination, Bias<br>• โครงสร้าง Prompt 5 องค์ประกอบ, Zero/Few-shot, Chain-of-Thought, Structured JSON<br>• ลิขสิทธิ์, PDPA, Deepfake และ AI Literacy | • ChatGPT / Gemini / Claude<br>• เครื่องมือผลิตสื่อ AI (Canva AI, Gamma, Suno, Runway)<br>• Wokwi / Arduino IDE (`ArduinoJson`) + **UP SKILL PromptSpark: ESP32-S3 Starter Kit** (ต่อ LED บน Breadboard รับคำสั่ง JSON) |
| **2** | **Python for AI**<br>*(ม.4/1 · ครู WT — ครูอริสา)* | • ไวยากรณ์ Python พื้นฐาน (ตัวแปร, `if/elif/else`, ลูป `for/while`, `list`, `dict`, ฟังก์ชัน `def`)<br>• การอ่าน/จัดการตารางข้อมูลด้วย `pandas` และการพล็อตกราฟด้วย `matplotlib` | • **Google Colab** (Python 3), Google Sheets / CSV<br>• การอ่าน Traceback Error และโค้ชให้นักเรียนดีบักร่วมกับ AI โดยไม่ก๊อปปี้โค้ดโดยไม่เข้าใจ |
| **3** | **วงจรไฟฟ้า**<br>*(ม.4/1 · ครู WT — การงานอาชีพ)* | • ความปลอดภัยทางไฟฟ้า, กฎของโอห์ม, วงจรอนุกรม/ขนาน<br>• หลักการทำงานของตัวต้านทาน, LED/RGB, PWM, ADC, ปุ่มกด, Buzzer และเซนเซอร์พื้นฐาน | • **มัลติมิเตอร์ดิจิทัล** (วัด V/I/R อย่างถูกต้อง)<br>• **Tinkercad Circuits**, Arduino IDE / Thonny IDE<br>• **UP SKILL SparkLab: Circuit & Sensor Kit** |
| **4** | **Robotic Engineer**<br>*(ม.4/2 · ครู WSA)* | • โครงสร้างหุ่นยนต์ 2WD, ไดรเวอร์มอเตอร์ (H-Bridge/SS6625E), PWM คุมความเร็ว, Servo<br>• State Machine และอัลกอริทึมเดินตามเส้น/หลบสิ่งกีดขวาง | • **Thonny IDE (MicroPython)** / Arduino IDE, Git พื้นฐาน<br>• **UP SKILL RoboDrive Pro: 2WD AI Rover Kit** (ประกอบ, ต่อหัว PH2.0, ดูแลแบตเตอรี่ Li-ion 2S อย่างปลอดภัย) |
| **5** | **Machine Learning**<br>*(ม.4/2 · ครู WSA · คู่ขนาน Data Literacy)* | • ความแตกต่าง Supervised / Unsupervised / Classification / Regression<br>• Data Split (Train/Test), Overfitting/Underfitting, Confusion Matrix, Accuracy/Precision/Recall | • **Google Teachable Machine**, **Google Colab** (`scikit-learn`, `pandas`, `joblib`)<br>• **UP SKILL TinyAI Orb: Edge & Gesture Kit** (เก็บข้อมูลท่าทางจาก QMI8658 IMU)<br>• เชื่อมต่อโมเดลเข้า FastAPI (ประสานกับครู Data Literacy) |
| **6** | **Data Literacy**<br>*(ม.4/2 · ครู WT — ครูเหมัน · คู่ขนาน ML)* | • ชนิดข้อมูล, Data Cleaning, Outlier, สถิติพรรณนา, การออกแบบแบบสอบถาม<br>• การออกแบบตารางเชิงสัมพันธ์เบื้องต้น (SQLite) และแนวคิด REST API / Webhook | • Google Forms, Google Sheets / Excel, Looker Studio<br>• Python (`pandas`, `sqlite3`, **FastAPI**, `uvicorn`), **Telegram / Discord / LINE Webhook** (ส่งต่อ CSV/SQLite และ API ให้วิชา ML) |

---

### ระดับชั้นมัธยมศึกษาปีที่ 5 (4 รายวิชา)

| ลำดับ | รายวิชา (ชั้น/เทอม · ผู้สอน) | ความรู้เชิงวิชาการที่ผู้สอนต้องมี (Knowledge) | ทักษะปฏิบัติและเครื่องมือที่ต้องใช้คล่อง (Skills & Tools) |
| :---: | :--- | :--- | :--- |
| **7** | **Deep Learning**<br>*(ม.5/1 · ครู WSA · คู่ขนาน CV)* | • โครงสร้าง Neural Network, Activation/Loss Function, Backpropagation<br>• สถาปัตยกรรม CNN (Conv/Pooling), Data Augmentation, Transfer Learning (MobileNet) และ Quantization (TinyML) | • **Google Colab (GPU)**, **TensorFlow / Keras**, TensorFlow Playground, **TFLite Micro**<br>• **UP SKILL TinyAI Orb: Edge & Gesture Kit** (Deploy TinyML/MNIST บนจอสัมผัส 1.28") |
| **8** | **Computer Vision & Image Processing**<br>*(ม.5/1 · ครู WSA · คู่ขนาน DL)* | • ภาพดิจิทัล (Pixel/RGB/Grayscale Matrix), Morphological & Edge Detection<br>• การเก็บและติดป้าย Dataset ภาพ (Labeling), Object Detection (YOLO), Error Analysis | • **Google Colab (GPU)**, **OpenCV**, **Ultralytics YOLO**, MobileNet, **Streamlit / Gradio**<br>• **Python `pyserial` + UP SKILL VisionAct: Smart Vision & Control Kit** (เชื่อมผลตรวจจับจากกล้องไปสั่งงาน Servo/Relay) |
| **9** | **ว32286 AIoT**<br>*(ม.5/2 · ครู WT — ครูสิทธิชัย · คู่ขนาน AI for Business)* | • สถาปัตยกรรม Edge–Cloud AIoT, ระบบไฟลอจิก **3.3V** และบัส **I2C**<br>• โปรโตคอล **MQTT** (Pub/Sub, QoS, Watchdog/Reconnect) และ Time-Series Anomaly Detection | • ESP-IDF / Arduino IDE, **MQTT Broker (Mosquitto)**, Node-RED / Blynk / Grafana, Python (`pandas`, TFLite/ESP-DL)<br>• **UP SKILL NexCore P4: AIoT & Edge Vision Hub** (ต่อกล้อง MIPI-CSI, เซนเซอร์ 3.3V/I2C และ Relay 3.3V อย่างปลอดภัย) |
| **10** | **ว30286 AI for Business**<br>*(ม.5/2 · ครู WSA · คู่ขนาน AIoT)* | • เกณฑ์ AI-Fit vs Non-AI Fit, AI Ethics & PDPA ในธุรกิจ<br>• Value Proposition Canvas, Business Model Canvas, Cost-Benefit & Break-Even Point<br>• Design Thinking 5 ขั้นตอน (Empathize, Define, Ideate, Prototype, Test) | • Google Workspace, Canva, Miro / FigJam<br>• **n8n (Self-hosted Docker / Cloud) + Google Gemini API + Telegram/Discord** (สร้าง Workflow + Human-in-the-Loop)<br>• การโค้ชสัมภาษณ์ผู้ใช้จริง, Paper Prototype และ Real-User Testing |

---

### ระดับชั้นมัธยมศึกษาปีที่ 6 (3 รายวิชา)

| ลำดับ | รายวิชา (ชั้น/เทอม · ผู้สอน) | ความรู้เชิงวิชาการที่ผู้สอนต้องมี (Knowledge) | ทักษะปฏิบัติและเครื่องมือที่ต้องใช้คล่อง (Skills & Tools) |
| :---: | :--- | :--- | :--- |
| **11** | **IS 1: AI Next Gen & Professional Skills**<br>*(ม.6/1 · ครู WT — ครูสิทธิชัย)* | • แนวโน้ม AI ยุคใหม่ (Multimodal, RAG, AI Agent, Edge AI), การเลือกสถาปัตยกรรมและฝึก/ปรับจูนโมเดล AI<br>• ทักษะการทำงานเป็นทีมแบบ Agile/Kanban, การสื่อสารเชิงเทคนิค และการเตรียมตัวศึกษาต่อ (TCAS) | • **Google Colab (GPU)**, Hugging Face / Gemini API / `scikit-learn` / Keras<br>• GitHub Profile, LinkedIn, เครื่องมือบริหารงาน (Kanban/Gantt) |
| **12** | **Capstone Project**<br>*(ม.6/1 · ครู WSA)* | • การบูรณาการระบบ AI + Data + Hardware/AIoT + UI/Dashboard แบบ End-to-End<br>• การออกแบบสถาปัตยกรรมระบบ, System Testing, UAT รอบที่ 1 และ Code/Design Review | • **Git / GitHub** (Branch, PR, Issues), Trello / Notion (Kanban), Colab / VS Code / IDE ตามโจทย์ทีม<br>• การดูแลฮาร์ดแวร์ระดับกลาง (Raspberry Pi 5 / Jetson Orin Nano / **UP SKILL NexCore P4**) และความปลอดภัยแบตเตอรี่ LiPo |
| **13** | **I30202 IS 2: Entrepreneur**<br>*(ม.6/2 · ครู WSA)* | • แนวคิดสตาร์ทอัพ AI, **JTBD**, Lean Canvas, **North Star Metric / Retention**, Market Validation, ต้นทุน-จุดคุ้มทุน, **Co-Founder Roles & Equity Split จำลอง**<br>• IP / Open-Source License / PDPA เบื้องต้น, แหล่งทุนเยาวชน และโครงสร้าง Pitch 3 นาที | • Sprint 4–5 (UAT รอบ 2, Feature Freeze, `README.md`, Technical Review)<br>• Canva / Slides (Pitch Deck), GitHub Pages / Notion / Google Sites (Web Portfolio)<br>• การโค้ช Pitching, Live Demo และการประเมินแบบ Mock Panel |

---

## 3. แนวทางจัดสรรผู้สอนและการพัฒนาครู (Teacher Readiness & Upskilling)
1. **การแบ่งบทบาทผู้สอนที่แนะนำ:**
   - **กลุ่มวิชาแกน AI, Robotics, Business & Capstone (ครู WSA — 8 วิชา):** ควรมีพื้นฐาน Python, MicroPython/Arduino, ML/DL/CV และกรอบธุรกิจ/Design Thinking
   - **กลุ่มวิชาพื้นฐานเฉพาะทางและโครงสร้างระบบ (ครู WT — 5 วิชา):** ครูสายวิทย์-คอม/การงานฯ แยกตามความถนัด ได้แก่ *Python for AI* (ครูอริสา), *วงจรไฟฟ้า* (ครูการงานฯ), *Data Literacy* (ครูเหมัน), และ *AIoT + IS 1* (ครูสิทธิชัย)
2. **แผนอบรมครูก่อนเปิดเทอม (Pre-Term Bootcamps 1–2 วัน/วิชา):**
   - **ก่อนเปิด ม.4/1:** อบรมการใช้งาน `UP SKILL PromptSpark`, `UP SKILL SparkLab` + มัลติมิเตอร์ และ Google Colab
   - **ก่อนเปิด ม.4/2 & ม.5/1:** อบรม `UP SKILL RoboDrive Pro`, `UP SKILL TinyAI Orb`, FastAPI/Webhook และ `UP SKILL VisionAct`
   - **ก่อนเปิด ม.5/2 & ม.6:** อบรม `UP SKILL NexCore P4` (ESP32-P4 + 3.3V/I2C + MQTT), **n8n + Gemini API** และการโค้ช Capstone/Pitching
