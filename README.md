# Face & Smile Detection

A Python webcam app that uses OpenCV’s Haar cascade classifiers to detect faces and smiles. Rectangles highlight detections on the live video feed.

## Run locally

You’ll need Python, a webcam and a desktop environment that can display the video window. Download or clone this repository and open a terminal in the folder containing `face_smile_detection.py`.

```bash
python -m pip install opencv-python
python face_smile_detection.py
```

Allow camera access if prompted. With the video window active, press **Q** to quit.

## Try it out

Compare the results in even light and side lighting. Watch how the boxes change as you turn your head or move farther from the camera.

## What I learned

I learned to process webcam frames, run Haar cascade classifiers and draw detection boxes directly on a live feed.
