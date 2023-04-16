## FLOWCHART
<img src="https://github.com/Sairakshith99/Drive-Focus/blob/main/Figure/program%20structure.png" width="500" height="350">

## STATE DIAGRAM
<img src="https://github.com/Sairakshith99/Drive-Focus/blob/main/Figure/State-Diagram.png" width="500" height="450">

## UML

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
