# 🌿 VeggieVision: Thai Basil Detection using YOLOv8

VeggieVision คือระบบ Computer Vision สำหรับตรวจจับและจำแนกใบสมุนไพรไทย 3 ชนิด ได้แก่:

- กะเพรา (Holy Basil)
- โหระพา (Thai Basil)
- แมงลัก (Sweet Basil)

โดยใช้เทคนิค Object Detection ด้วย YOLOv8 เพื่อแก้ปัญหาการแยกแยะสมุนไพรที่มีลักษณะคล้ายกัน

---

## 📌 Problem Statement

ใบกะเพรา โหระพา และแมงลัก มีลักษณะคล้ายกันมาก ทำให้เกิดปัญหา:

- เกษตรกรแยกผิด
- ร้านอาหารใช้ผิด
- ผู้บริโภคซื้อผิด

ส่งผลต่อ:

- คุณภาพอาหาร
- ต้นทุน
- ความถูกต้องของ supply chain

VeggieVision ถูกสร้างขึ้นเพื่อแก้ปัญหานี้โดยใช้ AI

---

## 🧠 Features

- Object Detection ด้วย YOLOv8
- Detect ได้หลายใบในภาพเดียว
- รองรับ overlapping objects
- High accuracy fine-grained classification
- ใช้ Weighted Boxes Fusion เพิ่ม accuracy

---

## 🏗 Tech Stack

### Language

Python

### Framework

YOLOv8 (Ultralytics)  
PyTorch  

### Libraries

NumPy  
OpenCV  
PIL  
ensemble-boxes  

---

## 📂 Project Structure

```
VeggieVision/
│
├── G8_VeggieVision.ipynb
├── dataset/
├── runs/
├── models/
├── README.md
└── requirements.txt
```

---

## ⚙ Installation

Clone repo

```bash
git clone https://github.com/yourusername/VeggieVision.git
cd VeggieVision
```

Install dependencies

```bash
pip install ultralytics
pip install torch
pip install numpy
pip install opencv-python
pip install pillow
pip install ensemble-boxes
```

---

## 🚀 Usage

### Train Model

```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")

model.train(
    data="data.yaml",
    epochs=100,
    imgsz=640
)
```

---

### Predict

```python
results = model("image.jpg")
results.show()
```

---

### Weighted Boxes Fusion

```python
from ensemble_boxes import weighted_boxes_fusion
```

ใช้เพื่อรวมผลลัพธ์จากหลาย models

---

## 📊 Evaluation Metrics

ใช้ metrics มาตรฐาน:

- mAP50
- Precision
- Recall

Target:

mAP50 ≥ 80%

---

## 🖼 Example Output

Image → Detect → Bounding Box → Class Label → Confidence Score

---

## 🎯 Applications

สามารถนำไปใช้ใน:

- Smart farming
- Food industry
- Automatic sorting
- Agriculture AI
- Mobile app detection

---

## 📈 Future Improvements

- Deploy Web App
- Deploy Mobile App
- Real-time camera detection
- Increase dataset size
- Train larger model

---

## 👨‍💻 Author

Latte

AI Developer / Computer Vision

---

## 📜 License

MIT License
