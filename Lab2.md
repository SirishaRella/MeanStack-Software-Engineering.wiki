# Submitted By:
* Sirisha Rella -43
__________________________________________________________________________________________________________________________
# Project:
* Android Application for FaceDetector and Camera Feature
__________________________________________________________________________________________________________________________
# Objective:
The purpose of this project is to build and android App and ionic App with the following features:
## Android Application:
* Registration and Login with firebase Storage.
* Using Camera android feature.
* Machine Learning API that detects the faces in the image.
__________________________________________________________________________________________________________________________
# Android Application:
## Step-1: Registration and Login with firebase Storage.

### createUserWithEmailAndPassword() function to create email id and password in firebase authentication. After registering it navigates to home page.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/firebaseRegCS.PNG)

### signInWithEmailAndPassword() function to check the user credentials in firebase authentication database.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/firebaseSigninCS.PNG)

### Firebase console that stores user authentication details.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/firebaseAuth.PNG)

### Front-end of registration and login page.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/Register_LoginPage.PNG)

## Step-2: Camera feature:

### We are using android.provider.MediaStore.ACTION_IMAGE_CAPTURE and intent activity to capture the image from android application.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/cameraCodeSnippet.PNG)

### After clicking the image it shows up on imageview of the application . Once we click on click image button it takes us to the camera application in android.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/cameraImage.PNG)

## Step-3: Machine Learning KIT for face detection:

### FaceDetector to detect the face. We have put trackingenabled as false because there is no streaming video.
![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/faceDetectorCS.PNG)

### canvas.drawRoundRect(rectF,2,2,rectPaint) draws the rectangle around the faces in the image.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/canvasFDRectangle.PNG)

### GUI for face detection. Once we click on process button it displays rectangles around the faces in the image.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/facesbefore.PNG)

### canvas rectangle around faces in the image.

![](https://github.com/SirishaRella/MeanStack/blob/master/Lab2/Documentation/faces.PNG)

_________________________________________________________________________________________________________________________
# Video URL:
https://youtu.be/fuhRJ2asOYk
_________________________________________________________________________________________________________________________

# Contribution:
### * Sirish Rella - 43 - Android Application, Wiki, Video.

_______________________________________________________________________________________________________________________
# References:
* https://www.youtube.com/watch?v=3XxOuvAngU4
* https://developer.android.com/
* https://www.youtube.com/watch?v=0jamhGf-8ww
 