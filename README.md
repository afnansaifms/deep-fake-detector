# Deep Fake Detector

A web-based deepfake image detection application built with **Flask** and **TensorFlow/Keras** that classifies uploaded images as **Real** or **Fake** using a trained CNN model.

## 🚀 Features

- Detects whether an uploaded image is **Real** or **Fake** using a CNN-based deep learning model.
- Simple and responsive web interface for image uploads and real-time predictions.
- Flask backend for seamless model inference and request handling.
- Deployment-ready configuration with `Procfile` and `runtime.txt` for platforms like Heroku.

## 🛠️ Tech Stack

- **Frontend:** HTML5, CSS3
- **Backend:** Python, Flask
- **Machine Learning:** TensorFlow, Keras, CNN
- **Deployment:** Heroku

## 📂 Project Structure

```text
deep-fake-detector/
│
├── static/
│   └── uploads/          # Temporarily stores uploaded images
├── templates/            # HTML templates
├── app.py                # Flask application
├── deepfake_model.h5     # Trained CNN model
├── requirements.txt      # Project dependencies
├── Procfile              # Deployment configuration
├── runtime.txt           # Python runtime version
└── .gitattributes
```

## 💻 Getting Started

### Prerequisites

- Python 3.8 or later
- pip

### Installation

1. Clone the repository:

```bash
git clone https://github.com/afnansaifms/deep-fake-detector.git
cd deep-fake-detector
```

2. Create and activate a virtual environment (recommended):

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv venv
source venv/bin/activate
```

3. Install dependencies:

```bash
pip install -r requirements.txt
```

### Run the Application

Start the Flask development server:

```bash
python app.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

## 📈 Future Improvements

- Support batch image prediction.
- Add confidence scores and Grad-CAM visualizations.
- Deploy on cloud platforms such as Render or AWS.
- Extend support to deepfake video detection.

## 📄 License

This project is intended for educational and research purposes.
