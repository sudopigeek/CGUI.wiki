The Line control is one of the simplest controls in CGUI. To use it, simply create an instance:
```c#
Label label = new Label(Color.White, 10, 10, 50, 50);
```
Then, add it to your screen's list of controls:
```c#
screen.Controls.Add(label);
``` 
Finally, render the screen using the VGADriver:
```c#
driver.RenderScreen(screen);
```
You can also change the label's color:
```c#
label.Color = Color.Green;
label.Update();
```