# 🚗 Vehicle Speed Detection Using YOLOv8

## Overview

A real-time vehicle speed detection system using YOLOv8, OpenCV, and object tracking. The system detects vehicles, tracks their movement between two predefined lines, and estimates their speed based on the time taken to travel a known distance.

## Features

* Vehicle detection using YOLOv8
* Vehicle tracking with unique IDs
* Real-time speed estimation
* Vehicle counting in both directions
* Processed video output generation

## Technologies Used

* Python
* YOLOv8
* OpenCV
* Pandas

## Installation

```bash
pip install ultralytics opencv-python pandas numpy
```

## Usage

```bash
python speed_detection.py
```

## Speed Calculation

```text
Speed = Distance / Time
Speed (km/h) = Speed (m/s) × 3.6
```

## Author

**Rickygorai**
