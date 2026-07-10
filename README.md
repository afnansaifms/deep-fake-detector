# Deep Fake Detector

A web-based application built with **Flask** and **Keras/TensorFlow** that allows users to upload images to detect whether they are genuine or deepfakes. 

---

## 🚀 Features

*   **User-Friendly Web Interface:** Simple HTML/CSS frontend for effortless image uploads.
*   **Deep Learning Backend:** Utilizes a pre-trained Keras model (`deepfake_model.h5`) for binary classification (Real vs. Fake).
*   **Deployment Ready:** Includes configuration files (`Procfile`, `runtime.txt`) tailored for hosting platforms like Heroku.

---

## 🛠️ Tech Stack

*   **Frontend:** HTML5, CSS3
*   **Backend:** Python, Flask
*   **Machine Learning:** TensorFlow, Keras

---

## 📂 Project Structure

```text
deep-fake-detector/
│
├── static/
│   └── uploads/          # Directory where uploaded images are temporarily stored
├── templates/            # HTML templates for the Flask app
├── .gitattributes        # Git configuration for tracking large files (LFS)
├── app.py                # Main Flask application logic
├── deepfake_model.h5    # Pre-trained CNN model for deepfake detection
├── Procfile              # Process file for production deployment (e.g., Heroku)
├── requirements.txt      # Python dependencies
└── runtime.txt           # Python runtime version specification

## 💻 Getting Started

### Prerequisites

Make sure you have **Python 3.x** installed on your system.

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/afnansaifms/deep-fake-detector.git](https://github.com/afnansaifms/deep-fake-detector.git)
   cd deep-fake-detector
