# แผนการสอนแบบ Project-Based Learning (PBL) หลักสูตร AI & Robotics (ม.4 – ม.6)

> **โครงสร้างหลักสูตร:** 6 ภาคเรียน · 30 หัวข้อ · 240 คาบ (40 คาบ/ภาคเรียน · 50 นาที/คาบ)  
> **หลักการสำคัญ:** ทุกคาบจบด้วย **"โครงงานปลายคาบ"** ที่ผู้เรียนลงมือสร้างจริง (ใช้เวลา ≥ 40% ของคาบ หรือ ≥ 20 นาที) และได้ชิ้นงานที่ใช้งานได้จริง พร้อมต่อยอดเป็นผลงานใหญ่ในปลายภาคและปลายหลักสูตร

---

## 1. สมมติฐานในการออกแบบ

อ้างอิงจากเอกสารหลักสูตรต้นฉบับและข้อกำหนดการออกแบบ PBL:
1. **เวลาเรียน:** 1 คาบ = 50 นาที · 40 คาบต่อภาคเรียน (≈ 2 คาบ/สัปดาห์ ประมาณ 20 สัปดาห์) นับเป็นคาบสอนสุทธิ (ยังไม่หักวันหยุด สอบ หรือกิจกรรมโรงเรียน)
2. **สัดส่วนเวลา PBL:** ทุกคาบจัดสรรเวลาลงมือทำ **โครงงานปลายคาบไม่น้อยกว่า 40% ของคาบ (20–25 นาที จาก 50 นาที)** โดยลดเวลาบรรยายให้กระชับ (10–15 นาที) เพื่อไม่ให้เบียดเวลาปฏิบัติ
3. **พื้นฐานผู้เรียน:** ผู้เรียนเริ่ม ม.4 โดยไม่มีพื้นฐานการเขียนโปรแกรมและอิเล็กทรอนิกส์มาก่อน ความยากจึงไต่ระดับแบบขั้นบันได (Scaffolding) จากชัยชนะเล็ก ๆ ไปสู่ระบบที่ซับซ้อน
4. **ทรัพยากรห้องเรียน:**
   - คอมพิวเตอร์ 1 เครื่องต่อผู้เรียน 1 คน และอินเทอร์เน็ตเสถียร
   - ชุดฮาร์ดแวร์ 1 ชุดต่อผู้เรียน 2 คน (ภาคเรียนที่ใช้ฮาร์ดแวร์ควรมีผู้ช่วยสอน 1 คนต่อห้อง)
5. **ภาษาและเครื่องมือแกนหลัก:** ใช้ Python ใน ม.4/1 ต่อยอดเป็น MicroPython บน ESP32 ใน ม.4/2 และใช้ไลบรารีระดับสูง (scikit-learn, TensorFlow/Keras, OpenCV, YOLO) ใน ม.5 โดยเน้นแนวคิดและการประยุกต์ใช้มากกว่าคณิตศาสตร์อนุพันธ์เชิงลึก
6. **เครื่องหมาย `[เสริม]`:** เนื้อหาหรือรายละเอียดย่อยที่เพิ่มเติมจากเอกสารต้นฉบับเพื่อให้โครงงานปลายคาบทำได้จริงภายใน 50 นาที จะมีเครื่องหมาย `[เสริม]` กำกับไว้

---

## 2. ภาพรวมหลักสูตร (6 ภาคเรียน · 30 หัวข้อ · 240 คาบ)

