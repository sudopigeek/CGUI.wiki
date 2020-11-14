The Rectangle control is useful for changing part or all of the screen to a certain color, or outlining a control or controls. Start by creating an instance:
```c#
Rectangle rectangle = new Rectangle(10, 10, 50, 30, Color.Blue);
```
Add it to the screen's list of controls:
```c#
screen.Controls.Add(rectangle);
```
Then render the screen, as usual:
```c#
driver.RenderScreen(screen);
```
Like the Line control, you can also change its color and call the update method:
```c#
rectangle.Color = Color.Blue;
rectangle.Update();
```