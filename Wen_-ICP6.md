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

### Nearest Resturants task Output:

Resturents list before getting the location for the nearest ones.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Resturents%20list%20before%20getting%20the%20location%20for%20the%20nearest%20ones.PNG)

Resturents list after searching the nearest resturants.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Resturents%20list%20after%20searching%20the%20nearest%20resturants.PNG)

### Recipies list task Output:

Recipies list before searching a Recipe.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Recipies%20list%20before%20searching%20a%20Recipe.PNG)

Recipies list after entring the name of the recipie.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Recipies%20list%20after%20entring%20the%20name%20of%20the%20recipie.PNG)

### Wikipedia list task Output:

WikiPedia list before searching.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/WikiPedia%20list%20before%20searching.PNG)

WikiPedia liat after searching.

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/WikiPedia%20after%20searching.PNG)


## Important code snippets:

Nearest Resturants list HTML code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Resturants%20list%20HTML%20code.PNG)

Nearest Resturants list components ts code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Resturant%20list%20component%20ts%20code.PNG)

Recipies list HTML code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Recipies%20lis%20component%20HTML%20code.PNG)

Recipies list components ts code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Recipies%20list%20component%20ts%20code.PNG)

Wikipedia list HTML code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Wiki%20list%20component%20HTML%20code.PNG)

Wikipedia list components ts code:

![](https://github.com/aaackc/CEE5590/blob/master/2020Fall_%20Web/ICP6/Documentation/Wiki%20list%20component%20ts%20code.PNG)

## Learnings from the lesson

In this ICP we got the concept of services and dependency Injection in angular. We learned how to create the service, register a service and inject it in to the components. Also, how to call third party api’s and get it in to the service and passed it to the component. 

## Issues with the lesson

it was an issue calling different api’s with one service and each api have required different headers.