# ภาพรวมหลักสูตร ม.5 ภาคเรียนที่ 1 (AI Next Gen) — 2 รายวิชา · 80 ชั่วโมง

> **โครงสร้างหลักสูตร ม.5 ภาคเรียนที่ 1:** แบ่งออกเป็น **2 รายวิชาหลัก** รายวิชาละ **40 ชั่วโมง (40 คาบ · 2 คาบ/สัปดาห์ · 1.0 หน่วยกิต)** รวมทั้งหมด **80 คาบ (2.0 หน่วยกิต)** สอนคู่ขนานกันโดย **ครู WSA** ทุกคาบจัดการเรียนรู้แบบ Project-Based Learning (PBL) ที่มีเวลาทำโครงงานปลายคาบ ≥ 40% ของเวลาเรียน (≥ 20 นาที/คาบ)

---

## 1. ตารางสรุปทั้ง 2 รายวิชา (ม.5 ภาคเรียนที่ 1)

| ลำดับ | รหัสวิชา | ชื่อรายวิชา | ครูผู้สอน | เวลาเรียน / นก. | เครื่องมือและอุปกรณ์หลัก | ไฟล์แผนการสอน (40 คาบ) |
| :---: | :---: | :--- | :---: | :---: | :--- | :--- |
| 1 | **ว** *(รอฝ่ายวิชาการ)* | **Deep Learning** | ครู WSA | 40 ชม. / 1.0 นก. | Google Colab (GPU), TensorFlow / Keras, TFLite Micro, TensorFlow Playground, **Waveshare ESP32-S3-Touch-LCD-1.28** (MNIST จอสัมผัส & TinyML) `[เสริม]` | [01_Deep_Learning_40h.md](01_Deep_Learning_40h.md) |
| 2 | **ว** *(รอฝ่ายวิชาการ)* | **Computer Vision & Image Processing** | ครู WSA | 40 ชม. / 1.0 นก. | Google Colab (GPU), OpenCV, Ultralytics YOLO, MobileNet, Streamlit / Gradio, เว็บแคม, **Python `pyserial` + Arduino (Uno/Nano, Servo SG90, Relay 5V, LED, Buzzer)** `[เสริม]` | [02_Computer_Vision_40h.md](02_Computer_Vision_40h.md) |

---

## 2. แผนการสอนคู่ขนาน (Co-Teaching Sync: Deep Learning ↔ Computer Vision & Image Processing)

| ช่วงเวลา | Deep Learning (ครู WSA) | Computer Vision & Image Processing (ครู WSA) | จุดเชื่อมโยงร่วมกัน (Sync Point) |
|---|---|---|---|
| **สัปดาห์ 1–4** | ทบทวน ML, `numpy` Array, ตั้งค่า Colab GPU | ภาพดิจิทัล (Pixel = Matrix), OpenCV Preprocessing | เข้าใจตรงกันว่าภาพจาก OpenCV คือ `numpy` Array ที่ป้อนเข้าโครงข่าย |
| **สัปดาห์ 5–8** | Neural Network, Activation/Loss, Keras (MNIST) + **จอสัมผัส ESP32-S3** | ประเภทงาน CV + **เก็บ & เตรียม Dataset ≥ 100 ภาพ/คลาส** | เตรียม Dataset ของทีมให้พร้อมและสะอาดด้วย OpenCV ก่อนฝึกโมเดล |
| **สัปดาห์ 9–13** | Overfitting, Dropout, Augmentation, **CNN (Conv/Pool)** | ฝึกโมเดลด้วย Dataset ทีม + **Confusion Matrix / Error Analysis** | นำ Augmentation และ CNN จาก DL มาแก้จุดทายผิดที่พบใน Error Analysis |
| **สัปดาห์ 14–18** | **Transfer Learning (MobileNet)** + TinyML (TFLite Micro) + Export โมเดล | **YOLO Object Detection** + **สั่งงาน Arduino (`pyserial`)** + Deploy เว็บแคม/Gradio | นำโมเดล MobileNet ที่ฝึกเสร็จจาก DL มาประกอบเป็นระบบกล้อง AI สั่งงานฮาร์ดแวร์จริง |
