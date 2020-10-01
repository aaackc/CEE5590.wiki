# Introduction to Angular


## Description:

In todays lesson, we learned how to create a service and register that service via dependency injection and include that service in different components. it is not a good idea we include that all functionality in one component, so for that purpose we are creating the service that have the common functionality and can be used for different components. I have created the three list of pages of daily recipes, nearest restaurants and search wiki terms. that will get the data from its api via its own services. 


## Objective:

1. Create a one common service that is used in different components. 
2. Learn how to create the service via command and register it and include in components.
3. Create daily recipes list page.
4. Greate Nearest restaurants page. to get list of nearest restaurants list.
5. Create a page to search wikipedia terms.


## Approaches/ methods: 

We first went through the slides and lecture materials that were provided. The tutorial helped a lot in learning and understanding the concept of how to create a service and register the service and inject it into the different components. At first we create angular project via angular cli using this command (ng new my-app).
We created the three modules in app folder with name of daily-recipies, resturents, wiki-list. each module have its own module file and routing. Then we have created its list components of these three module using this command.
ng g c restaurants-list --spec false
ng g c daily-recipies-list --spec false
ng g c wiki-list --spec false
After that we have created a service for each module in the service folder for getting the data from its api. 
once the services were created, we have included these service in its own componentes. We added that daily-recipies-service in daily-recipies-list component to get the list of recipes from api’s, so all these pages become in one project  

## Workflow: 

we learnedusing APIs with angular and how to register services and inject them into the components. That components will call these services to get the data from third party api and render this data in html files.


##  Screenshots:

Application Main View.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Application%20Main%20View.png)

### Nearest Resturants Output:

Resturents list before getting the location for the nearest ones.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Resturents%20list%20before%20getting%20the%20location%20for%20the%20nearest%20ones.PNG)

Patient Record with one Patient deleted.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Patient%20Record%20with%20one%20Patient%20deleted.png)

Patient Record with some Patients added.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Patient%20Record%20with%20some%20Patients%20added.png)

### Timer task Output:

Timer with no input.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Timer%20with%20no%20input.png)

Timer input added.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Timer%20input%20added.png)

Timer working.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Timer%20working.png)


## Important code snippets:

To do list HTML code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/To%20Do%20HTML%20code.PNG)

To do list components code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/To%20Do%20components%20code.PNG)

Timer HTML code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Timer%20HTML%20code.PNG)

Timer components code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP5/Documentation/Timer%20components%20code.PNG)


## Learnings from the lesson

In this ICP we got the concept of services and dependency Injection in angular. We learned how to create the service, register a service and inject it in to the components. Also, how to call third party api’s and get it in to the service and passed it to the component. 

## Issues with the lesson

it was an issue calling different api’s with one service and each api have required different headers.