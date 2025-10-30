🩺 Face Mask Detection using Deep Learning and Computer Vision
📘 Overview

This project is a Deep Learning–based Face Mask Detection System built to identify whether a person is wearing a mask or not in real time.
It applies Convolutional Neural Networks (CNNs) combined with OpenCV for image processing, helping automate public safety monitoring in workplaces, campuses, or public areas.

By analyzing facial features from live video streams or images, the model classifies each detected face as:

😷 Mask On

😐 No Mask

⚙️ Key Features

🧠 Deep Learning Model (CNN) — trained from scratch for high accuracy.

🎥 Real-Time Detection — works with webcam or uploaded images.

🧩 Transfer Learning Ready — can easily integrate MobileNetV2 or ResNet models.

🌐 Streamlit Web App — simple, interactive UI for live detection.

📊 Performance Visualization — view training and testing metrics.

🧰 Tools & Libraries Used

Python 3.10+

TensorFlow / Keras – model training and evaluation

OpenCV – image and video stream processing

NumPy & Pandas – data manipulation

Matplotlib / Seaborn – data visualization

Streamlit – web app interface

🚀 Installation Guide

Follow these steps to set up and run the project locally:

1️⃣ Clone this repository:
git clone https://github.com/ayushkumar12/FaceMaskDetection-AI.git
cd FaceMaskDetection-AI

2️⃣ Create a virtual environment:
conda create -p env python==3.10
conda activate env/

3️⃣ Install dependencies:
pip install -r requirements.txt

4️⃣ Run the application:
streamlit run app.py

🧠 Dataset

The model is trained on the Face Mask Dataset
 available on Kaggle, containing thousands of labeled images of people with and without masks.

You can also extend it with custom data by adding your own masked/unmasked face images to improve generalization.

🧩 Model Architecture

The system uses a Convolutional Neural Network (CNN) trained for binary image classification.

Model artifacts are stored in the artifacts directory:

├── artifacts
│   ├── mask_detection_model.h5
│   └── face_models
│       ├── res10_300x300_ssd_iter_140000.caffemodel
│       └── deploy.prototxt


Optionally, you can replace the CNN with MobileNetV2 or VGG16 for transfer learning to improve performance.

📊 Results

The trained CNN model achieved:

Metric	Value
Training Accuracy	98.5%
Validation Accuracy	96%
Test Accuracy	95.8%

Performance may vary depending on dataset quality and preprocessing.

Example detections:
<img src="https://github.com/ayushkumar12/FaceMaskDetection-AI/assets/demo1.jpg" width="45%" /> <img src="https://github.com/ayushkumar12/FaceMaskDetection-AI/assets/demo2.jpg" width="45%" />

🎬 Project Demo

Here’s a demo of the model in action:
👉 Watch Demo on GitHub

🤝 Contribution

Contributions are always welcome!
If you have suggestions, bug fixes, or want to improve model accuracy, feel free to open a pull request.
Make sure your code follows proper indentation and PEP-8 standards.

📜 License

This project is licensed under the MIT License — you’re free to use and modify it for personal or educational purposes.

👨‍💻 Author

Ayush Kumar
AI & Machine Learning Enthusiast
📧 ayushkumarrocc1201@gmail.com