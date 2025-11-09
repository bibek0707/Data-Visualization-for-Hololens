# Data-Visualization-for-Hololens

HoloLens AI Object Detection & Data Visualization

CS498 Senior Project – Team Ctrl+Alt+Elite (CCSU, Spring 2025)

🎯 Project Overview

Developed under the NASA Connecticut Space Grant Consortium, this project demonstrates an Augmented Reality (AR) system built for the Microsoft HoloLens 2, capable of real-time AI object detection and data visualization of robotic components.

The system bridges C# (Unity/Visual Studio) for AR interaction with Python (YOLOv8/Ultralytics) for deep-learning-based computer vision. It provides an immersive experience where users can view, identify, and interact with 3D-rendered robotic parts detected through an onboard camera feed.

⚠️ Due to confidentiality and university policy, the source code cannot be made public. This repository serves as a technical and visual overview of the system.

🧠 Key Features

Mixed Reality Interface: Interactive holographic scenes built using Unity and MRTK3

AI-Powered Detection: YOLOv8 model trained on a custom Roboflow dataset

Python–C# Integration: Communication between Unity and ROS backend for real-time data exchange

Dockerized ROS Environment: Ensures reproducible deployment and modular design

SQLite Database: Stores object-scene mappings for seamless data retrieval

⚙️ Technology Stack
Component	Technology
Frontend / AR	Unity (C#), MRTK3
AI & Training	Python, Ultralytics YOLOv8, Roboflow
Middleware	ROS (Robot Operating System), Docker
Database	SQLite
Hardware	Microsoft HoloLens 2 (Windows, Virtualization Enabled)
🧩 Architecture Overview

The system integrates five main layers:

Unity Frontend (C#) – Builds user interaction, UI, and AR environment.

ROS Backend (Python) – Manages message passing between Unity and AI modules.

YOLOv8 Model (Python) – Performs real-time object detection and labeling.

SQLite Database – Connects detected objects to their corresponding Unity scenes.

Docker Containerization – Packages ROS and AI dependencies for consistent cross-device deployment.

🎥 Demo Video

Watch the full project demonstration here:
👉 https://www.youtube.com/watch?v=77V6axiikMg&t=473s

Timestamp of my project. 4:00 - 7:00



🏆 Recognition

🏅 1st Place – CCSU Senior Project Showcase (May 2025)
🚀 Funded by NASA Connecticut Space Grant Consortium
