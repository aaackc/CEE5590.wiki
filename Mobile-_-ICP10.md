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

Pizza App Main Activity.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Main%20Activity.PNG)

Pizza App Order (Selection window).

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Order%20Selection.PNG)

Pizza App Order (Summary window).

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Order%20Summary%20Activity.PNG)

Pizza App Order (Message or Email).

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Order%20Message%20or%20Email.PNG)


## Important code snippets:

Pizza App Main Activity XML code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Main%20Activity%20XML.PNG)

Pizza App Main Activity Java code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Main%20Activity%20Java%20Code.PNG)

Pizza App Home Activity XML code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Home%20Activity%20XML.PNG)

Pizza App Home Activity Java code.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_Mobile/ICP9/documentation/Pizza%20App%20Home%20Activity%20Java%20Code.PNG)


## Learnings from the lesson

We learned about the Intent properties also we learned about Asynchronus Application Development in Android. More than that how we can communicate back an forth from an Android app using JSON which stands from JavaSrcipt Object Notation. We learned how these JSON Objects and how we can extract information from them to display in our android app.

## Issues with the lesson

Instructions were clearly mentioned also the tricky part was allowing INTERNET permission as it took much of time as I wasn't understanding what's wrong with it but luckily I found that we need to allow the internet permissions after that our app works fine.
