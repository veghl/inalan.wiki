## Interactive Algorithm Animations (inalan) javascript library

This javascript library was designed to create simple, interactive algorithm animations.

Examples of algorithm animations created with inalan javascript library can be found here:
* [Basic Algorithms](http://anim.ide.sk/basic_algorithms.php)
* [Sorting Algorithms 1](http://anim.ide.sk/sorting_algorithms_1.php)
* [Sorting Algorithms 2](http://anim.ide.sk/sorting_algorithms_2.php)

The source codes of some examples can be found in the examples folder of the project.

**The main benefits of these animations are:**
* They are automatically controlled by Reset, Start/Stop, Previous step, Next step buttons. The creator of animation only needs to define the steps as javascript functions. During this definition, do-while type of loops can be used to repeat some steps.
* Red, yellow, and green columns represent the variables and array elements. During the animation, students can change the heights some of these columns by resizing them.
* Source code can be added to the animation, where the lines of code can be highlighted as the animation runs.
* The indexes in the arrays can be shown under the arrays in an easily understandable way.

**Classes in the library for creating animations:**  
* [Stage](https://github.com/veghl/inalan/wiki/1.1-Stage-class) - Every animation must contain one stage, which is linked to an HTML canvas element. Everything that students see during the animation is drawn on the Stage. The control panel is automatically shown on the bottom of the Stage; other elements (VisuVariable, VisuArray, VisuCode, VisuLabel, etc.) should be added to the Stage by the creator of the animation.
* [VisuVariable](https://github.com/veghl/inalan/wiki/1.2-VisuVariable-class) - Simple variable represented by a column.
* [VisuArray](https://github.com/veghl/inalan/wiki/1.3-VisuArray-class) - Array of VisuVariables.
* [VisuCode](https://github.com/veghl/inalan/wiki/1.4-VisuCode-class) - Source code or pseudocode shown for the students.
* [VisuLabel](https://github.com/veghl/inalan/wiki/1.5-VisuLabel-class) - Simple texts, comments.
* [VisuButton](https://github.com/veghl/inalan/wiki/1.6-VisuButton-class) - Button for advanced creators (used in bottom control panel).
* [VisuScrollbar](https://github.com/veghl/inalan/wiki/1.7-VisuScrollbar-class) - Scrollbar for advanced creators (used in bottom control panel).