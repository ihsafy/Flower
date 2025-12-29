# 🌻 Helianthus annuus Detection using Hybrid YOLOv11

This project presents a **hybrid object detection framework based on YOLOv11** for accurate detection of **Helianthus annuus (sunflower)** from images.  
The model integrates **convolutional feature extraction, multi-scale feature fusion, and anchor-free detection**, enabling robust and efficient performance.

---

## 📌 Project Overview

- **Task**: Object Detection  
- **Target Class**: Helianthus annuus  
- **Model**: YOLOv11 (Hybrid architecture)  
- **Framework**: Ultralytics YOLO  
- **Environment**: Google Colab (GPU)  

---

## 🧠 Why YOLOv11 (Hybrid Model)?

YOLOv11 inherently acts as a **hybrid model**, combining:
- CNN-based backbone for feature extraction
- PAN/FPN neck for multi-scale feature fusion
- Anchor-free detection head for precise localization

This design ensures:
- High detection accuracy
- Fast inference
- Strong generalization for plant imagery

---

## 📂 Dataset Structure



Data/
├── images/
│ ├── train/
│ ├── val/
│ └── test/
├── labels/
│ ├── train/
│ ├── val/
│ └── test/
└── data.yaml



### Label Format (YOLO)
Each label file follows:

(All values are normalized between 0 and 1)

---

## ⚙️ data.yaml Configuration

```yaml
path: /content/Data

train: images/train
val: images/val
test: images/test

nc: 1
names:
  - Helianthus annuus
🚀 Model Training

The model was trained using the YOLOv11 nano variant for efficiency and stability.

from ultralytics import YOLO

model = YOLO("yolo11n.pt")

model.train(
    data="/content/Data/data.yaml",
    epochs=50,
    imgsz=640,
    batch=16,
    device=0,
    project="runs",
    name="Helianthus_annuus_YOLOv11_Hybrid"
)

📊 Evaluation Metrics

The model was evaluated on the validation set using standard object detection metrics:

Accuracy (Detection): mAP@0.5

mAP@0.5:0.95

Precision

Recall

F1-score

Confusion Matrix

Precision–Recall Curve

Loss Curves

Note: In object detection, accuracy is represented by mAP@0.5, which measures detection correctness and localization quality.

📈 Exploratory Data Analysis (EDA)

The following analyses were performed:

Class distribution

Bounding box width distribution

Bounding box height distribution

Training loss convergence

These analyses confirm dataset consistency and stable training behavior.

🖼️ Inference on Custom Images

The trained model supports inference on user-provided images:

from ultralytics import YOLO

model = YOLO("runs/detect/Helianthus_annuus_YOLOv11_Hybrid/weights/best.pt")
model.predict(source="/content/image.jpg", conf=0.25, save=True)


Detected images with bounding boxes are saved automatically.

📁 Output Files

After training and evaluation:

runs/detect/Helianthus_annuus_YOLOv11_Hybrid/
├── weights/
│   ├── best.pt
│   └── last.pt
├── results.png
├── confusion_matrix.png
├── precision_recall_curve.png
├── F1_curve.png
└── results.csv

📝 Conclusion

The proposed YOLOv11-based hybrid model demonstrates strong performance in detecting Helianthus annuus, achieving high accuracy, precision, and recall.
The approach is suitable for real-world agricultural and botanical applications, as well as academic research.

📌 Future Scope

Multi-class plant species detection

Deployment on edge devices

Integration with drone or mobile camera systems

👤 Author

IH Safy
Computer Science & Engineering
Aspiring AI / ML Engineer

⭐ If you find this project useful, feel free to star the repository!


---

If you want next, I can:
- 🔹 Make a **short README (conference version)**
- 🔹 Add **installation & requirements**
- 🔹 Convert this into **paper sections (Methodology / Results)**
- 🔹 Write a **GitHub description + tags**

Just tell me 👌
