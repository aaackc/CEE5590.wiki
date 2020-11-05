# Developing earthquake information  application for Android 


## Description:

In todays lesson we learned about working with RESTful services, List View, Adapter, Recycling, Multi-Threading, and Async Task. We have created an App for Earthquake which tells us the most recent Earthquake that happens. Origin and the rest of information about the Earthquake. What we have learned is to create and get URLRequests also creating connections to read jsonResponses. Then we learned how we can parse jsonResponse string to create jsonObject that contains the information about a certain event. Working with Activites and Intent properties for them.



## Objective:

1. Creating requestURL
2. get the jsonResponse String
3. create the jsonObject
4. Extract the information from jsonObject
5. Working with Intent Properties
6. Provide INTERNET Permission for app

## Approaches/ methods: 

We have started with the provided code for ICP. Then we followed the instructions which were provided with TODO List. Firstly we created a requestURL as we are working with Requests. After getting the URL we need to get a response from there so we need to store the response in a string for the we have used jsonResponse string. Now we need to send this information back to our app that's why we have used jsonObjects from which we extract the rest of information such as "magnitute", "place", "time", "url" for every Earthquake. We have created the Intents properties to get back to the app easily. Also the permissions for INTERNET were not mentioned in the AndroidManfiest.xml we have also added that so that we can communicate using internet from our app.

## Workflow: 

We learned all the material that was provided with this ICP after that we started working with app. we follow the TODO instructions and completed all the tasks thus the final output was this app.


##  Screenshots:

Earthquake App main screen.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/App%20main%20screen.PNG)

Earthquake locations from USGS dataset.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/Earthquake%20locations%20from%20USGS.PNG)


## Important code snippets:

Earthquake java code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/Earthquake%20java%20code.PNG)

Earthquake adapter java code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/Earthquake%20adapter%20java%20code.PNG)

Earthquake activity java code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/Earthquake%20activity%20java%20code.PNG)

Earthquake App queryUtils java code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/Earthquake%20App%20queryUtils%20java%20code.PNG)

Android manifest xml code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP10/documentation/Android%20manifest%20xml%20code.PNG)


## Learnings from the lesson

We learned about the Intent properties also we learned about Asynchronus Application Development in Android. More than that how we can communicate back an forth from an Android app using JSON which stands from JavaSrcipt Object Notation. We learned how these JSON Objects and how we can extract information from them to display in our android app.

## Issues with the lesson

Instructions were clearly mentioned also the tricky part was allowing INTERNET permission as it took much of time as I wasn't understanding what's wrong with it but luckily I found that we need to allow the internet permissions after that our app works fine.
