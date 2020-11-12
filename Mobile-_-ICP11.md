# Accessing the hardware components of the Android System


## Description:

In todays lesson, we learned about working with hardware components of Android system. We got access to different Hardwares from our application and tested them. We have worked with external APIs call as well, such as Google Map API which is a Location Service provided by Google. We learned how to access Camera and Capture Images from it. Managing Storage of the Device and Audio recording /playing Control.



## Objectives:

1. Getting the current location of the user
2. Capture the Image
3. Recording the Audio
4. Display the Saved Text

## Approaches/ methods: 

We have started with the provided code from ICP source code file. Then we followed the instructions which were giving in the lesson plane. Firstly, we coded to get the current Location of the user for which we have used Google Maps API to find the location. After that, we have coded for Camera for which we have used camera classes and created views and also Captured the Image using that View. Then we have coded for Audio Recording and Text storage. After finishing all these codes, we have added the Permissions of these actual Physical Hardware in AndroidManifest.xml


## Workflow: 

We studied all the materials that was provided wlith this ICP. Then, we started working on creating app by following the tasks list in the ICP plane and completed all of them, thus we came up with the final look of the app as it's showing on the screenshots down below.


##  Screenshots:

The App main page.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/MainPage.png)

Locating my cjurrent location.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/LocateMe.png)

Taking a Photo.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/TakePhoto.png)

Playing a recorded voice.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/Audio1.png)

Saving a random text and displaying it.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/Storage.png)

## Important code snippets:

Location activity code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/LocationActivity.png)

Camera activity code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/CameraActivity.png)

Audio recording activity code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/AudioRecordingActivity.png)

Storage activity code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/StorageActivity.png)

Android manifest xml code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP11/documentation/AndroidManfiest.png)


## Learnings from the lesson

We learned about the Android hardware components and how we can control them. Also, we have learned how we can add permissions so that these hardwares may work appropriately and making sure that the permission have been taking from the end user.

## Issues with the lesson

We can not test most of these Hardware on Emulator for this purpose we need a Physical Device. Rest of the ICP work is fine and it has a lot of learning material.