| ภาคเรียน | ชื่อภาคเรียน | จำนวนคาบ | ผลงานรวบยอดปลายภาค | โฟลเดอร์และรายละเอียด |
|---|---|---|---|---|
| **ม.4 ภาคเรียนที่ 1** | **AI Foundation** (พื้นฐานการคิด การเขียนโปรแกรม และการใช้ AI) | 40 คาบ (5 หน่วย) | โปรแกรม Python ใช้งานจริง 1 ชิ้น (เช่น คำนวณค่าใช้จ่าย/วิเคราะห์ข้อมูลนักเรียน) | [M4_Term1_AI_Foundation](M4_Term1_AI_Foundation/00_Term_Overview.md) |
| **ม.4 ภาคเรียนที่ 2** | **AI & Robotics** (พื้นฐาน AI วงจรไฟฟ้า และหุ่นยนต์) | 40 คาบ (5 หน่วย) | ต้นแบบอุปกรณ์อัจฉริยะหรือหุ่นยนต์อย่างง่าย 1 ชิ้น | [M4_Term2_AI_and_Robotics](M4_Term2_AI_and_Robotics/00_Term_Overview.md) |
| **ม.5 ภาคเรียนที่ 1** | **AI Vision** (การเรียนรู้เชิงลึกและการวิเคราะห์ภาพ) | 40 คาบ (5 หน่วย) | ระบบ AI จำแนกภาพ (เช่น แยกประเภทขยะจากภาพถ่าย) | [M5_Term1_AI_Vision](M5_Term1_AI_Vision/00_Term_Overview.md) |
| **ม.5 ภาคเรียนที่ 2** | **AIoT & Smart Systems** (ระบบอัจฉริยะและการเชื่อมต่ออุปกรณ์) | 40 คาบ (5 หน่วย) | ระบบ Smart Farm / Smart Classroom / Smart Environment ครบวงจร | [M5_Term2_AIoT_Smart_Systems](M5_Term2_AIoT_Smart_Systems/00_Term_Overview.md) |
| **ม.6 ภาคเรียนที่ 1** | **AI Innovation** (AI สำหรับธุรกิจและโครงงานนวัตกรรม) | 40 คาบ (5 หน่วย) | Capstone Project ฉบับต้นแบบ พร้อมรายงานการพัฒนา | [M6_Term1_AI_Innovation](M6_Term1_AI_Innovation/00_Term_Overview.md) |
| **ม.6 ภาคเรียนที่ 2** | **Future AI Entrepreneur** (การเป็นผู้ประกอบการและการเตรียมพร้อมสู่อนาคต) | 40 คาบ (5 หน่วย) | Capstone Project ฉบับสมบูรณ์ พร้อม Portfolio และการนำเสนอ | [M6_Term2_Future_AI_Entrepreneur](M6_Term2_Future_AI_Entrepreneur/00_Term_Overview.md) |

### สารบัญไฟล์แผนการสอนทั้งหมด

#### ม.4 ภาคเรียนที่ 1: AI Foundation
- [00_Term_Overview.md](M4_Term1_AI_Foundation/00_Term_Overview.md) — ภาพรวมและตารางสรุปคาบ 1–40
- [01_Prompt_Engineering.md](M4_Term1_AI_Foundation/01_Prompt_Engineering.md) — คาบที่ 1–5
- [02_AI_Ethics.md](M4_Term1_AI_Foundation/02_AI_Ethics.md) — คาบที่ 6–8
- [03_Data_Literacy.md](M4_Term1_AI_Foundation/03_Data_Literacy.md) — คาบที่ 9–16
- [04_Python_Programming.md](M4_Term1_AI_Foundation/04_Python_Programming.md) — คาบที่ 17–36
- [05_Mini_Project.md](M4_Term1_AI_Foundation/05_Mini_Project.md) — คาบที่ 37–40

#### ม.4 ภาคเรียนที่ 2: AI & Robotics
- [00_Term_Overview.md](M4_Term2_AI_and_Robotics/00_Term_Overview.md) — ภาพรวมและตารางสรุปคาบ 1–40
- [01_Fundamentals_of_AI.md](M4_Term2_AI_and_Robotics/01_Fundamentals_of_AI.md) — คาบที่ 1–5
- [02_Electronic_Circuits_and_Sensors.md](M4_Term2_AI_and_Robotics/02_Electronic_Circuits_and_Sensors.md) — คาบที่ 6–17
- [03_Robotics_Engineering.md](M4_Term2_AI_and_Robotics/03_Robotics_Engineering.md) — คาบที่ 18–29
- [04_Intro_to_Machine_Learning.md](M4_Term2_AI_and_Robotics/04_Intro_to_Machine_Learning.md) — คาบที่ 30–36
- [05_Mini_Project.md](M4_Term2_AI_and_Robotics/05_Mini_Project.md) — คาบที่ 37–40

