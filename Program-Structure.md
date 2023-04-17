## FLOWCHART
<img src="https://github.com/Sairakshith99/Drive-Focus/blob/main/Figure/program%20structure.png" width="900" height="650">

## STATE DIAGRAM
<img src="https://github.com/Sairakshith99/Drive-Focus/blob/main/Figure/State-Diagram.png" width="750" height="850">

## UML
<img src="https://github.com/Sairakshith99/Drive-Focus/blob/main/Figure/uml-diagram.png" width="750" height="850">

### Code explanation:
* This system is a C++ program that implements a drowsiness detection system using facial landmarks. It uses Haar Cascade classifier to detect faces in the video stream, and a facial landmark detector to identify the eyes and mouth in the face.
* This system calculates the Eye Aspect Ratio (EAR) and Mouth Aspect Ratio (MAR) of the detected face to determine whether the user is drowsy or yawning. The EAR is calculated by measuring the ratio of the distance between the horizontal eye landmarks and the vertical eye landmarks. A threshold value is set for the EAR, and if the EAR falls below this value, the program will assume that the user is drowsy. Similarly, the MAR is calculated by measuring the ratio of the distance between the upper and lower lip to the width of the mouth. A threshold value is set for the MAR, and if the MAR is greater than this value, the program will assume that the user is yawning.
* When the program detects drowsiness (sleepy - eyes closed for long or yawning), it will activate a buzzer to alert the user. The buzzer is controlled by a separate thread that is activated when drowsiness or yawning is detected.

### Here is a brief overview of the main components of the system:
* DrowsinessDetector class: This is the main class that handles the drowsiness detection. It loads the face and landmark detectors, and contains the run and detect methods.
* run method: This method captures the video stream and calls the detect method to detect faces and landmarks in each frame.
* detect method: This method uses the face detector to detect faces in the frame, and the landmark detector to identify the eyes and mouth in the face. It then calculates the EAR and MAR of the face, and activates the buzzer if drowsiness or yawning is detected.
* checkDrowsiness method: This method checks the EAR of the face to determine if the user is drowsy. If the EAR falls below a threshold value, it activates the buzzer.
* getEyeAspectRatio method: This method calculates the EAR of the eyes using the landmarks of the eye.
* myThreadFunc method: This method controls the buzzer by turning it on or off depending on the value of the thread argument.
* Local Binary Features (LBF) Model: This library is used to detect the face from the Haar-Cascade library. The LBF model is used to detect the eye and mouth wide ratio from the face  

After the face and landmark detection, the system calculates the eye aspect ratio (EAR) of both eyes using the six landmark points for each eye. If the EAR of both eyes falls below a certain threshold (0.36), it is considered that the person is drowsy, and a counter is incremented. If this counter exceeds 3, the buzzer is turned on to alert the person. Once the counter resets to 0, the buzzer is turned off.

The system also checks for yawns by calculating the mouth aspect ratio (MAR) using the distances between the landmark points on the lips. If the MAR is greater than a certain threshold (0.8), it is considered a yawn, and the buzzer is turned on for 1 second to alert the person.

Finally, the system has a myThreadFunc function that turns on or off the buzzer based on a given integer argument. This function uses the WiringPi library to control the GPIO pins on the Raspberry Pi and turn the buzzer on or off.

Overall, this system detects drowsiness and yawns using facial landmarks and alerts the person using a buzzer to prevent any accidents caused by drowsiness while driving or operating machinery.