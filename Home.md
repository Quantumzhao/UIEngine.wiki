# Overview: From UI Developers' Perspective

## What's the purpose of this UI Engine?

It is designed to minimize the complexity and quantity of code of a modern user interface. 

A user interface is defined to be a bridge connecting users and computers. The view, which is the most obvious component, provides functionalities for users to perform operations. Data bindings, on the other hand, becomes the most crucial and most complicated component which serves the purpose of communicating with both view and domain model. A great number of design patterns such as *MVC*, *MVVM* and *MVP* arise in order to visualize and provide a consistent and manageable way of organizing these binding relationships. 

However, even if the codes are well written in a well-organized design pattern, the complexity of a user interface could still increase dramatically as the domain model grows larger. 

For example, Let's suppose there is a hypothetical software that manages the database of a school. 

> Suppose there are three types of individuals in this school: **administrative faculties**,**teachers** and **students**. 
>
> Each individual has some properties, say, `Age` and `Name`. 
>
> For students, they have some other properties, namely `GPA`, `Grade`, and `Scores`, whereas `Scores` is a collection of scores of different courses such as `Math`, `Literature`, `Physics` and `Chemistry`. 

 This database management software should be able to view and probably modify all properties of all individuals. 

 A typical UI would be like this: 

![](TypicalUI.png)

*A simplified UI*

 As we can imagine, in order to implement the `Edit` functionality, developers need to write a separate window component and bind all visual components to certain properties of `Student` instances. 

 What if we also want to view and modify a specific score of a specific subject of a specific student? 

 From a typical perspective, the developers need to write another window (or data view) for displaying the collection of scores of a student. 

 What if the domain model is even more complicated. For example, `Score` is an object which consists of the midterms and finals? It is obvious that the code of the user interface would become obscure very soon, even with good coding style and comments. 

 In addition, every time when there is a change to the data structure of any of these objects, the user interface needs to be updated simultaneously in order to illustrate the complete information to the users. 

There are plenty of ways to write both concise and readable code indeed, but none of them require little effort from the UI developers. In fact, since the best way of visualizing a collection is to use data control components (i.e. tables), while all table cells are created dynamically, the implementation of the interface can hardly rely on bare XAML or XML markup (in the case of *MVVM* in *WPF* and *MVC* in almost any other frameworks). 

However, my UI Engine empowers a totally new design pattern, which is a derivation of *OOUI*, that keeps the complexity of a user interface unchanged despite how complicated the domain model would be. 

## How?

In a nutshell, users build up a query to access objects in a domain model. 

**However, the query is quite different from *SQL*.**

There are 2 major differences: 

### User Friendly "Syntax"

Users don't need to know coding, they can just access the data by mouse click. 

For example, a simple data structure of the school's database can be like this: 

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

> Please be aware that this oversimplified version is just for demonstration, while the UI Engine works best for visualizing databases far more complicated than this. 

Any arbitrary property of an object, for example, student *Alice*'s *first* *midterm* *score* of *Math* course, can be accessed via the following interaction: 

![](demo1.gif)

*Access and modify data*

> Please be aware that this is only one possible implementation of the interaction logic supported by the UI Engine. 
> 
> More information on this will be elaborated in other sections. 

As we can see, simple data access does not require any knowledge of coding: the procedure is quite intuitive. 

### Real-Time Feed Back

If we treat this interaction as programming (i.e. building up queries), users as programmers can never make syntax errors due to the nature of this interactive logic. They have to enter valid entries in order to navigate to next property. 

## Why this design pattern works?

The essence of this design pattern (a modified *OOUI*) is that every visual control is **automatically** generated (by *UI Engine*) directly from domain model. 

There are numerous types and styles of visual controls, however, in their very nature, they are representations of objects with explicitly specified types. 

Here are some examples:

| Visual Control                  | Object Type               |
| ------------------------------- | ------------------------- |
| check box                       | `bool`                    |
| radio button                    | `Enum`                    |
| text box, text block, label ... | `string`, `int`, `double` |
| slider                          | `int`, `double`           |
| ...                             | ...                       |

This correspondence can be opaque for some more complicated controls such as interactive graphs, but as long as there is way to implement them with traditional design pattern, they are doable using *UI Engine* (and the code complexity should remain relatively the same). 

## For UI Developers

All they need to do is simply write customized user controls that binds to the *UI Engine*, instead of domain models. *UI Engine* will manage the references, sources and targets of these data bindings, As long as the *UI Engine* is activated, it will communicate with the view via event calls, and instantiate these customized user controls dynamically. 

In other words, the total amount of code that a UI developer needs to write remains reasonably constant even when the domain model grows considerably large. 

