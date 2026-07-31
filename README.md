# Age-Estimation

My project uses ai, and a webcam, to detect a person's face, and estimate their age group accordingly.

<img width="1092" height="679" alt="Screenshot 2026-07-31 at 2 16 14 PM" src="https://github.com/user-attachments/assets/24d9ce6c-d105-4a76-9c5e-83558f1da2a4" />


## The Algorithm

The way my project works is by using a Webcam, and AI to detect a person's face and estimate their age group in real time. I will walk you through how it works:

First, it import the models such as the Jetson Utils, as well as the OpenCV. 
Next, it must load the OpenCV DNN face detection and age estimation models in a code editor, such as visual studio code.
Then, the webcam starts a livestream and the OpenCV DNN scans for face detection.
Once a face is detected, the age estimation model intervenes and predicts that person's age.
Lastly, the program draws a box around the persons face, and displays the estimated age group on a livestream.

## Requirements
### Hardware
NVIDIA Jetson Orin Nano
USB webcam
Monitor
Power supply
Keyboard and mouse (optional, if using headed mode instead of NoMachine)

### Software/Libraries
Install the required libraries
Python 3
OpenCV
Install OpenCV with:
`pip3 install opencv-python`
Jetson Utils (included with Jetson Inference)
Jetson Inference can be installed from: (https://github.com/dusty-nv/jetson-inference/tree/master)
NoMachine (optional, used to remotely access the Jetson desktop)

### Models
The project includes these pretrained OpenCV models.
Face Detection Model
opencv_face_detector.pbtxt
opencv_face_detector_uint8.pb
Age Prediction Model
age_deploy.prototxt
age_net.caffemodel

## Running this project

1. Connect the USB webcam, monitor, and power cable to the Jetson Orin Nano.
2. Open a terminal through NoMachine or use headed mode.
3. Clone the project repository.
`git clone [https://github.com/student1/MyProject.git](https://github.com/agtaylor113/Age-Estimation.git)`
4. Navigate to the project folder.
`cd Estimation`
5. Run the detection program.
`python3 Verify.py`
6. Press the escape key to exit the program.


