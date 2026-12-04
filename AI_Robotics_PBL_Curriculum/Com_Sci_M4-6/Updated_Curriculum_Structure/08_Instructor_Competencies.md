# สมรรถนะและความรู้ความสามารถของผู้สอนรายวิชา (Instructor Competencies) — หลักสูตร Com_Sci_M4-6

> เอกสารฉบับนี้สรุป **ความรู้เชิงวิชาการ ทักษะแพลตฟอร์มเว็บเบส/อุปกรณ์ และสมรรถนะการโค้ช PBL** ที่ **ครูประจำ** ต้องมีในแต่ละรายวิชาทั้ง **11 รายวิชา (440 ชั่วโมง)** สำหรับแผนการเรียนวิทยาศาสตร์-คอมพิวเตอร์ (ปีการศึกษา 2570–2572)

---

## 1. สมรรถนะแกนกลางของครูประจำ (Core Web-Based PBL Competencies)
1. **การสอนแบบ Project-Based Learning (PBL):** บริหารเวลาให้ผู้เรียนลงมือสร้างชิ้นงานจริง **≥ 40% ของเวลาเรียน** (≥ 20 นาที/คาบ), ใช้ Rubric ย่อ 10 คะแนน และทำ Code/Design Review ได้รวดเร็ว
2. **การบริหารจัดการแพลตฟอร์มเว็บเบส (Web-Based Lab Management):** ดูแลบัญชี Google, GitHub, Figma Education Plan และแก้ปัญหาเบราว์เซอร์/อินเทอร์เน็ต/สิทธิ์การเข้าถึง (API Keys/Environment Variables) หน้างานได้คล่อง
3. **การโค้ชการใช้ AI อย่างรับผิดชอบ:** สอนให้ผู้เรียนใช้ AI ช่วยสร้าง UI, ร่างโค้ด หรือดีบักอย่างเข้าใจตรรกะและตรวจสอบความปลอดภัย (ไม่คัดลอกโค้ดที่มีช่องโหว่หรือเปิดเผย Secret Key)

---

## 2. ความรู้และความสามารถของผู้สอนแยกตามรายวิชา (11 รายวิชา)

### ระดับชั้นมัธยมศึกษาปีที่ 4 (4 รายวิชา)

| ลำดับ | รายวิชา (ชั้น/เทอม · ผู้สอน) | ความรู้เชิงวิชาการที่ผู้สอนต้องมี (Knowledge) | ทักษะปฏิบัติและเครื่องมือที่ต้องใช้คล่อง (Skills & Tools) |
| :---: | :--- | :--- | :--- |
| **1** | **การเขียนโปรแกรมคอมพิวเตอร์**<br>*(ม.4/1 · ครูประจำ)* | • แนวคิดเชิงคำนวณ, อัลกอริทึม, ผังงาน (Flowchart)<br>• ไวยากรณ์ Python (ตัวแปร, `if/elif/else`, ลูป, ฟังก์ชัน, `list`/`dict`, File I/O พื้นฐาน) และ Debugging | • **Google Colab**, **Replit**, **GitHub Codespaces** (Python 3 บนเว็บ)<br>• การตรวจโค้ดเบื้องต้นและการอธิบาย Traceback Error ให้ผู้เรียนเข้าใจ |
| **2** | **กราฟิกและการออกแบบเพื่อพัฒนาซอฟต์แวร์**<br>*(ม.4/1 · ครูประจำ)* | • หลักการ UI/UX Design, Design Thinking เบื้องต้น, Color & Typography, Grid/Layout<br>• การสร้าง Persona, User Flow, Wireframe และ Interactive Prototype | • **Figma (Web)** (Auto Layout, Components, Prototyping, Sharing) และ **Canva (Web)**<br>• การโค้ช Usability Critique (วิจารณ์งานออกแบบเชิงสร้างสรรค์) |
| **3** | **การพัฒนาแอพพลิเคชันบนอุปกรณ์พกพา**<br>*(ม.4/2 · ครูประจำ)* | • หลักการออกแบบหน้าจอแอปมือถือ (Mobile UI/Navigation), Event-Driven Programming<br>• การเชื่อมต่อ Local Storage / REST API เบื้องต้น และการทดสอบแอปบนเครื่องจริง | • **Google Stitch (`stitch.withgoogle.com`)** (AI-Assisted UI), **MIT App Inventor / FlutterFlow / Expo Snack (Web)**<br>• การ Build/Preview แอปลงบนสมาร์ตโฟน Android/iOS (QR/APK/Expo Go) |
| **4** | **การเขียนโปรแกรมควบคุมอุปกรณ์อัจฉริยะ**<br>*(ม.4/2 · ครูประจำ)* | • พื้นฐานไฟฟ้า/อิเล็กทรอนิกส์อย่างปลอดภัย, ขา GPIO, Digital/Analog, PWM, I2C<br>• การเขียน **MicroPython** ควบคุมเซนเซอร์, จอแสดงผล, มอเตอร์ และ Wi-Fi Web Server | • **Wokwi (Web ESP32 Simulator)**, **ViperIDE (WebSerial)**, Thonny IDE<br>• **UP SKILL CodeSense IoT: Smart Device Kit** (ต่อวงจร, แฟลชเฟิร์มแวร์ และแก้ปัญหาเชื่อมต่อ USB/Driver) |

