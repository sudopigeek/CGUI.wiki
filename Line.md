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

## Sample project:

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
            Line line = new Line(Color.White, 10, 10, 100, 100);           
            s.Controls.Add(line);
            driver.RenderScreen(s);
        }
    }
}

```

## Output:

![ALT](https://github.com/sudopigeek/CGUI/blob/main/line.jpg)