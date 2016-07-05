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
This function excepts a x and y coordinate (`x,y`) and a width (`w`) and height (`h`) and plots a rectangle with those values. `w` and `h` can be either negative or positive, where a negative is backwards/downwards direction and a positive is a forward/upward direction, respectively. The color of the rectangle is defined as `color`, and should have the proper RGB bit components for your display. 

_See also:_
+ **PlotFilledRectangle**
+ **PlotRoundedRect**
+ **PlotFilledRoundedRect**
<hr>


### PlotFilledRectangle 
##### Definition
`void PlotFilledRectangle(int x, int y, int w, int h, int color);`

##### Description 
Function is equivalent to **PlotRectangle** except it plots a filled version of it. Please see the section on **PlotRectangle** for more details.
<hr>


### PlotRoundedRect 
##### Definition
`void PlotRoundedRect(int x, int y, int w, int h, int r, int color);`
##### Arguments 
* `x` - X coordinate for the top left corner of the rectangle 
* `y` - Y coordinate for the top left corner of the rectangle
* `w` - Width of the rectangle
* `h` - Height of the rectangle 
* `r` - Radius of the rectangles corners 
* `color` - Color of the rectangle 

##### Description 
This function excepts a x and y coordinate (`x,y`), a width (`w`) and height (`h`), and a corner radius (`r`) and plots a rectangle with rounded corners with those values. `w` and `h` can be either negative or positive, where a negative is backwards/downwards direction and a positive is a forward/upward direction, respectively. The color of the rectangle is defined as `color`, and should have the proper RGB bit components for your display. 
<hr>


### PlotFilledRoundedRect
##### Definition
`void PlotFilledRoundedRect(int x, int y, int w, int h, int r, int color);`

##### Description 
Function is equivalent to **PlotRoundedRect** except it plots a filled version of it. Please see the section on **PlotRoundedRect** for more details.
<hr>


### PlotCircle 
##### Definition
`int  PlotCircle(int x, int y, int r, int color);`
##### Arguments 
* `x` - X coordinate for the center of the circle
* `y` - Y coordinate for the center of the circle
* `r` - Radius of the circle
* `color` - Color of the rectangle 

##### Description 
This function excepts a x (`x`) and y (`y`) coordinate for the center of the circle, and the radius (`r`) of the circle. The color of the circle is defined as `color`, and should have the proper RGB bit components for your display.

_See also:_
+ **PlotFilledCircle**
<hr>


### PlotFilledCircle
##### Definition
`int PlotFilledCircle(int x0, int y0, int r, int color);`

##### Description 
Function is equivalent to **PlotCircle** except it plots a filled version of it. Please see the section on **PlotCircle** for more details.
<hr>

