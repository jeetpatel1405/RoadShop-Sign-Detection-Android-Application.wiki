## Initially, we planned to build a mobile application using Android Studio for shop sign, advertisement sign, and traffic sign detection. However, several technical challenges prevented us from successfully deploying the app. Below is a detailed account of the errors we encountered and why we ultimately chose Streamlit for this project.


---

## **Android Studio Implementation Errors**

This section documents the issues encountered while attempting to build and run the `signboard_detector` app on Android Studio. The logs highlight **OutOfMemoryErrors** and other issues related to app crashes.

---

### **1. OutOfMemoryError During Bitmap Creation**

#### **Error Message**
```
java.lang.OutOfMemoryError
    at android.graphics.Bitmap.nativeCreate(Native Method)
    at android.graphics.Bitmap.createBitmap(Bitmap.java:1111)
    at android.graphics.Bitmap.createBitmap(Bitmap.java:941)
    at android.graphics.Bitmap.createScaledBitmap(Bitmap.java:796)
    at com.example.signboard_detector.MainActivity.convertBitmapToByteBuffer(MainActivity.java:72)
    at com.example.signboard_detector.MainActivity.runModel(MainActivity.java:312)
    ...
```

#### **Cause**
- The error occurred because the app attempted to allocate a large bitmap in memory, likely due to a high-resolution image being loaded for processing.
- The YOLO TensorFlow Lite model required preprocessing (e.g., resizing images to `1024x1024`), which exceeded the memory capacity of the device.

#### **Resolution Attempts**
1. **Reduced Bitmap Resolution**:
   - Scaled down the input image resolution before creating the bitmap.
   - Used the `inSampleSize` parameter in `BitmapFactory.Options` to load lower-resolution images.

2. **Bitmap Recycling**:
   - Explicitly called `bitmap.recycle()` to free memory once the bitmap was processed.

3. **Enable Large Heap**:
   - Added the following line to `AndroidManifest.xml`:
     ```xml
     <application
         android:largeHeap="true" />
     ```


#### **Outcome**
- Despite these efforts, the app continued to crash on devices with low memory, particularly those with less than 3GB of RAM.

---

### **2. WindowManager Errors**

#### **Error Message**
```
WindowManager system_server E win=Window{...} destroySurfaces: appStopped=true
```

#### **Cause**
- This error occurred because the app's main activity (`MainActivity`) was abruptly stopped due to unhandled exceptions (e.g., `OutOfMemoryError`).
- Android's `WindowManager` attempted to clean up surfaces for a stopped activity, but this further destabilized the app.

#### **Resolution Attempts**
- Debugged the activity lifecycle to ensure proper resource cleanup during `onStop()` and `onDestroy()` methods:
  ```java
  @Override
  protected void onDestroy() {
      if (bitmap != null) {
          bitmap.recycle();
          bitmap = null;
      }
      super.onDestroy();
  }
  ```

#### **Outcome**
- The app stop crashing but won't let the model give output
---

### **3. TensorFlow Lite Model Issues**

#### **Error Message**
```
java.lang.IllegalArgumentException: TensorFlow Lite model has an unsupported input tensor shape.
```

#### **Cause**
- The TensorFlow Lite model required input tensors with shape `[1, 1024, 1024, 3]` (batch size 1, RGB image). However:
  - The app passed bitmaps with incorrect dimensions or channels (e.g., `[1, 1024, 1024, 4]` due to an alpha channel).
  - Image preprocessing did not align with the model's expected input format.

#### **Resolution Attempts**
1. **Adjusted Preprocessing**:
   - Resized and converted images to RGB format before passing them to the model:
     ```java
     Bitmap rgbBitmap = bitmap.copy(Bitmap.Config.RGB_565, true);
     ```

2. **Checked Input Shape**:
   - Verified the model's input shape using TensorFlow Lite's `Interpreter.getInputDetails()` and ensured preprocessing matched these requirements.

3. **Model Quantization**:
   - Converted the YOLOv8 model to a quantized TFLite format to reduce resource usage:
     ```python
     converter = tf.lite.TFLiteConverter.from_saved_model(model_dir)
     converter.optimizations = [tf.lite.Optimize.DEFAULT]
     tflite_model = converter.convert()
     ```

#### **Outcome**
- The tflite model generated huge number of RAW data and was not according to the output expected.

---

### **4. App Deployment Issues**

#### **Error Message**
```
APK not generated due to 'Execution failed for task ':app:mergeDebugResources''
```

#### **Cause**
- Conflicts in the app's resource files (e.g., `res/values`, `res/drawables`) caused the build process to fail.
- The Gradle plugin version was incompatible with certain dependencies.

#### **Resolution Attempts**
1. **Fixed Resource Conflicts**:
   - Reviewed and resolved duplicate or missing resources in the `res` directory.

2. **Upgraded Dependencies**:
   - Updated Gradle and Android Studio to the latest versions.
   - Updated dependencies in `build.gradle` to resolve compatibility issues:
     ```groovy
     dependencies {
         implementation 'com.google.android.material:material:1.4.0'
         implementation 'org.tensorflow:tensorflow-lite:2.8.0'
     }
     ```

3. **Cleaned Project**:
   - Ran `Clean Project` and `Invalidate Caches / Restart` in Android Studio.

#### **Outcome**
- While the build succeeded, the app still crashed at runtime due to memory and model compatibility issues.

---

### **Why We Switched to Streamlit**

After multiple attempts to resolve these issues, it became clear that the Android app's resource demands exceeded the capabilities of most target devices. Switching to Streamlit offered the following advantages:

1. **Better Resource Management**:
   - Streamlit apps run on powerful cloud servers, eliminating hardware constraints.

2. **Simpler Deployment**:
   - Streamlit allowed quick deployment without the need for APK packaging or Gradle configuration.

3. **Flexible Development**:
   - The Python-based Streamlit framework enabled seamless integration with TensorFlow Lite and YOLOv8 models.

