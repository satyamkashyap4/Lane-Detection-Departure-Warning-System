# 🚗 Lane Detection & Lane Departure Warning System  

This project implements a **lane detection and lane departure warning system** using **OpenCV** and the **KITTI Road dataset** (and dashcam videos).  
It detects lane markings in images and videos, estimates the vehicle’s position relative to the lane center, and triggers a **warning** when the car drifts out of the lane.  

---

## ✨ Features  

- **Image Preprocessing**  
  - Convert to grayscale + Gaussian blur (noise reduction)  
  - Canny edge detection for extracting lane edges  

- **Lane Detection**  
  - ROI (Region of Interest) masking to focus only on the road  
  - Hough Line Transform for detecting lane segments  
  - Classify left & right lanes by slope  
  - Polynomial regression (`np.polyfit`) for smooth lane fitting  

- **Visualization**  
  - Draws lane lines on the road  
  - HUD overlay showing lane offset in **pixels** and **meters**  

- **Lane Departure Warning**  
  - Calculates lane center vs. vehicle center  
  - Triggers **visual red warning** if deviation exceeds threshold  

- **Video Processing**  
  - Handles dashcam video frame-by-frame  
  - Exports processed video with detected lanes + warnings  

---

## 📂 Dataset  

- Uses **[KITTI Road Dataset](https://www.cvlibs.net/datasets/kitti/)** (available on Kaggle).  
- Supports testing with any dashcam footage (e.g., YouTube videos).  

---

## 🛠️ Tech Stack  

- **Python 3**  
- **OpenCV** (image/video processing)  
- **NumPy** (math & regression)  
- **Matplotlib** (visualizations)  
- **tqdm** (progress bars)  

---

## ⚙️ Installation  

Clone this repo and install dependencies:  

```bash
git clone https://github.com/yourusername/lane-detection.git
cd lane-detection
pip install -r requirements.txt


1. Run Lane Detection on an Image
python linedetection.py


2. Run Lane Detection on a Video

Edit the video_path variable inside linedetection.py with your input video path, then run:

python linedetection.py


Processed output video will be saved to:

/content/videos/output.mp4


Developed by Satyam Babu
