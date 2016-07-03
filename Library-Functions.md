### PlotLine
##### Definition
`void PlotLine(int x0, int y0, int x1, int y1, int color);`
##### Arguments 
* `x0` - X start coordinate for the line 
* `y0` - Y start coordinate for the line 
* `x1` - X end coordinate for the line
* `y1` - Y end coordinate for the line
* `color` - color of the line
 
##### Description
Funcition excepts two endpoints (`x0,y0 x1,y1`) and plots a line between them. The color of the line is defined as `color`, and should have the proper RGB bit components for your display. 

_See also:_
+ **PlotVLine**
+ **PlotHLine**
<hr>

### PlotVLine
##### Definition
`void PlotVLine(int x, int y, int length, int color);`
##### Arguments 
* `x` - X start coordinate for the line
* `y` - Y start coordinate for the line 
* `length` - Length of the line 
* `color` - Color of the line 

##### Description 
This function excepts an endpoint (`x,y`) and a length (`length`) and plots a vertical line with those values. `length` can be either positive or negative, where a positive is a upward direction, and a negative is a downward direction. It is recommended to use this function for vertical lines instead of **PlotLine**, as this function is specifically optimized for vertical lines.  The color of the line is defined as `color`, and should have the proper RGB bit components for your display.  
<hr>


### PlotHLine
##### Definition
`void PlotHLine(int x, int y, int length, int color);`
##### Arguments 
* `x` - X start coordinate for the line
* `y` - Y start coordinate for the line 
* `length` - Length of the line 
* `color` - Color of the line 

##### Description 
This function excepts an endpoint (`x,y`) and a length (`length`) and plots a horizontal line with those values. `length` can be either positive or negative, where a positive is a forward direction, and a negative is a backwards direction. It is recommended to use this function for horizontal lines instead of **PlotLine**, as this function is specifically optimized for horizontal lines.  The color of the line is defined as `color`, and should have the proper RGB bit components for your display. 
<hr>

### PlotRectangle 
##### Definition
`void PlotRectangle(int x, int y, int w, int h, int color);`
##### Arguments 
* `x` - X coordinate for the top left corner of the rectangle 
* `y` - Y coordinate for the top left corner of the rectangle
* `w` - Width of the rectangle
* `h` - Height of the rectangle 
* `color` - Color of the rectangle 

##### Description 

_See also:_
+ **PlotFilledRectangle**
+ **PlotRoundedRect**
+ **PlotFilledRoundedRect**
<hr>
