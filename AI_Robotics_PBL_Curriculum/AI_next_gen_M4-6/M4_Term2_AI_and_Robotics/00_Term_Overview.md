# ภาพรวมหลักสูตร ม.4 ภาคเรียนที่ 2 (AI Next Gen) — 3 รายวิชา · 120 ชั่วโมง

> **โครงสร้างหลักสูตร ม.4 ภาคเรียนที่ 2:** แบ่งออกเป็น **3 รายวิชาหลัก** รายวิชาละ **40 ชั่วโมง (40 คาบ · 2 คาบ/สัปดาห์ · 1.0 หน่วยกิต)** รวมทั้งหมด **120 คาบ (3.0 หน่วยกิต)** โดยทุกคาบจัดการเรียนรู้แบบ Project-Based Learning (PBL) ที่มีเวลาทำโครงงานปลายคาบ ≥ 40% ของเวลาเรียน (≥ 20 นาที/คาบ)

---

## 1. ตารางสรุปทั้ง 3 รายวิชา (ม.4 ภาคเรียนที่ 2)

| ลำดับ | รหัสวิชา | ชื่อรายวิชา | ครูผู้สอน | เวลาเรียน / นก. | เครื่องมือและอุปกรณ์หลัก | ไฟล์แผนการสอน (40 คาบ) |
| :---: | :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | **ว** *(รอฝ่ายวิชาการ)* | **Robotic Engineer** | ครู WSA | 40 ชม. / 1.0 นก. | **NULLLAB Maker-ESP32-Pro** (มีไดรเวอร์มอเตอร์ SS6625E ในตัว), **Red 2WD Aluminum Smart Robot Car Chassis Kit**, เซนเซอร์ Ultrasonic / IR Line Tracking, Servo, แบตเตอรี่ Li-ion 2S, Thonny IDE (MicroPython) | [01_Robotic_Engineer_40h.md](01_Robotic_Engineer_40h.md) |
| 2 | **ว** *(รอฝ่ายวิชาการ)* | **Machine Learning** | ครู WSA *(คู่ขนาน Data Literacy)* | 40 ชม. / 1.0 นก. | Google Teachable Machine, Google Colab (`scikit-learn`, `pandas`, `joblib`), **Waveshare ESP32-S3-Touch-LCD-1.28** (QMI8658 6-axis IMU & จอสัมผัสวงกลม) | [02_Machine_Learning_40h.md](02_Machine_Learning_40h.md) |
| 3 | **ว** *(รอฝ่ายวิชาการ)* | **Data Literacy** | ครู WT (**ครูเหมัน**) *(คู่ขนาน ML)* | 40 ชม. / 1.0 นก. | Google Sheets / Google Forms, CSV, **SQLite Database**, **Python FastAPI**, Telegram/LINE/Discord Webhook | [03_Data_Literacy_40h.md](03_Data_Literacy_40h.md) |

---

## 2. แผนการสอนคู่ขนาน (Co-Teaching Sync: Machine Learning ↔ Data Literacy)

| ช่วงเวลา | Data Literacy (ครู WT - ครูเหมัน) | Machine Learning (ครู WSA) | จุดเชื่อมโยงร่วมกัน (Sync Point) |
|---|---|---|---|
| **สัปดาห์ 1–4** | ชนิดข้อมูล, Data Cleaning, สถิติ & Outlier | AI/ML/DL, Rule-based vs ML, ML Workflow | ใช้ชุดข้อมูลตัวอย่างเดียวกันอธิบายผลกระทบของข้อมูลสกปรกต่อโมเดล |
| **สัปดาห์ 5–8** | เก็บข้อมูลจริงด้วยแบบสอบถาม → **ไฟล์ CSV ที่สะอาด** | เตรียมฟีเจอร์/ติดป้าย + Teachable Machine + **IMU ESP32-S3** | **ส่งต่อไฟล์ CSV** จาก Data Literacy ไปใช้ฝึกโมเดลใน Machine Learning |
| **สัปดาห์ 9–14** | ออกแบบ **SQLite Database** + บันทึก/สืบค้นข้อมูล | ฝึกโมเดล **`scikit-learn`** (Decision Tree / k-NN / Regression) | ใช้ข้อมูลจาก CSV/SQLite มาเทรนและปรับปรุงโมเดล |
| **สัปดาห์ 15–18** | สร้าง **FastAPI Backend + ระบบแจ้งเตือน** (Telegram/LINE) | วัดผล (Confusion Matrix) + **Export โมเดล (`joblib`)** | **Joint Project:** นำโมเดล ML ใส่ใน FastAPI เพื่อทำนายและแจ้งเตือนอัตโนมัติ |
