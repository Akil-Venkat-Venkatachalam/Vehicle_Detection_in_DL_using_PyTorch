# 🚗 Vehicle Detection using YOLOv8 and PyTorch

This project implements a **deep learning object detection system** to detect vehicles in images using the **YOLOv8** model (Ultralytics) with **PyTorch**.  
The model is fine-tuned on the [Kaggle Vehicles Detection Dataset](https://www.kaggle.com/) for high accuracy in detecting different types of vehicles.

---

## 📂 Project Structure

---

## 📊 Dataset

The dataset consists of labeled images of vehicles in YOLO format. The `dataset.yaml` file contains:
- **Path to train/val/test images**
- **Class names** (e.g., car, truck, bus, motorcycle, etc.)

---

## ⚙️ Installation

1. Clone the repository:
git clone https://github.com/yourusername/vehicle-detection-yolov8.git
cd vehicle-detection-yolov8

---

## Download the Kaggle dataset and place it in:

/kaggle/input/vehicledetection/VehiclesDetectionDataset/

---

## 🖥️ Usage
Training
from ultralytics import YOLO

model = YOLO('yolov8s.pt')  # Load pretrained YOLOv8 small
model.train(
    data='dataset.yaml',
    epochs=5,
    imgsz=640,
    batch=16,
    device='cuda'
)

Testing / Inference
results = model('test_image.jpg')  # Run detection
results[0].show()                  # Show predictions with bounding boxes

## 🧠 Model Details

Base Model: yolov8s.pt pretrained on COCO dataset

Training Epochs: 5

Image Size: 640×640

Batch Size: 16

Device: GPU (CUDA) if available

## 📈 Results

Detection Output: Bounding boxes with confidence scores

Example:


(Replace with actual output image from your results)

## 📌 Key Features

Fine-tuned YOLOv8 model for vehicle detection

Supports real-time and batch image detection

Easy to train on custom datasets

Bounding box visualization with OpenCV + Matplotlib

## 🙌 Acknowledgements

Ultralytics YOLOv8

Kaggle Vehicles Detection Dataset
