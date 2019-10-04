# UI Engine
(The name of this project may be changed in the future)
## Overview
This section is a brief introduction to the project. 
### What is it?
It is supposed to be an engine providing an absolutely different way of implementing user interactions. Users It is actually a bit like interaction by voice control. 

For example, 

**How is it different?**

From a user's point of view, the interaction with a conventional graphic user interface consists of three parts (basically):

1. Have an idea on the goal that is about to be achieved. 
2. Find controls/components on the interface that can be utilized. 
3. Interact with these controls/components and expect to see any desired changes. 

From our experience with a various different graphic interfaces ( i.e. windows ), step 2 is the most time consuming one, and in fact, many opacities that involves using a software comes from finding the exact location and usage of a group of buttons. Sometimes, we may even wonder why are software developers think so deviated from our understanding of the software? Some sophisticated software even needs a user manual to tell its customers how to find these buttons/controls. 

However, these opacities are totally unnecessary, if we can find a way of directly telling the computer to do something in demand. 

And this is the purpose of this UI engine: **It allows developers to create a interaction solution that performs better when the logic behind a user interface is considerably complicated.**

**Actually, it is a little bit like voice control**

Consider this example:

>  You talk to your phone: How is the weather like today? Then it gives out the desired information. 

Let's formalize your instruction:

> Get `weather` of `today` at `my location` 

Now this is a well-defined instruction, and then format it:

> `Weather.Where(weather.Date == Today).Where(weather.Location == Location.myLocation)`

The line of text above would be something very similar to the way of interaction by using the UI engine. (But *different way of storing weather data may lead to various way of accessing it*, for example, the instruction may also be like `Location.myLocation.Weather.Where(weather.Date == Today)`)

**But it looks horrible to use, do we really need to type all of these?**

The specific way of interaction is not determined by the engine. In other words, every developer can have his/her own way of implementing and illustrating this type of interface. 

For example, in the demo included in the project folder, I use a group of drop boxes to allow the users select and navigate through objects by just simply clicking the mouse. 

**I don't see if there is any advantages compered to conventional graphic interfaces**

As the internal logic of a software getting more complicated, the complexity of developing an interface increases dramatically. Front end developers would need to a great amount of data binding between view and model (no matter in what design pattern). Correspondingly, the difficulty of maintenance increases as well. On the other hand, users have to figure out how to use these more and more opaque interfaces by themselves, which significantly affects productivity. 

The developers have little idea on what **exact operations** the users may take, so they have no choice but to offer basic combinations of intractability to the users, and expect them to assemble these controls and achieve their goals. One of the way of solving this paradox is to give users more freedom in doing what they want. 

By using this engine, users are able to actively query desired data and **directly** manipulate them, instead of spending time trying to figure out **how to use controls** to do anything. For front end developers, it means they just need to write less code, and leave all of the possibilities to the users. 