The Line control is one of the simplest controls in CGUI. To use it, simply create an instance:
```c#
Line line = new Line(Color.White, 10, 10, 50, 50);
```
Then, add it to your screen's list of controls:
```c#
screen.Controls.Add(line);
``` 
Finally, render the screen using the VGADriver:
```c#
driver.RenderScreen(screen);
```
You can also change the line's color:
```c#
line.Color = Color.Green;
line.Update();
```