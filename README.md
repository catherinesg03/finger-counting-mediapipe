# Finger Counting using MediaPipe and OpenCV

## Overview
A real-time Finger Counting project developed using Python, MediaPipe and OpenCV. The system detects hand landmarks through a webcam and counts the number of raised fingers.

## Features
- Real-time hand detection using MediaPipe.
- Detection of 21 hand landmarks.
- Identification of raised fingers.
- Counts fingers from 0 to 5.
- Displays the finger count on the webcam feed.
- Visualizes hand landmarks and connections.

## Technologies Used
- Python
- OpenCV
- MediaPipe

## How It Works
1. Captures live video through the webcam.
2. Converts the image from BGR to RGB.
3. Processes the frame using MediaPipe Hands.
4. Extracts the coordinates of 21 hand landmarks.
5. Uses landmark positions to identify raised fingers.
6. Displays the total finger count on the video frame.

## Applications
- Basic hand gesture recognition.
- Human-computer interaction.
- Real-time computer vision applications.
