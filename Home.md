# Overview

## From Front End Developers' Perspective

### What's the purpose of this UI Engine?

It is designed to minimize the complexity and quantity of code of a modern user interface. 

A user interface is defined to be a bridge connecting users and computers. Therefore, data binding becomes the most critical and most complicated component and procedure in designing and implementing a user interface. A great number of design patterns such as *MVC*, *MVVM* and *MVP* arise in order to visualize and provide a consistent and manageable way of organizing these binding relationships. 

However, even if the codes are well written, the complexity of a user interface increases dramatically as the domain model grows larger. 

For example, Let's suppose there is a virtual software that organizes the database of a school. 

> Suppose there are three types of individuals in this school: **administrative faculties**,**teachers** and **students**. 
>
> Each individual has some properties, say, `Age` and `Name`. 
>
> For students, they have some other properties, namely `GPA`, `Grade`, and `Scores`, whereas `Scores` is a collection of scores of different subjects such as `Math`, `Literature`, `Physics` and `Chemistry`. 

 This database organizing software should be able to view and probably modify all properties of all individuals. 

There are plenty of ways to do this indeed, but none of them require little effort of the front end developers. In fact, since the best way of visualizing a collection is to use tables (data control components), while all table cells will need to be instantiated dynamically, the implementation of interface hardly relies on mark up language (in the case of *MVVM* and *MVC*). 

The purpose of this project is to propose a new framework, greatly reducing the unnecessary code complexity of a user interface. 

### How?

