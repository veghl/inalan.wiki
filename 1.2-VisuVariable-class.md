![VisuVariable](https://raw.githubusercontent.com/veghl/inalan/master/wiki_images/VisuVariable.png)

***

### Constructors:
**_VisuVariable (name, value)_**  
>Creates a VisuVariable object. The variable created with this constructor will not be changeable by the users. To make it changeable we need to set the changeable property of the VisuVariable to true.
>
> - _name_: the visible name of the VisuVariable, will be shown under the column representing the variable.
> - _value_: the value (height of the red column) of the variable. The value must be >=0. The default height of the whole column of the variable is 180 pixels, but if the value parameter in the constructor is set to >180, the whole height of the column will be increased.
>
>**Example:**   
>```javascript
>var b = new inalan.VisuVariable("b", 115);
>b.x = 320;
>b.y = 250;
>stage.add(b, "b");
>```

**_VisuVariable (name, value, changeable)_**  
>Creates a VisuVariable object. The variable created with this constructor will be changeable by the users if the changeable parameter is true, otherwise it will not be changeable. To set the changeability later, we need to set the changeable property of the VisuVariable to false/true.
>
> - _name_: the visible name of the VisuVariable, will be shown under the column representing the variable.
> - _value_: the value (height of the red column) of the variable. The value must be >=0. The default height of the whole column of the variable is 180 pixels, but if the value parameter in the constructor is set to >180, the whole height of the column will be increased.
>
>**Example:**   
>```javascript
>var b = new inalan.VisuVariable("b", 115, true);
>b.x = 320;
>b.y = 250;
>stage.add(b, "b");
>```

### Properties:
**_x_**  
>Defines the X coordinate of the VisuVariable on the stage. The registration point of the VisuVariable is marked with the yellow cross in the image above.
>
>**Example:**   
>```javascript
>stage.get("b").x = 330;
>```

**_y_**  
>Defines the Y coordinate of the VisuVariable on the stage. The registration point of the VisuVariable is marked with the yellow cross in the image above.
>
>**Example:**   
>```javascript
>stage.get("b").y = 260;
>```

**_value_**  
>The value of the variable (the height of the red column). Must be between minValue and maxValue: minValue <= value <= maxValue, otherwise the value will be automatically set to minValue or maxValue.
>
>**Example:**   
>```javascript
>stage.get("b").value = 125;
>```

**_minValue_**
>The minimum value of the variable (the minimum height of the red column). Must be between 0 and the maxValue. If the variable is set to changeable, this property defines the minimum value that is possible to set up by the users.
>
>**Example:**   
>```javascript
>stage.get("b").minValue = 15;
>```

**_maxValue_**
>The maximum value of the variable (the minimum height of the red column). Must be >=0. If the variable is set to changeable, this property defines the maximum value that is possible to set up by the users.
>
>**Example:**   
>```javascript
>stage.get("b").maxValue = 165;
>```

**_changeable_**
>If this property is set to true, the users can change the value of the variable by resizing the red column (this is indicated with gray up-down arrow at the top of the red column). If the changeable property is false, the users can not resize the column. This property automatically become false after compare, copy, move, swap, sum animations. If we want the VisuVariable be changeable after these animations, it is necessary to set the changeable property to true when these animations finish (in the next step function in our source code).
>
>**Example:**   
>```javascript
>stage.get("b").changeable = true;
>```

### Methods:

**_setHeight (height)_**
>This method sets the height of the VisuVariable. Default height is 180 pixels.
>
> - _height_: the new height of the whole column of the VisuVariable.
>
>**Example:**   
>```javascript
>stage.get("b").setHeight(200);
>```

**_randomize (min, max)_**
>This method sets a random value for the VisuVariable.
>
> - _min_: the minimum of the random value. Must be: min >= minValue
> - _max_: the maximum of the random value. Must be: max <= maxValue
>
>**Example:**   
>```javascript
>stage.get("b").randomize(30,150);
>```

**_setDefaultColor ()_**
>This method sets the color of the column of the VisuVariable to the default red color. This might be useful after some operations, when the color of the column was changed.
>
>**Example:**   
>```javascript
>stage.get("b").setDefaultColor();
>```

**_setGreenColor ()_**
>This method sets the color of the column of the VisuVariable to green (instead of the default red color). For example, it can be useful to set the color of the column to green, when during a sorting algorithm the element is on its right place.
>
>**Example:**   
>```javascript
>stage.get("b").setGreenColor();
>```