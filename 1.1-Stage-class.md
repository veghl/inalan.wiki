![Stage](https://raw.githubusercontent.com/veghl/inalan/master/wiki_images/Stage.png)

***

### Constructor:
**_Stage (canvasId)_**
>Before we create any other object, we need to create a Stage object. Later, we can add other objects to the Stage object.
>
> - _canvasId_: the ID of the HTML canvas element.
>
>**Example:**   
>```javascript
>var stage = new inalan.Stage("myCanvas");
>```
>Where "myCanvas" is the ID of the HTML5 canvas element.   
>```html
><canvas id="myCanvas" width="700" height="500"></canvas>
>```

### Properties:
**_fps_**
>Defines the FPS of the animation. By default the FPS is set to 24.
>
>**Example:**   
>```javascript
>stage.fps = 30;
>```

**_vars_**  
>Any variable which we use to control the animation, e.g. loop index variables, we should store in this property (object). Otherwise, the back buttons (◄◄,◄) will not work properly.
>
>**Example:**   
>```javascript 
>stage.vars.i = 0;   
>stage.vars.j = 0;
>```

### Methods:
**_showAllButtons ()_**
>Shows all control buttons. In default the one step back (◄) and the one step forward buttons (►) are hidden, other buttons are shown. Using this method all buttons will be shown.
>
>**Example:**    
>```javascript
>stage.showAllButtons();
>```

**_add (visuData, id)_**
>We can use this method to add Visu... objects to the stage. Before we add any object to the stage, we need to create it using the object's constructos.
>
>- _visuData_: a Visu... object created in javascript.   
>- _id_: a string, which defines the ID of the object on the stage. The ID will not be visible anywhere on the stage, it is only an identifier for the programmer. Every object's ID on the stage must be different. We can use the ID to refer to the object using the Stage.get method.
>
>**Example:**    
>```javascript
>var c = new inalan.VisuVariable("c", 75, true);
>c.x = 100;
>c.y = 200;   
>stage.add(c, "c");
>```

**_get (id)_**
>Using this method we can refer to any object on the stage by the object's ID.
>
>- _id_: the ID of the object on the stage. The ID was set when we added the object to the stage.   
>
>**Example:**    
>```javascript
>stage.get("c").x = 150;   
>stage.get("c").y = 250;
>```

**_setSteps (stepFunctions)_**
>Using this method we can set the sequence and the repetition of the steps in animation.
>
> - _stepFunctions_: an array, containing the steps of animation. Every step should be a Javascript function.
>
>It is important what the step functions return. If we control the animation using the ►, ►► buttons, the animation behaves differently depending on the return value of these functions.   
> - If a step function **doesn't return anything (or returns negative value)**, the animation stops after the function execution.   
> - If a step function **returns 0**, the animation automatically calls the next step (next step function) after the function execution.   
> - If a step function **returns a positive number (>0)**, the animation waits milliseconds defined by the return value (when using the ►► button), or the animation stops after the function execution (when using the ► button).
>
>We can repeat some steps in animation. To do some repetitions, we need to add the steps we want to repeat into an array (inside the stepFunctions array), and after this array we need to add a condition function instead of a step function. While this condition function returns true, the steps will be repeated.   
>
>**Example:**   
>```javascript
>stage.setSteps([ 
>                   step1,
>                   step2,
>                   [ 
>                      step3,
>                      step4 
>                   ], conditionFunction1
>               ]);
>``` 
>Where "step1", "step2", "step3", "step4" and "conditionFunction1" are Javascript functions. E.g.: 
>```javascript  
>var step1 = function () { 
>               stage.compare(stage.get("c"), stage.get("d")); 
>            }   
>```
>In this example, first, the "step1" and the "step2" functions are called. After these, the "step3" and the "step4" functions are called. These last two functions are repetead more times, while the "conditionFunction1" returns TRUE value.   
>   
>It is possible to repeat some steps inside another repetition. In this case we need to add another array containing step functions and a condition function into it. E.g.:
>```javascript
>stage.setSteps([ 
>                   step1,
>                   step2,
>                   [ 
>                      step3,
>                      step4,
>                      [
>                         step5, 
>                         step6
>                      ], conditionFunction2
>                   ], conditionFunction1
>               ]);
>```
>It is IMPORTANT, that every global variable we use in the condition functions (e.g. loop indexes) we need to store in the Stage.vars property. Otherwise the back control buttons (◄◄,◄) will not work properly!

**_compare (firstObject, secondObject)_**
>This method starts the comparison animation. During this animation the firstObject and the secondObject will be compared. They can be VisuVariables or elements of a VisuArray.
>
>**Example:**   
> The following code compares the VisuVariable "c" with the VisuVariable "d":
>```javascript
stage.compare( stage.get("c"), stage.get("d") );
>```
> The following code compares the 3rd and the 5th element of the VisuArray "a":
>```javascript
stage.compare( stage.get("a")[3], stage.get("a")[5] );
>```

**_copy (firstObject, secondObject)_**
>This method starts the copying animation. During this animation the firstObject will be copied to the secondObject. Both objects can be VisuVariables or elements of a VisuArray.
>
>**Example:**   
> The following code copies the VisuVariable "c" to the VisuVariable "d":
>```javascript
stage.copy( stage.get("c"), stage.get("d") );
>```
> The following code copies the 3rd element of the VisuArray "a" to the 5th element of the same array:
>```javascript
stage.copy( stage.get("a")[3], stage.get("a")[5] );
>```

**_move (firstObject, secondObject)_**
>This method starts the moving animation. During this animation the firstObject will be moved to the secondObject. Both objects can be VisuVariables or elements of a VisuArray.
>
>**Example:**   
> The following code moves the VisuVariable "c" to the VisuVariable "d":
>```javascript
stage.move( stage.get("c"), stage.get("d") );
>```
> The following code moves the 3rd element of the VisuArray "a" to the 5th element of the same array:
>```javascript
stage.move( stage.get("a")[3], stage.get("a")[5] );
>```

**_swap (firstObject, secondObject)_**
>This method starts the swapping animation. During this animation the firstObject will be exchanged with the secondObject. Both objects can be VisuVariables or elements of a VisuArray.
>
>**Example:**   
> The following code swaps the VisuVariable "c" and the VisuVariable "d":
>```javascript
stage.swap( stage.get("c"), stage.get("d") );
>```
> The following code swaps the 3rd and the 5th element of the VisuArray "a":
>```javascript
stage.swap( stage.get("a")[3], stage.get("a")[5] );
>```

**_sum (firstObject, secondObject)_**
>This method starts the summing animation. During this animation the firstObject will be added to the secondObject. Both objects can be VisuVariables or elements of a VisuArray.
>
>**Example:**   
> The following code adds the VisuVariable "c" to the VisuVariable "d":
>```javascript
stage.sum( stage.get("c"), stage.get("d") );
>```
> The following code adds the 3rd element of the VisuArray "a" to the 5th element of the same array:
>```javascript
stage.sum( stage.get("a")[3], stage.get("a")[5] );
>```