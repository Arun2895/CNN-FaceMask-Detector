# 😷 FaceMask Detector

A lightweight Convolutional Neural Network (CNN) built to automatically detect whether a person is wearing a face mask or not. This project focuses on creating an efficient, high-accuracy model that works well in real-time scenarios such as surveillance systems, office entry points, and public safety applications.

The model is trained on the Kaggle Face Mask Dataset, which contains labeled images of people with and without masks. Using TensorFlow/Keras, the pipeline includes preprocessing, data augmentation, model training, evaluation, and prediction — achieving around 92% accuracy on unseen validation data.

---
## 📂 Dataset

### 📌 Source  
🔗 **Kaggle Dataset:**  
https://www.kaggle.com/datasets/omkargurav/face-mask-dataset

---

### 📥 Download via Kaggle API (Colab)
```bash
mkdir ~/.kaggle
cp kaggle.json ~/.kaggle/
chmod 600 ~/.kaggle/kaggle.json
```

###  💻 Dependencies Used
```bash
pip install tensorflow opencv-python numpy pandas matplotlib scikit-learn pillow
```

---

### 🚀 Model Overview
* **Model Architecture:** Built using a **Convolutional Neural Network (CNN)**.
* **Classification Task:** Performs **Binary Image Classification** (Mask vs. No Mask).
* **Robustness:** Uses **image augmentation** for improved generalization and robustness.
* **Performance:** Achieves approximately **92% accuracy** on validation data.
* **Deployment Ready:** Lightweight and optimized for **real-time deployment** on low-compute devices.

### 🛠️ Environment
* **Environment:** Google Colab
* **Hardware:** GPU: **NVIDIA T4**
* **Frameworks:** **TensorFlow 2.x + Keras**
