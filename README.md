# ASL-Sign-Language-Detection
An AI-powered real-time American Sign Language (ASL) recognition system built using Python, MediaPipe, OpenCV, and Scikit-learn.

This project utilizes MediaPipe Hands to extract 21 hand landmarks (42 features) from live webcam input. The extracted features are processed and classified using a Random Forest model to accurately predict ASL alphabets and digits in real time.

The system performs gesture stabilization to improve prediction accuracy and reduce noise. It enables seamless live gesture detection, making it suitable for assistive communication applications and accessibility solutions.

This project is a real-time ASL (American Sign Language) detection system that converts hand gestures into text and speech using Machine Learning.
It helps improve communication for people who use sign language.

-----------Project Highlights
📌 Custom Dataset Creation

Built a custom dataset covering:
26 Alphabets (A–Z)
10 Digits (0–9)
Space gesture
Full stop gesture
Total: 38 classes
~100 images captured per class for better accuracy

📌 Feature Extraction

Used MediaPipe to extract 21 hand landmarks
Converted into 42 normalized features per sample
Stored in data.pickle file

📌 Model Training

Model: Random Forest Classifier
Train-test split: 80–20
High accuracy with fast training performance

📌 Real-Time System

Integrated model into a live webcam system
Implemented stabilization buffer to reduce misclassification
Built GUI using Tkinter
Added Text-to-Speech using Pyttsx3

🔧 Tech Stack

Language: Python

Libraries Used:
MediaPipe
OpenCV
Scikit-learn
Tkinter
Pyttsx3
NumPy

Machine Learning Model: Random Forest Classifier

# How to Run (option 1)
Install required libraries:
pip install -r requirements.txt
Run:
python main.py
Make sure your webcam is working and model.p file is present.

# Train Your Own Model (option 2)

1️⃣ Run collectImgs.py to collect dataset
2️⃣ Run createDataset.py to generate data.pickle
3️⃣ Run trainClassifier.py to train and generate new model.p

🤝 Acknowledgement

Special thanks to Tanmay Jivnani for his valuable contribution.
I took guidance and reference from the work of Tanmay Jivnani, which helped in understanding and implementing parts of this project.