#### ม.5 ภาคเรียนที่ 1: AI Vision
- [00_Term_Overview.md](M5_Term1_AI_Vision/00_Term_Overview.md) — ภาพรวมและตารางสรุปคาบ 1–40
- [01_Machine_Learning_Review.md](M5_Term1_AI_Vision/01_Machine_Learning_Review.md) — คาบที่ 1–5
- [02_Deep_Learning.md](M5_Term1_AI_Vision/02_Deep_Learning.md) — คาบที่ 6–17
- [03_Image_Processing.md](M5_Term1_AI_Vision/03_Image_Processing.md) — คาบที่ 18–23
- [04_Computer_Vision.md](M5_Term1_AI_Vision/04_Computer_Vision.md) — คาบที่ 24–35
- [05_Mini_Project.md](M5_Term1_AI_Vision/05_Mini_Project.md) — คาบที่ 36–40

#### ม.5 ภาคเรียนที่ 2: AIoT & Smart Systems
- [00_Term_Overview.md](M5_Term2_AIoT_Smart_Systems/00_Term_Overview.md) — ภาพรวมและตารางสรุปคาบ 1–40
- [01_IoT_Fundamentals.md](M5_Term2_AIoT_Smart_Systems/01_IoT_Fundamentals.md) — คาบที่ 1–6
- [02_AIoT_Systems.md](M5_Term2_AIoT_Smart_Systems/02_AIoT_Systems.md) — คาบที่ 7–18
- [03_Applied_Machine_Learning.md](M5_Term2_AIoT_Smart_Systems/03_Applied_Machine_Learning.md) — คาบที่ 19–26
- [04_Smart_System_Integration.md](M5_Term2_AIoT_Smart_Systems/04_Smart_System_Integration.md) — คาบที่ 27–34
- [05_Mini_Project.md](M5_Term2_AIoT_Smart_Systems/05_Mini_Project.md) — คาบที่ 35–40

#### ม.6 ภาคเรียนที่ 1: AI Innovation
- [00_Term_Overview.md](M6_Term1_AI_Innovation/00_Term_Overview.md) — ภาพรวมและตารางสรุปคาบ 1–40
- [01_AI_for_Business.md](M6_Term1_AI_Innovation/01_AI_for_Business.md) — คาบที่ 1–8
- [02_Design_Thinking.md](M6_Term1_AI_Innovation/02_Design_Thinking.md) — คาบที่ 9–13
- [03_Capstone_Project_Planning.md](M6_Term1_AI_Innovation/03_Capstone_Project_Planning.md) — คาบที่ 14–19
- [04_Capstone_Project_Development.md](M6_Term1_AI_Innovation/04_Capstone_Project_Development.md) — คาบที่ 20–37
- [05_Project_Review.md](M6_Term1_AI_Innovation/05_Project_Review.md) — คาบที่ 38–40

#### ม.6 ภาคเรียนที่ 2: Future AI Entrepreneur
- [00_Term_Overview.md](M6_Term2_Future_AI_Entrepreneur/00_Term_Overview.md) — ภาพรวมและตารางสรุปคาบ 1–40
- [01_Entrepreneurship.md](M6_Term2_Future_AI_Entrepreneur/01_Entrepreneurship.md) — คาบที่ 1–8
- [02_Professional_Skills.md](M6_Term2_Future_AI_Entrepreneur/02_Professional_Skills.md) — คาบที่ 9–13
- [03_AI_Product_and_Pitching.md](M6_Term2_Future_AI_Entrepreneur/03_AI_Product_and_Pitching.md) — คาบที่ 14–19
- [04_Capstone_Project_Finalization.md](M6_Term2_Future_AI_Entrepreneur/04_Capstone_Project_Finalization.md) — คาบที่ 20–33
- [05_Portfolio_and_Presentation.md](M6_Term2_Future_AI_Entrepreneur/05_Portfolio_and_Presentation.md) — คาบที่ 34–40

---

## 3. โครงงานรวบยอดตลอดหลักสูตร (Cumulative Project Architecture)

หลักสูตรออกแบบให้โครงงานรายคาบสะสมและต่อยอดกันเป็นขั้นบันไดตลอด 3 ปีการศึกษา:

