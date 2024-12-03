Welcome to the RoadShop-Sign-Detection-Android-Application wiki!

- [Failure of Android](./android-failure)
- [Creating and running Streamlit Web Appp](./Streamlit-webapp)
- [Model Training](./Model-Training)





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
