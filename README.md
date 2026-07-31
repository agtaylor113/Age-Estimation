# Age-Estimation

My project uses ai, and a webcam, to detect a person's face, and estimate their age group accordingly.

(IMPUT IMAGE)

## The Algorithm

The way my project works is by using a Webcam, and AI to detect a person's face and estimate their age group in real time. I will walk you through how it works:

First, it import the models such as the Jetson Utils, as well as the OpenCV. 
Next, it must load the OpenCV DNN face detection and age estimation models in a code editor, such as visual studio code.
Then, the webcam starts a livestream and the OpenCV DNN scans for face detection.
Once a face is detected, the age estimation model intervenes and predicts that person's age.
Lastly, the program draws a box around the persons face, and displays the estimated age group on a livestream.

## Running this project

1.Download the files from github.
2.Make sure python3 is installed into your Jetson Orin.
3.Install the required libraries:
  -Jetson Utils 
  
  from jetson_utils import (
    videoSource,
    videoOutput,
    cudaToNumpy,
    cudaFromNumpy
)
  -OpenCV 
    
  import cv2

4.Download the model files
  [Models Link](https://ufile.io/fk3ocjt4)
5.Connect your webcam to your Jeston Orin
6.Open the terminal in VS code, or whicher code editor is available to you, and run this code:
  (insert code)
7.Webcam will start detecting faces and displaying ages.

(IMPUT VIDEO)