---

### ระดับชั้นมัธยมศึกษาปีที่ 5 (4 รายวิชา)

| ลำดับ | รายวิชา (ชั้น/เทอม · ผู้สอน) | ความรู้เชิงวิชาการที่ผู้สอนต้องมี (Knowledge) | ทักษะปฏิบัติและเครื่องมือที่ต้องใช้คล่อง (Skills & Tools) |
| :---: | :--- | :--- | :--- |
| **5** | **ว32293 การจัดการระบบฐานข้อมูล**<br>*(ม.5/1 · ครูประจำ)* | • แนวคิด RDBMS, ER-Diagram, Normalization (1NF–3NF), Primary/Foreign Key<br>• คำสั่ง **SQL** (DDL/DML, CRUD, `JOIN`, `GROUP BY`, Aggregate Functions) และ SQL Injection Prevention | • **SQLite Online**, **Supabase (Web SQL Editor & Auth/RLS เบื้องต้น)**, **dbdiagram.io / draw.io (Web)**<br>• การออกแบบ Schema สำหรับเว็บและแอปมือถือ |
| **6** | **ระบบเครือข่ายและความปลอดภัยทางเทคโนโลยี**<br>*(ม.5/1 · ครูประจำ)* | • โมเดล TCP/IP, DNS, HTTP/HTTPS, TLS, สถาปัตยกรรม Client–Server<br>• ช่องโหว่ **OWASP Top 10** (SQLi, XSS, CSRF), Password Hashing, JWT, PDPA และจริยธรรมไซเบอร์ | • **TryHackMe / PortSwigger Web Academy (Web Labs)**, **Browser DevTools** (Network/Headers/Cookies), Web Network Simulators<br>• **UP SKILL NetLab: Network & Security Demo Kit** (สาธิต Packet / Router / Switch อย่างปลอดภัยใน Sandbox) |
| **7** | **I30201 การศึกษาค้นคว้าฯ 1 (พัฒนานวัตกรรมซอฟต์แวร์)**<br>*(ม.5/2 · ครูประจำ · คู่ขนานเว็บแอป)* | • การวิจัยปัญหาผู้ใช้, System Architecture & API Contract Design<br>• การบริหารโปรเจกต์ซอฟต์แวร์แบบ Agile/Kanban และ Git Workflow (Branch/PR) | • **GitHub + GitHub Projects (Kanban)**, **GitHub Codespaces**, **Figma (Web)**<br>• การโค้ชโครงงานวิจัยและเชื่อมโยงผลผลิตเข้ากับเว็บแอปในวิชาคู่ขนาน |
| **8** | **การพัฒนาเว็บแอปพลิเคชัน**<br>*(ม.5/2 · ครูประจำ · คู่ขนาน I30201)* | • HTML/CSS/JavaScript สมัยใหม่, Frontend Framework พื้นฐาน<br>• Backend REST API, Authentication (Login/Session/RBAC), การเชื่อมต่อฐานข้อมูล SQL และ Secure Coding | • **StackBlitz / Replit / GitHub Codespaces (Web IDE)**, GitHub, **Vercel / Render (Web Deploy)**<br>• การตั้งค่า Environment Variables และดีบัก CORS / API Error / Deployment Log |

