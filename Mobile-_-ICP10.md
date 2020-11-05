# Developing earthquake information  application for Android 


## Description:

In todays lesson we learned about working with RESTful services, List View, Adapter, Recycling, Multi-Threading, and Async Task. We have created an App for Earthquake which tells us the most recent Earthquake that happens origin and the rest of information about the Earthquake. What we have learned also is how to create and get URL requests and connections to read jsonResponses. Then we learned how we can parse jsonResponse string to create jsonObject that contains the information about a certain event. Moreover, working with Activites and Intent properties for them.



## Objectives:

1. Creating requestURL
2. get the jsonResponse String
3. create the jsonObject
4. Extract the information from jsonObject
5. Working with Intent Properties
6. Provide INTERNET Permission for app

## Approaches/ methods: 

We have started with the provided source code for this ICP. Then we followed the instructions which were provided with TODO List at the lesson plane. Firstly, we created a requestURL as we are working with Requests. After getting the URL, we need to get a response from there so we need to store the response in a string and for that we used jsonResponse string. Now we need to send this information back to our app that's why we have used jsonObjects from which we extract the rest of information such as "magnitute", "place", "time", "url" for every Earthquake. We have created the Intents properties to get back to the app easily. Also, the permissions for INTERNET were not mentioned in the AndroidManfiest.xml, so we also added that so that we can communicate using internet from our app.

## Workflow: 

We studied all the material that was provided with this ICP, after that we started working on our app. We followed the TODO instructions and completed all the tasks thus the final output was developing an earthquake information app for Android.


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

We learned about the Intent propertie and we learned about Asynchronus Application Development in Android. More than that, we learned how we can communicate back and forth from an Android app using JSON which stands from JavaSrcipt Object Notation. We learned how these JSON Objects work and how we can extract information from them to display in our android app.

## Issues with the lesson

Instructions were clearly mentioned. However, the tricky part was allowing INTERNET permission as it took much of time as we couldn't understand what's wrong with it, but luckly we found that we need to allow the internet permissions after that our app works fine.
