# 🌻 Helianthus annuus Detection Using Hybrid YOLOv11

A complete **hybrid object detection framework** based on **YOLOv11** for accurate detection of **Helianthus annuus (sunflower)** from images.  
The system integrates **CNN-based feature extraction, multi-scale feature fusion, and anchor-free detection**, making it robust, efficient, and suitable for real-world agricultural applications.

---

## 📌 Project Summary

- **Problem Type**: Object Detection  
- **Target Class**: *Helianthus annuus* (Sunflower)  
- **Model Architecture**: YOLOv11 (Hybrid)  
- **Framework**: Ultralytics YOLO  
- **Training Platform**: Google Colab (GPU)  
- **Application Domain**: Agriculture, Botany, Plant Phenotyping  

---

## 🧠 Hybrid YOLOv11 Architecture

YOLOv11 functions as a **hybrid detection model**, consisting of:

- **Backbone**: CNN-based feature extractor  
- **Neck**: PAN/FPN for multi-scale feature aggregation  
- **Head**: Anchor-free detection head for precise localization  

### Advantages
- High detection accuracy  
- Real-time inference  
- Improved generalization for plant imagery  
- Reduced dependency on anchor tuning  

---

## 📂 Dataset Structure

The dataset follows the standard **YOLO format** with normalized bounding boxes.

```text
Data/
├── train/
│   ├── images/
│   └── labels/
├── val/
│   ├── images/
│   └── labels/
└── data.yaml



🛠️ Installation & Requirements
Clone Repository
git clone https://github.com/ihsafy/Face.git
cd Face

Install Dependencies
pip install ultralytics opencv-python matplotlib seaborn pandas numpy


Note: GPU acceleration is recommended for training.

🚀 Model Training

The model is trained using the YOLOv11 nano variant for efficiency and stability.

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

The model is evaluated using standard object detection metrics:

mAP@0.5

mAP@0.5:0.95

Precision

Recall

F1-score

Confusion Matrix

Precision–Recall Curve

Loss Curves

In object detection, mAP@0.5 is treated as accuracy, measuring both classification and localization quality.

📈 Exploratory Data Analysis (EDA)

The following analyses were performed:

Class distribution analysis

Bounding box width distribution

Bounding box height distribution

Training loss convergence

These analyses confirm dataset consistency and stable optimization.

🖼️ Inference on Custom Images

Run inference on any image:

from ultralytics import YOLO

model = YOLO("runs/detect/Helianthus_annuus_YOLOv11_Hybrid/weights/best.pt")
model.predict(source="image.jpg", conf=0.25, save=True)


Detected images are saved automatically with bounding boxes and confidence scores.

📁 Output Directory Structure
runs/detect/Helianthus_annuus_YOLOv11_Hybrid/
├── weights/
│   ├── best.pt
│   └── last.pt
├── results.png
├── confusion_matrix.png
├── precision_recall_curve.png
├── F1_curve.png
└── results.csv

📝 Results Summary

The YOLOv11 hybrid model demonstrates:

High detection accuracy (mAP@0.5)

Strong precision–recall balance

Stable convergence behavior

Robust performance on unseen validation data

🧪 Research Contributions

Application of YOLOv11 hybrid architecture to plant detection

Empirical evaluation using standard detection metrics

Dataset-level EDA to ensure training reliability

End-to-end reproducible detection pipeline

📌 Future Work

Multi-class plant species detection

Edge deployment (Jetson, mobile devices)

Integration with drone-based monitoring systems

Temporal growth analysis using video streams

📄 Citation

If you use this work in academic research, please cite:

Safy, I.H. (2025).
Helianthus annuus Detection Using Hybrid YOLOv11.
GitHub Repository.

👤 Author

IH Safy
Department of Computer Science & Engineering
Aspiring AI / Machine Learning Engineer

📜 License

This project is released for academic and educational use.
For commercial usage, please contact the author.
