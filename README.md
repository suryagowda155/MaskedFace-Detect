# 😷 Masked Face Emotion Detection

## 📖 Overview
The **Masked Face Emotion Detection System** is an AI-powered application that identifies human emotions even when the lower part of the face is covered by a mask. It combines multiple deep learning models — **ResNet18**, **VGG16**, **AlexNet**, and **SqueezeNet** — to detect emotions like *happy, sad, angry, neutral, fear, disgust,* and *surprise* using masked facial images.  
This system addresses the post-pandemic challenge of emotion recognition under occlusion, improving human–computer interaction in real-world applications.

---

## 🧠 Features
- 🎭 Detects emotions from **masked faces**.
- 🧩 Integrates **multiple CNN models** for robust prediction.
- 🗳️ Uses **majority voting** for accurate final emotion classification.
- 🪄 Provides a **Tkinter-based GUI** for easy use.
- 📊 Displays individual model predictions and confidence scores.
- 💻 Supports both image upload and webcam inputs.
- 🧾 Offers explainable results with Grad-CAM visualizations.

---

## ⚙️ Tech Stack
| Layer | Technologies Used |
|:------|:------------------|
| **Frontend (GUI)** | Tkinter (Python) |
| **Backend (Models)** | PyTorch / TensorFlow |
| **Image Processing** | OpenCV, Pillow |
| **Programming Language** | Python 3.10+ |
| **Libraries** | NumPy, Torchvision, scikit-learn, matplotlib |
| **Dataset** | JAFFE Dataset with synthetically masked images |

---

## 🏗️ System Workflow
1. **Image Input** – User uploads a masked facial image.
2. **Preprocessing** – Image is resized, normalized, and augmented.
3. **Feature Extraction** – Deep CNNs extract visual features.
4. **Emotion Prediction** – Each model predicts emotion probabilities.
5. **Majority Voting** – Final emotion is chosen based on model consensus.
6. **Display Output** – Results and confidence scores are shown via GUI.

---

## 💡 Model Architecture
- **ResNet18, VGG16, AlexNet, and SqueezeNet** pretrained on ImageNet.
- Fine-tuned for emotion classification using **masked JAFFE dataset**.
- **Softmax layer** for multi-class classification.
- **Cross-entropy loss** and **Adam optimizer** for training.
- Accuracy measured via precision, recall, F1-score, and confusion matrix.

---

## 🧰 Installation & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/yourusername/masked-face-emotion-detection.git
cd masked-face-emotion-detection
2️⃣ Create Environment
bash
Copy code
conda create -n emotion_env python=3.10
conda activate emotion_env
3️⃣ Install Dependencies
bash
Copy code
pip install torch torchvision scikit-learn pillow opencv-python matplotlib tkinter
4️⃣ Run the GUI
bash
Copy code
python main_gui.py
🧪 Testing
Testing was performed at multiple levels:

Unit Testing: Verified preprocessing, model loading, and prediction modules.

Integration Testing: Checked smooth data flow from image upload to prediction.

System Testing: Ensured GUI responsiveness and accurate results.

Automation Testing: Used scripts to batch-test predictions and logging.

✅ Accuracy Achieved: 75–85% on masked datasets
✅ Latency: Real-time prediction (~1–2 seconds per image)

🧩 Project Structure
Copy code
Masked-Face-Emotion-Detection/
│
├── dataset/
│   └── My_JAFFE/
│
├── models/
│   ├── train_resnet18.py
│   ├── train_vgg16.py
│   ├── train_alexnet.py
│   └── train_squeezenet.py
│
├── gui/
│   └── main_gui.py
│
├── results/
│   ├── confusion_matrix.png
│   ├── gradcam_visuals/
│   └── logs/
│
├── requirements.txt
└── README.md
🧩 Hardware & Software Requirements
Minimum
Processor: Intel i3 / AMD equivalent

RAM: 4 GB

OS: Windows 10 / Ubuntu 20.04

GPU: Optional

Recommended
Processor: Intel i5 or above

RAM: 8–16 GB

GPU: NVIDIA GTX 1650 or higher

IDE: VS Code / PyCharm

🔒 Security & Ethics
All data processed locally; no cloud upload.

Designed for research and assistive applications, not surveillance.

User privacy and ethical AI principles maintained.

🌱 Future Enhancements
📹 Real-time emotion recognition from video streams.

👥 Multi-face detection for group analysis.

☁️ Cloud and mobile deployment (Flask/Django).

🧠 Integration with voice or physiological data.

📊 Advanced GUI with analytics and reporting.

👩‍💻 Contributors
Project Team: Dept. of CSE, GPT Tumakuru (2022–23)

Guide: Faculty of Computer Science & Engineering

Developed Using: Python, PyTorch, Tkinter, OpenCV

🏁 Conclusion
This project successfully detects human emotions from masked facial images using deep learning.
It demonstrates the potential of AI in human–computer interaction, healthcare, and education by providing an accurate, interpretable, and easy-to-use emotion recognition system.

