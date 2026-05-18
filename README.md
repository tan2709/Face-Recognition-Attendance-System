# Real-Time Face Recognition Attendance System

## Overview
This project is a Real-Time Face Recognition Attendance System developed using Python, OpenCV, Tkinter, MySQL, face_recognition, and dlib.

The system captures live webcam video, detects and recognizes faces, and automatically marks attendance with timestamps. It also includes user registration, database integration, and a graphical user interface.

---

## Features
- Real-time face detection and recognition
- Automatic attendance marking
- User registration system
- MySQL database integration
- Login/logout attendance tracking
- GUI using Tkinter
- Attendance logging with timestamps
- Basic anti-spoofing/authentication support

---

## Technologies Used
- Python
- OpenCV
- face_recognition
- dlib
- Tkinter
- MySQL

---

## Project Workflow
1. User opens the application
2. Webcam captures live video feed
3. System detects the face
4. Face embeddings are generated
5. Face is matched with stored database records
6. Attendance is marked automatically
7. Attendance logs are stored in database/log files

---

## Modules
### Registration Module
Allows new users to register and store face data.

### Recognition Module
Detects and recognizes faces in real time.

### Attendance Module
Stores attendance records with timestamps.

### Database Module
Handles storage and retrieval of user and attendance data.

---

## Applications
- Schools
- Colleges
- Offices
- Employee Attendance Systems

---

## Future Scope
- Deploy as a web application
- Improve anti-spoofing techniques
- Add deep learning models for higher accuracy
- Cloud database integration
- Mobile application support

---

## How to Run
1. Install required libraries:
```bash
pip install -r requirements.txt
```

2. Run the project:
```bash
python main.py
```

---

## Author
Tanisha Bisht
