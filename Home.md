Welcome to the RoadShop-Sign-Detection-Android-Application wiki!

# How to Run the Streamlit App Locally
This guide provides instructions for running the Streamlit-based YOLO detection app using the provided app.py, requirements.txt, and YOLO model files.

# Prerequisites
Ensure you have the following installed on your system:

Python: Version 3.8 or higher. [Download Python](https://www.python.org/downloads/)
Git: To clone the repository. [Download Git](https://git-scm.com/downloads)

# Step 1: Clone the Repository
### Clone this repository to your local machine:

git clone https://github.com/jeetpatel1405/RoadShop-Sign-Detection-Android-Application.git

### Navigate to the webapp directory:

cd RoadShop-Sign-Detection-Android-Application/webapp

# Step 2: Set Up the Environment
### Create a Virtual Environment:
python3 -m venv venv

### Activate the Virtual Environment:
source venv/bin/activate

### Install Dependencies: Use pip to install the required Python packages:
pip install -r requirements.txt

# Step 3: Add the YOLO Model File
Ensure the YOLO model file (e.g., best.pt) is in the same directory as app.py. If it's not, download it and place it in the webapp folder.

# Step 4: Run the Streamlit App
streamlit run app.py

# Step 5: Access the App
Once the app is running, you'll see a URL in the terminal similar to:

Local URL: http://localhost:8501
Network URL: http://192.168.x.x:8501

# On Running You should see an Interface like this 

<img width="1425" alt="Screenshot 2024-12-03 at 11 37 39 AM" src="https://github.com/user-attachments/assets/9903f775-ebeb-40f7-81ec-ab429c44bf05">

## GO Ahead and Add your Image for detection

<img width="1256" alt="Screenshot 2024-12-03 at 11 39 41 AM" src="https://github.com/user-attachments/assets/99452b6e-50ee-49a0-b197-7e3146cae3c6">

## The Model will then give you Detected sings with labels

<img width="1009" alt="Screenshot 2024-12-03 at 11 40 18 AM" src="https://github.com/user-attachments/assets/48a752cc-0445-4f40-bd21-64b211f1f607">




# Dataset Preparation
This page will guide you through the steps required to prepare the dataset for training your YOLOv8 model. It covers organizing the dataset, formatting labels, and creating the necessary configuration file (data.yaml).

# Step 1:
Data Collection:

Since very few data was available of local shop signs, advertisement banners and Traffic signs, we had to do an extensive data collection process where we collected local street images from Google Earth, Street View Videos and personally clicking pictures of our Locality.
Majority of the data images were collected from Google Earth Street View mode, and later all the data images were tagged on Roboflow
This is how the interface of Roboflow looks like, where you can Upload your data files, create custom labels and then go on to tag the images.
![image](https://github.com/user-attachments/assets/4f6795e4-f958-4f92-bd89-5b68a14d7ac5)
![image](https://github.com/user-attachments/assets/31579894-b8bd-4a48-9185-5abffed21d4d)
![image](https://github.com/user-attachments/assets/8732a8d9-9faf-49fd-927d-36b4a7c8948f)
# Once the Images are tagged, we go ahead and create a version in Roboflow that is ready to be downloaded and used as Dataset.
![image](https://github.com/user-attachments/assets/1574af9f-9798-41c0-9cc9-cd010f2eaf7f)
# You can add various Pre processing steps before downloading the dataset, and those steps will be applied to the entire dataset
![image](https://github.com/user-attachments/assets/b358df0b-6471-4f1d-a6b2-39d68448483e)
Lastly, you can select the desired format in which you want your labels to be tagged in. In our case we select Yolov8 version and store it as a Zip file on our local desktop

![image](https://github.com/user-attachments/assets/850232dd-6126-41b5-a88b-c5e189e86aa0)
