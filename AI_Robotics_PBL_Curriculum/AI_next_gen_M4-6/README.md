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

### เอกสารโครงสร้างหลักสูตรและข้อมูลประกอบ (`Updated_Curriculum_Structure/`)
- [00_Curriculum_Overview_and_PR.md](Updated_Curriculum_Structure/00_Curriculum_Overview_and_PR.md) — ภาพรวม 13 รายวิชา, ประชาสัมพันธ์, พื้นฐาน และ Outcome ม.4–ม.6
- [01_Course_Contents_and_Schedule.md](Updated_Curriculum_Structure/01_Course_Contents_and_Schedule.md) — เนื้อหาคอร์ส 13 รายวิชา & ตารางสอนคู่ขนาน (Sync Map)
- [02_Course_Descriptions_M4.md](Updated_Curriculum_Structure/02_Course_Descriptions_M4.md) · [03_Course_Descriptions_M5.md](Updated_Curriculum_Structure/03_Course_Descriptions_M5.md) · [04_Course_Descriptions_M6.md](Updated_Curriculum_Structure/04_Course_Descriptions_M6.md) — คำอธิบายรายวิชาและโครงสร้าง ม.4–ม.6
- [05_Required_Equipment_and_Software.md](Updated_Curriculum_Structure/05_Required_Equipment_and_Software.md) — อุปกรณ์และซอฟต์แวร์
- [06_Classroom_Infrastructure_Guide.md](Updated_Curriculum_Structure/06_Classroom_Infrastructure_Guide.md) — แนวทางการพัฒนาห้องเรียนและโครงสร้างพื้นฐาน
- [07_Career_Paths_and_Capabilities.md](Updated_Curriculum_Structure/07_Career_Paths_and_Capabilities.md) — ศักยภาพทางอาชีพ 7 สายงานหลัก
- [WorkShop.md](Updated_Curriculum_Structure/WorkShop.md) — แผน Workshop ปิดเทอมและค่าย 3 วัน 2 คืน
- [Form_01_Prompt_Engineer.md](Updated_Curriculum_Structure/Form_01_Prompt_Engineer.md) — แบบฟอร์มโครงการสอนโรงเรียนวชิรธรรมสาธิต

### สารบัญไฟล์แผนการสอนทั้งหมด (520 คาบ)

#### ม.4 ภาคเรียนที่ 1: AI Foundation (3 รายวิชา · 120 คาบ)
- [00_Term_Overview.md](M4_Term1_AI_Foundation/00_Term_Overview.md) — ภาพรวม 3 รายวิชา (120 คาบ)
- [01_Prompt_Engineer_40h.md](M4_Term1_AI_Foundation/01_Prompt_Engineer_40h.md) — `ว31285` Prompt Engineer (ครู WSA · คาบที่ 1–40)
- [02_Python_for_AI_40h.md](M4_Term1_AI_Foundation/02_Python_for_AI_40h.md) — `ว` Python for AI (ครูอริสา · คาบที่ 1–40)
- [03_Electrical_Circuits_40h.md](M4_Term1_AI_Foundation/03_Electrical_Circuits_40h.md) — `ง` วงจรไฟฟ้า (ครูการงาน · คาบที่ 1–40)

#### ม.4 ภาคเรียนที่ 2: AI & Robotics (3 รายวิชา · 120 คาบ)
- [00_Term_Overview.md](M4_Term2_AI_and_Robotics/00_Term_Overview.md) — ภาพรวม 3 รายวิชา (120 คาบ) และแผนสอนคู่ขนาน ML ↔ Data Literacy
- [01_Robotic_Engineer_40h.md](M4_Term2_AI_and_Robotics/01_Robotic_Engineer_40h.md) — Robotic Engineer (ครู WSA · คาบที่ 1–40)
- [02_Machine_Learning_40h.md](M4_Term2_AI_and_Robotics/02_Machine_Learning_40h.md) — Machine Learning (ครู WSA · คาบที่ 1–40)
- [03_Data_Literacy_40h.md](M4_Term2_AI_and_Robotics/03_Data_Literacy_40h.md) — Data Literacy (ครูเหมัน · คาบที่ 1–40)

#### ม.5 ภาคเรียนที่ 1: AI Vision (2 รายวิชา · 80 คาบ)
- [00_Term_Overview.md](M5_Term1_AI_Vision/00_Term_Overview.md) — ภาพรวม 2 รายวิชา (80 คาบ) และแผนสอนคู่ขนาน DL ↔ CV
- [01_Deep_Learning_40h.md](M5_Term1_AI_Vision/01_Deep_Learning_40h.md) — Deep Learning (ครู WSA · คาบที่ 1–40)
- [02_Computer_Vision_40h.md](M5_Term1_AI_Vision/02_Computer_Vision_40h.md) — Computer Vision & Image Processing (ครู WSA · คาบที่ 1–40)

#### ม.5 ภาคเรียนที่ 2: AIoT & Smart Systems (2 รายวิชา · 80 คาบ)
- [00_Term_Overview.md](M5_Term2_AIoT_Smart_Systems/00_Term_Overview.md) — ภาพรวม 2 รายวิชา (80 คาบ)
- [01_AIoT_40h.md](M5_Term2_AIoT_Smart_Systems/01_AIoT_40h.md) — `ว32286` AIoT (ครูสิทธิชัย · คาบที่ 1–40)
- [02_AI_for_Business_40h.md](M5_Term2_AIoT_Smart_Systems/02_AI_for_Business_40h.md) — `ว30286` AI for Business (ครู WSA · คาบที่ 1–40)

#### ม.6 ภาคเรียนที่ 1: AI Innovation (2 รายวิชา · 80 คาบ)
- [00_Term_Overview.md](M6_Term1_AI_Innovation/00_Term_Overview.md) — ภาพรวม 2 รายวิชา (80 คาบ)
- [01_IS1_AI_Next_Gen_and_Prof_Skills_40h.md](M6_Term1_AI_Innovation/01_IS1_AI_Next_Gen_and_Prof_Skills_40h.md) — `I30201` IS 1: AI Next Gen & Professional Skills (ครูสิทธิชัย · คาบที่ 1–40)
- [02_Capstone_Project_40h.md](M6_Term1_AI_Innovation/02_Capstone_Project_40h.md) — Capstone Project (ครู WSA · คาบที่ 1–40)

#### ม.6 ภาคเรียนที่ 2: Future AI Entrepreneur (1 รายวิชา · 40 คาบ)
- [00_Term_Overview.md](M6_Term2_Future_AI_Entrepreneur/00_Term_Overview.md) — ภาพรวมรายวิชา (40 คาบ) และผลลัพธ์รวบยอด
- [01_IS2_Entrepreneur_40h.md](M6_Term2_Future_AI_Entrepreneur/01_IS2_Entrepreneur_40h.md) — `I30202` IS 2: Entrepreneur (ครู WSA · คาบที่ 1–40)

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
