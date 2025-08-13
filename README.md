# Crack Detection Pipeline

## Overview
This project processes laser triangulation sensor data to detect cracks in asphalt surfaces.  
It segments raw scan data into ground and crack regions, applies thresholding, and includes initial noise reduction methods.

## Features
- Data exploration and visualization
- Binary segmentation for crack detection
- Static thresholding method (`-30` value)
- Initial noise handling with Gaussian blur and Canny edge detection
- Tested on multiple scan datasets

## Requirements
- Python 3.8+
- NumPy
- OpenCV
- Matplotlib

Install dependencies:
```bash
pip install numpy opencv-python matplotlib