1. **ม.4/1 (AI Foundation):** สร้างคลัง Prompt + กติกา AI ของห้อง + ชุดข้อมูล CSV จริงของห้อง → นำไปวิเคราะห์ด้วย Python (pandas/matplotlib) → จบที่ **Mini Project โปรแกรม Python ใช้งานจริง**
2. **ม.4/2 (AI & Robotics):** ต่อยอด Python สู่ MicroPython บน ESP32 + วงจร/เซนเซอร์/มอเตอร์ + ML เบื้องต้น (Teachable Machine / scikit-learn) → จบที่ **ต้นแบบอุปกรณ์อัจฉริยะหรือหุ่นยนต์อย่างง่าย**
3. **ม.5/1 (AI Vision):** ต่อยอด ML สู่ Deep Learning, OpenCV และ Transfer Learning (MobileNet/YOLO) → จบที่ **ระบบ AI จำแนกภาพใช้งานจริง**
4. **ม.5/2 (AIoT & Smart Systems):** ผสาน ESP32 + เซนเซอร์ + MQTT/Dashboard + โมเดล AI (Cloud/Edge) + ระบบ fail-safe → จบที่ **ระบบ Smart Farm / Smart Classroom / Smart Environment ครบวงจร**
5. **ม.6/1 – ม.6/2 (Capstone & Entrepreneurship):** นำทักษะทั้งหมดมาแก้ปัญหาจริงผ่าน Design Thinking + Business Model → พัฒนา **Capstone Project** ต่อเนื่อง 2 ภาคเรียน (Sprint 0–5) → ปิดท้ายด้วย **Portfolio และ Final Pitching ต่อคณะกรรมการ**

---

## 4. ข้อสังเกตและข้อเสนอแนะจากเอกสารหลักสูตร

1. **สถานะของโครงสร้างหลักสูตร:** เอกสารระบุชัดเจนว่าเป็นข้อเสนอเพื่อใช้ประกอบการประชุมพัฒนาหลักสูตร ยังไม่ใช่โครงสร้างที่ได้รับการอนุมัติอย่างเป็นทางการ เลขคาบมีความต่อเนื่องภายในแต่ละภาคเรียน
2. **ข้อจำกัดด้านเวลา 50 นาทีกับงานฮาร์ดแวร์/ฝึกโมเดล:**
   - ในคาบที่ต้องต่อวงจร ประกอบแชสซี หรือฝึกโมเดล Deep Learning เวลา 50 นาทีถือว่ากระชั้นมาก หากต้องติดตั้งไลบรารีหรือประกอบตั้งแต่ศูนย์อาจไม่ทันเวลา
   - **ข้อแนะนำ:** ครูควรเตรียมสภาพแวดล้อม/โค้ดโครงร่าง (Starter Code) และจัดชุดฮาร์ดแวร์แยกกล่องล่วงหน้า หรือใช้ Flipped Classroom ให้ผู้เรียนดูวิดีโอทฤษฎีก่อนเข้าห้องเรียน
3. **ส่วนที่เอกสารยังคลุมเครือหรือต้องตัดสินใจหน้างาน:**
   - **ม.4/2 คาบ 27–28:** ให้เลือกทำหุ่นยนต์เดินตามเส้น (IR) หรือแขนกลเซอร์โว ขึ้นอยู่กับชุดอุปกรณ์ที่โรงเรียนจัดซื้อ
   - **ม.5/1:** ต้องมี GPU (เช่น Google Colab) และอาจตัด Streamlit/Gradio หรือการฝึก YOLO เองออกได้หากเวลาไม่พอ
   - **ม.5/2:** เครื่องมือแดชบอร์ดระบุเป็นตัวเลือก (Node-RED / Blynk / Grafana) และ Edge AI (TFLite) สามารถปรับเป็นการสาธิตโดยครูได้หากอุปกรณ์ไม่รองรับ
   - **ม.6/1–6/2:** อุปกรณ์และเครื่องมือ AI ในช่วง Capstone ขึ้นอยู่กับโจทย์ของแต่ละทีม จึงต้องมีระบบให้คำปรึกษาและจัดหาอุปกรณ์ล่วงหน้า
4. **การวัดผลที่แนะนำจากเอกสาร:** ชิ้นงาน/โครงงานปลายภาค 40% · ใบงานและปฏิบัติระหว่างเรียน 35% · ทดสอบ 15% · การทำงานเป็นทีมและความรับผิดชอบ 10%
