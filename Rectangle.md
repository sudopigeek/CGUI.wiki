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
## Sample Project:
```c#
using CGUI;
using Sys = Cosmos.System;
using System.Drawing;

namespace cguitest
{
    public class Kernel : Sys.Kernel
    {
        VGADriver driver;
        protected override void BeforeRun()
        {
            driver = new VGADriver();
        }

        protected override void Run()
        {
            Screen s = new Screen();
            CGUI.Rectangle rect = new CGUI.Rectangle(50, 50, 120, 200, Color.Blue);
            s.Controls.Add(rect);
            driver.RenderScreen(s);
        }
    }
}
```
## Output:
![rectangle](https://github.com/sudopigeek/CGUI/blob/main/rectangle.jpg?raw=true)