---

### ระดับชั้นมัธยมศึกษาปีที่ 6 (3 รายวิชา)

| ลำดับ | รายวิชา (ชั้น/เทอม · ผู้สอน) | ความรู้เชิงวิชาการที่ผู้สอนต้องมี (Knowledge) | ทักษะปฏิบัติและเครื่องมือที่ต้องใช้คล่อง (Skills & Tools) |
| :---: | :--- | :--- | :--- |
| **9** | **I30202 การสื่อสารและนำเสนอ (พัฒนานวัตกรรมซอฟต์แวร์)**<br>*(ม.6/1 · ครูประจำ)* | • การออกแบบ User Acceptance Testing (UAT), การเก็บและวิเคราะห์ Feedback<br>• การเขียนรายงานวิจัย/เอกสารซอฟต์แวร์ (`README.md`) และเทคนิค **Startup Pitching** | • **GitHub (Web)**, **Google Workspace (Web)**, **Canva / Gamma (Pitch Deck)**<br>• การโค้ชการพูดนำเสนอ, การสาธิตซอฟต์แวร์สด (Live Demo) และจัด Mock Panel |
| **10** | **ว33289 นวัตกรรมและเทคโนโลยีในยุคดิจิทัล**<br>*(ม.6/1 · ครูประจำ)* | • การประยุกต์ใช้ **AI API (Gemini API)**, Structured Output, Multimodal<br>• พื้นฐาน **CI/CD**, Container/Docker, Cloud Computing (BaaS/Serverless) และ Workflow Automation | • **Google AI Studio**, **GitHub Actions**, **Play with Docker / Cloud Run**, **Firebase / Supabase**, **n8n Cloud / Make**<br>• การจัดการ API Key/Secrets อย่างปลอดภัยและควบคุมโควตาการใช้งาน |
| **11** | **ว33290 โปรแกรมคอมพิวเตอร์เพื่องานกราฟิก**<br>*(ม.6/2 · ครูประจำ)* | • หลักการ Graphic Design, Visual Identity / Product Branding, Raster vs Vector<br>• การออกแบบสื่อการตลาด, Pitch Deck ระดับมืออาชีพ และ Portfolio ยื่น TCAS/สมัครงาน | • **Photopea (Web)**, **Canva (Web)**, **Figma (Web)**, **Framer / Notion / Google Sites (Web Portfolio)**<br>• การวิจารณ์งานออกแบบและตรวจเช็กความครบถ้วนของ Portfolio นักเรียนรายบุคคล |

---

## 3. แผนเตรียมความพร้อมครูประจำ (Teacher Onboarding & Upskilling)
- **ระดับ ม.4 (Code, UI/UX, Mobile & ESP32):** ฝึกใช้ Google Colab, Figma, Google Stitch + App Inventor/FlutterFlow และ **UP SKILL CodeSense IoT** ร่วมกับ Wokwi/ViperIDE
- **ระดับ ม.5 (DB, Security, Full-Stack & IS 1):** ฝึกใช้ Supabase/SQLite Online, PortSwigger/TryHackMe Labs (เน้นความปลอดภัย), GitHub Projects/Codespaces และ Deploy บน Vercel/Render
- **ระดับ ม.6 (AI API, DevOps, Branding & Portfolio):** ฝึกใช้ Google AI Studio (Gemini API), GitHub Actions/Docker, n8n/Make และ Photopea/Framer สำหรับงาน Branding & Portfolio
