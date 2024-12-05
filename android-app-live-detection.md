### Overview
Visually impaired individuals face challenges when navigating roads due to the lack of clear signage and potential hazards. This solution uses a computer vision model to detect road signs in real time and provide verbal feedback about the detected sign, enhancing mobility and safety for users. The app is designed to help users identify road signs, their location, and any other relevant information, assisting them in making informed decisions while traveling.

### Table of Contents
1. [Execution Instructions](#execution-instructions)
2. [Code Description](#code-description)
3. [Testing](#testing)
4. [Comments](#comments)
5. [YouTube Video](#youtube-video)

---

### Execution Instructions

#### Steps to Set Up and Run the Application:

1. **Clone the Repository:**
   The Android application is available in this repository.

   ```bash
   git clone https://github.com/jeetpatel1405/RoadShop-Sign-Detection-Android-Application.git
<img width="1000" alt="Screenshot 2024-12-04 at 5 38 15 PM" src="https://github.com/user-attachments/assets/c04ef679-1773-43b8-ad7d-9d6e4a6eab13">

2. Screenshot 1.1 (Files uploaded to the github)
<img width="1000" alt="Screenshot 2024-12-04 at 9 47 06 PM" src="https://github.com/user-attachments/assets/f1470abc-b1dd-4302-9109-df724e384464">

3. Screenshot 1.2 (Directory view of structure temp)
<img width="1000" alt="Screenshot 2024-12-04 at 5 38 01 PM" src="https://github.com/user-attachments/assets/c50ff7f1-1705-4da3-8a5a-b9bb268fb189">

4. Screenshot 1.3 (Project file is located in the "temp" directory and opened in Android Studio)
<img width="1000" alt="Screenshot 2024-12-04 at 9 53 40 PM" src="https://github.com/user-attachments/assets/1c314ce7-b900-405d-ae0b-c3184b9fbfde">

5. Screenshot 1.4 (Android application running on android studio)

### Code Description

#### 1. **AndroidManifest.xml**

This file defines the application's essential information, such as its package name, components, and permissions.

**Structure:**
- The app is named `com.surendramaran.yolov8tflite`.
- The main entry point of the app is the `MainActivity` class, which is specified as the **LAUNCHER** activity.
- The app uses the default AppCompat theme.

**Functionality:**
The manifest ensures the app is properly configured, launching with the main activity and defining the required permissions, particularly for accessing the camera.

<img width="750" alt="Screenshot 2024-12-04 at 10 00 55 PM" src="https://github.com/user-attachments/assets/957447dd-15ed-4315-a28b-a4f42078331f">

---

#### 2. **MainActivity.kt**

The `MainActivity.kt` file implements the app’s core functionality, handling camera input, running the YOLOv8 model for sign detection, and providing real-time verbal feedback.

**Structure:**
- **onCreate Method:** Initializes views, sets up the camera, and configures Text-to-Speech.
- **bindListeners Method:** Binds user actions such as toggling GPU-based detection.
- **startCamera Method:** Initializes the camera and sets up the camera provider.
- **bindCameraUseCases Method:** Binds camera use cases such as preview and image analysis.
- **performDetection Method:** Handles detection of road signs on camera frames.
- **processFrame Method:** Captures frames from the camera feed, processes them, and performs detection.

**Functionality:**
- The app captures video from the camera, processes it frame by frame, and detects road signs using a machine learning model.
- The `Detector` class is used to analyze each frame and identify road signs, including bounding boxes and labels.
- It uses Text-to-Speech (TTS) to speak out the detected labels, informing the user of the road sign type and location.

<img width="750" alt="Screenshot 2024-12-04 at 10 07 52 PM" src="https://github.com/user-attachments/assets/7b06e2ab-2c2f-467f-ab6d-d51f5cc0020d">

---

#### 3. **activity_main.xml**

This layout file defines the user interface for the `MainActivity`.

**Structure:**
- **Preview View:** Displays the camera feed.
- **Button (isGpu):** Toggles the use of GPU acceleration for detection.
- **TextView:** Displays inference time and additional information.
- **Overlay:** Displays bounding boxes around detected road signs.

**Functionality:**
The layout allows users to see the camera feed and interact with the app to toggle GPU usage for faster detection.
<img width="669" alt="Screenshot 2024-12-04 at 10 08 43 PM" src="https://github.com/user-attachments/assets/fab35817-bb0e-4d70-9013-30e1060eed5b">

---

#### 4. **ML Folder**

This folder contains the TensorFlow Lite model files used for detecting road signs.

**Model Files:**
- **YOLOv8 Model (`yolov8.tflite`):** Performs object detection to recognize road signs in real-time video.
- **Labels File:** Contains class labels for the different road signs the model can detect.


<img width="700" alt="Screenshot 2024-12-04 at 10 09 42 PM" src="https://github.com/user-attachments/assets/af8a7619-ba81-49b1-af48-265dfe77978f">


---

### Testing

To test the application:

1. Launch the app on your Android device.
2. Ensure the required permissions (Camera and Microphone) are granted.
3. Open the app, and point the camera at the roadshop or traffic or advertisement signs.
4. The app will detect road signs and announce them through Text-to-Speech along with its confidence value


Starting the Application

<img width="200" src="https://github.com/user-attachments/assets/c7b9f0a0-ba69-4754-80b9-34951feaaa2e">

Output:


<img width="200" src="https://github.com/user-attachments/assets/c2b2b6d7-e50b-4043-9809-a18a59f63c2c">


<img width="200" src="https://github.com/user-attachments/assets/4103b5ad-2f3c-46a4-8c8a-d7f7ecde460e">


---

### Comments


Overall, the app is a great initiative for visually impaired users, with its real-time road sign detection and Text-to-Speech feedback. However, there are some areas for improvement, such as better error handling, optimization of frame resolution for faster processing, and reducing code redundancy. Adding user interface enhancements, like visual feedback during detection and a pause/resume button, would improve usability. Additionally, testing edge cases and expanding documentation would make the code more robust and maintainable. With these improvements, the app could be even more efficient and user-friendly.

---

### YouTube Video

Check out the demonstration video of the Road Sign Detection app in action:

[Watch the YouTube Video](https://youtu.be/Mqy9Me0tvrM)

---


