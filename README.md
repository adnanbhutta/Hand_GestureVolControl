# 🖐️ Hand Gesture Volume Control using Python & MediaPipe

A real-time hand gesture recognition system to **control system volume** using your webcam. This project uses **OpenCV** for video processing, **MediaPipe** for hand tracking, and **Pycaw** for interacting with system audio.

---

## 📽️ Demo

> Raise or lower your system volume by changing the distance between your **thumb and index finger**.
![Demo Screenshot](assets/demo.jpg) 
---

## 🧠 How It Works

- Uses your webcam to capture live video.
- Applies **MediaPipe Hand Tracking** to detect and track 21 hand landmarks.
- Measures the distance between the **thumb tip** and **index finger tip**.
- Maps this distance to a **volume level** using Pycaw’s system audio interface.
- Displays a **volume bar** and percentage on the screen in real time.

---

## ⚙️ Features

- 🖥️ Real-time video processing (30+ FPS)
- 🎛️ System volume control using hand gestures
- 🧠 Uses lightweight and fast **MediaPipe** model
- 📊 On-screen volume bar and percentage
- 🎥 Supports built-in and external webcams

---

## 📦 Tech Stack

| Tool       | Purpose                          |
|------------|----------------------------------|
| Python 3.x | Main programming language        |
| OpenCV     | Video capture & drawing          |
| MediaPipe  | Hand tracking & landmarks        |
| Pycaw      | Windows system volume control    |
| NumPy      | Interpolation & math functions   |

---

## 📁 Folder Structure

├── hand_gesture.py # Main script
├── README.md # Documentation
├── LICENSE # MIT License
└── assets/ # Demo images or GIFs
└── demo.jpg

---

## 🚀 Installation Guide

### ✅ Requirements

- Python 3.7 or above
- Webcam (built-in or USB)

### 📥 Install Dependencies

Run the following in your terminal:
pip install opencv-python mediapipe numpy comtypes pycaw
# ℹ️ On some systems, you may also need:
pip install pywin32 or pip install pypiwin32
# ▶️ How to Run
Make sure your webcam is not in use by any other application.
python hand_gesture.py
Press q to quit the application
You’ll see your webcam feed and a volume bar
Move your thumb and index finger closer/farther to control system volume
# 🔒 Permissions
Ensure the following:
Camera access is enabled in Windows Privacy Settings
Run Python/IDE as Administrator if volume doesn’t change

# 🐞 Troubleshooting
| Issue                    | Solution                                          |
| ------------------------ | ------------------------------------------------- |
| Webcam not opening       | Check if another app is using it or permissions   |
| Volume not changing      | Run script as administrator                       |
| Laggy performance        | Close other background webcam or Python processes |
| cv2 error: ‘cannot open’ | Try using `cv2.VideoCapture(1)` for USB cameras   |
# 📄 License
This project is licensed under the MIT License — see the LICENSE file for details.

# 🙌 Acknowledgements
Google MediaPipe
PyCaw
OpenCV
# ✍️ Author
Adnan Ai