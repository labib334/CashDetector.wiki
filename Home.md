
# 🧠 CashDetector – Bangladeshi Cash Detection AI

## 📘 Overview
**CashDetector** is an AI-powered mobile application designed to detect **Bangladeshi currency notes** from images.  
The system uses a **trained deep learning model** (via Teachable Machine and TensorFlow) that can identify various denominations in real-time from a camera feed or image upload.

---

## ⚙️ Features
- 📸 Real-time image-based currency recognition  
- 🧠 Uses a trained TensorFlow Lite (`.tflite`) model  
- 🪙 Supports detection of Bangladeshi notes: ৳2, ৳5, ৳10, ৳20, ৳50, ৳100, ৳500, ৳1000  
- 📲 Android app built with Gradle and Python backend integration  
- 🧩 Works offline with on-device model  
- 💾 Fast and lightweight mobile inference  

---

## 🧩 Technology Stack

| Layer | Technology |
|--------|-------------|
| **Model Training** | Python, TensorFlow, Teachable Machine |
| **Backend** | Python |
| **Mobile App** | Android (Kotlin / Java) |
| **Build System** | Gradle, Codemagic CI/CD |
| **Version Control** | Git & GitHub |

---

## 🧠 Model Training Process
1. Collected dataset of Bangladeshi currency images for each denomination.  
2. Used **Google Teachable Machine** to train a classification model.  
3. Exported the trained model as **TensorFlow Lite (.tflite)** format.  
4. Integrated the model inside the Android app under `assets/` folder.  
5. Tested accuracy under various lighting and image conditions.

---

## 🧰 Project Structure

![Flow Diagram](images/first.png)

