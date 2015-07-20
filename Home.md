## Interactive Algorithm Animations (inalan) javascript library

This JS library was designed to create simple, interactive algorithm animations.

Examples of algorithm animations created with inalan javascript library can be found here:
* ...
* ...

**The main benefits of these animations are:**
* They are automatically controlled by Reset, Start/Stop, Previous step, Next step buttons. The creator of animation only needs to define the steps as javascript functions. During this definition, do-while type of loops can be used to repeat some steps.
* Red, yellow, and green columns represent these variables and array elements. During the animation, students can change the heights some of these columns by resizing them.
* Source code can be added to the animation, where the lines of code can be highlighted as the animation runs.
* The indexes in the arrays can be shown under the arrays in an easily understandable way.

**Classes in the library for creating animations:**  
* [Stage](https://github.com/veghl/inalan/wiki/Stage) - Every animation must contain one stage, which is linked to an HTML canvas element. Everything that students see during the animation is drawn on the Stage. The control panel is automatically shown on the bottom of every Stage, other elements (VisuVariable, VisuArray, VisuCode, VisuLabel, etc.) should be added to the Stage by the creator of the animation.
* [VisuVariable](https://github.com/veghl/inalan/wiki/VisuVariable) - Simple variable represented by a column.
* [VisuArray](https://github.com/veghl/inalan/wiki/VisuArray) - Array of VisuVariables.
* [VisuCode](https://github.com/veghl/inalan/wiki/VisuCode) - Source code shown for the students.
* [VisuLabel](https://github.com/veghl/inalan/wiki/VisuLabel) - Simple texts, comments.
* [VisuButton](https://github.com/veghl/inalan/wiki/VisuButton) - Simple button for advanced creators.
* [VisuScrollbar](https://github.com/veghl/inalan/wiki/VisuScrollbar) - Simple scrollbar for advanced creators.