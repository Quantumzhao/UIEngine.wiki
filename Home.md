# Overview: From UI Developers' Perspective

## What's the purpose of this UI Engine?

It is designed to minimize the complexity and quantity of code of a modern user interface. 

A user interface is defined to be a bridge connecting users and computers. Therefore, data binding becomes the most critical and most complicated component and procedure in designing and implementing a user interface. A great number of design patterns such as *MVC*, *MVVM* and *MVP* arise in order to visualize and provide a consistent and manageable way of organizing these binding relationships. 

However, even if the codes are well written, the complexity of a user interface increases dramatically as the domain model grows larger. 

For example, Let's suppose there is a virtual software that manages the database of a school. 

> Suppose there are three types of individuals in this school: **administrative faculties**,**teachers** and **students**. 
>
> Each individual has some properties, say, `Age` and `Name`. 
>
> For students, they have some other properties, namely `GPA`, `Grade`, and `Scores`, whereas `Scores` is a collection of scores of different courses such as `Math`, `Literature`, `Physics` and `Chemistry`. 

 This database management software should be able to view and probably modify all properties of all individuals. 

 A typical UI would be like this: 

![](TypicalUI.png)

 As we can imagine, in order to implement the `Edit` functionality, developers need to write a seperate window component, and bind all visual components to certain propertys of `Individual` instances. (Suppose `Individual` is a super class for `Teacher`, `Student`, etc.)

 What if we also want to view and modify a specific score of a specific subject of a specific student? 
 
 From a typical perspective, the developers need to write another window for displaying the collection of scores of a student. 

 What if the domain model is even more complicated. For example, `Score` is an object which consists of the midterms and finals? It is obvious that the code of the user interface would become obscure very soon, even with good coding style and comments. 

 In addition, every time when there is a change to the data structure of any of these objects, the user interface needs to be updated simultaneously in order to illustrate the complete information to the users. 

There are plenty of ways to write both concise and readable code indeed, but none of them require little effort of the user interface developers. In fact, since the best way of visualizing a collection is to use data control components (i.e. tables), while all table cells will need to be created dynamically, the implementation of interface hardly relies on mark up language (in the case of *MVVM* and *MVC*). 

However, my UI Engine empowers a totally new design pattern that keeps the complexity of a user interface unchanged despite how complicated the domain model would be. 

## How?
<!--
Every visual control, in its very nature, is a representation of a object. 

| Visual Control | Object Type |
| --- | --- |
| check box | `bool` |
| radio button | `Enum` |
| text box, text block, label ... | `string`, `int`, `double` |
| slider | `int`, `double` |
-->

In a nutshell, users build up a querry to access objects in a domain model. 

**However, the querry is quite different from *SQL*.**

There are 2 major differences: 

### User Friendly Syntax

Users don't need to know coding, they can just access the data by mouse click. 

For example, a simple data structure of the school's database is like this: 

```Javascript
{
    "Individuals": [
        // Students
        {
            "Name": "Alice",
            "Age": 16,
            "Score": [
                {
                    "CourseName": "Math",
                    "MidTerm": [
                        90,
                        90,
                        90
                    ],
                    "Final": 90
                },
                {
                    "CourseName": "Literature",
                    "MidTerm": [
                        90,
                        90,
                        90
                    ],
                    "Final": 90
                }
            ]
        },
        {
            "Name": "Bob",
            "MidTerm": [],
            "Final": 90
        },
        {
            "Name": "Charlie",
            "MidTerm": [],
            "Final": 90
        },
        // Teachers
        {
            "Name": "David",
            "Age": 40,
            "TeachingCourses": [
                {
                    "CourseName": "Math"
                },
                {
                    "CourseName": "Statistics"
                }
            ]
        },
    ]
}
```

> Please be aware that this over simplified version is just for demonstration, while the UI Engine works best for visualizing databases far more complicated than this. 

Any arbitrary property of an object, for example, student *Alice*'s *first* *midterm* *score* of *Math* course, can be accessed via the following interaction: 

![](demo1.gif)

> Please be aware that this is only one possible implementation of the interaction logic supported by the UI Engine. 
> 
> More information on this will be elaborated in other sections. 

As we can see, simple data access does not require any knowledge of coding: the procedure is quite intuitive. 

### Real Time Feed Back

If we treat this interaction as programming (i.e. building up querries), users as programmers can never make syntax errors because users don't have the freedom of making syntax errors. 

