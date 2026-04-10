[README.md](https://github.com/user-attachments/files/26621234/README.md)
# Deepfake_Detection# 🕵️ DeepFake Detection using EfficientNetB0

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange?logo=tensorflow)
![Platform](https://img.shields.io/badge/Platform-Google%20Colab-yellow?logo=googlecolab)
![Status](https://img.shields.io/badge/Status-In%20Progress-green)

A deep learning system that detects AI-generated (deepfake) faces in images using **EfficientNetB0** for classification and **MTCNN** for face detection.

---

## 📌 Table of Contents

- [About the Project](#about-the-project)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Team Members](#team-members)
- [Contributing](#contributing)

---

## 📖 About the Project

Deepfakes are AI-generated media where a person's face is swapped or manipulated — often indistinguishable from real images. This project builds a pipeline to automatically detect such fakes using transfer learning.

The model is trained to classify an image as either:
- ✅ **Real** — authentic photograph
- ❌ **Fake** — AI-generated / manipulated face

---

## ⚙️ How It Works

The pipeline has 3 main steps:

### Step 1 — Face Extraction (MTCNN)
- Uses **MTCNN** (Multi-task Cascaded Convolutional Network) to detect and crop the face from an input image
- Removes the background so the model focuses only on the face
- Resizes the cropped face to **224×224** pixels

### Step 2 — Preprocessing
- Converts the image to RGB format using **OpenCV**
- Applies EfficientNet's built-in `preprocess_input` for normalization

### Step 3 — Detection (EfficientNetB0)
- Uses a **pretrained EfficientNetB0** (trained on ImageNet) as the base — frozen layers
- Adds custom classification head:
  - `GlobalAveragePooling2D`
  - `Dropout(0.5)` to prevent overfitting
  - `Dense(1, activation='sigmoid')` — outputs a probability (0 = Real, 1 = Fake)
- Compiled with `adam` optimizer and `binary_crossentropy` loss
- EfficientNetB0 is specifically chosen because it's excellent at spotting tiny **texture and pixel-level artifacts** that GANs leave behind

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.12 | Core language |
| TensorFlow / Keras | Model building & training |
| EfficientNetB0 | Transfer learning backbone |
| MTCNN | Face detection |
| OpenCV (cv2) | Image loading & processing |
| NumPy | Array operations |
| Matplotlib | Visualization |
| Google Colab | Development environment |

---

## 📁 Project Structure

```
deepfake-detection/
│
├── DeepFakeDetection.ipynb   # Main notebook (Colab)
├── README.md                  # This file
└── assets/                    # (Optional) sample images for testing
```

---

## 🚀 Getting Started

### Run on Google Colab (Recommended)

1. Click the badge or open `DeepFakeDetection.ipynb` in Colab
2. Run all cells top to bottom
3. The notebook will automatically install dependencies:
   ```bash
   pip install mtcnn
   ```

### Run Locally

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/deepfake-detection.git
cd deepfake-detection

# Install dependencies
pip install tensorflow mtcnn opencv-python matplotlib numpy

# Open the notebook
jupyter notebook DeepFakeDetection.ipynb
```

---

## 👥 Team Members

| Name | Role |
|------|------|
| [HARSH JHA,SYED HAQUE] | Model Architecture & Training |
| [PRAKITESH BAKSHI] | Data Collection & Preprocessing |
| [ADITYA ROY] | Evaluation & Testing |

> 📝 Update this table with your actual names and roles!

---

## 🤝 Contributing

We use GitHub for collaboration. Here's the workflow for team members:

1. **Clone the repo**
   ```bash
   git clone https://github.com/YOUR_USERNAME/deepfake-detection.git
   ```

2. **Always pull before starting work**
   ```bash
   git pull origin main
   ```

3. **Create a new branch for your changes**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Commit and push**
   ```bash
   git add .
   git commit -m "Add: brief description of your change"
   git push origin feature/your-feature-name
   ```

5. **Open a Pull Request** on GitHub and request a review

---

## 📄 License

This project is for academic purposes only.

---

<p align="center">Made with ❤️ for our ML course project</p>
