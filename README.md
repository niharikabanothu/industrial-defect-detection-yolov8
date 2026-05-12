## Industrial Defect Detection System using YOLOv8

An end-to-end computer vision system for automated surface defect detection on industrial materials (steel, PCB, fabric). Built for real-time quality inspection workflows in manufacturing environments.

## 🎯 Problem Statement

Manual quality inspection in factories is slow, inconsistent, and expensive. This project automates defect detection using deep learning, enabling real-time inspection at industrial scale.

## 🛠️ Tech Stack

- **Deep Learning:** YOLOv8 (Ultralytics)
- **Computer Vision:** OpenCV
- **Backend:** FastAPI
- **Frontend Dashboard:** Streamlit
- **Dataset:** NEU Surface Defect Database

## 🔑 Key Features

- Real-time defect detection with bounding box visualization
- Multi-class classification across 6 defect types (cracks, scratches, pitted surface, inclusions, patches, rolled-in scale)
- FastAPI REST endpoint for production integration
- Interactive Streamlit dashboard for quality inspectors
- Modular architecture designed for factory deployment

## 📊 Model Performance

- Architecture: YOLOv8n (nano variant for edge deployment)
- Target mAP@0.5: ~92%
- Inference speed: Real-time on standard GPU

## 🚀 Pipeline

1. Image input (upload or camera feed)
2. Preprocessing with OpenCV
3. YOLOv8 inference for defect localization
4. Bounding box overlay with class labels and confidence scores
5. Result rendering on Streamlit dashboard

## 📁 Project Structure

​```
├── data/                  # Dataset
├── models/                # Trained YOLOv8 weights
├── src/
│   ├── train.py          # Training pipeline
│   ├── inference.py      # Inference module
│   └── api.py            # FastAPI endpoint
├── app.py                # Streamlit dashboard
├── requirements.txt
└── README.md
​```

## 🔧 Setup (Coming Soon)

Installation and usage instructions will be added once the implementation is finalized.

## 👤 Author

**Niharika Banothu**  
M.Tech AI, NIT Bhopal  
[LinkedIn](https://linkedin.com/in/niharikabanothu) | [GitHub](https://github.com/niharikabanothu)

## 📌 Status

🚧 Active Development — Core pipeline in progress
