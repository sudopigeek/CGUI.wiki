The Button control is one of CGUI's newest controls. To use it, first create an instance:
```c#
Button button = new Button("Enter", 100, 100);
```
The Button control has four properties:
* UnfocusTextColor { get; set; } : The text color when the button is not in focus.
* UnfocusBackColor { get; set; } : The background color when the button is not in focus.
* TextColor { get; set; } : The button's text color.
* BackColor { get; set; } : The button's background color.

The Button control also has a "click" event:
* OnEnter : Raised when the user presses the enter/return key.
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
            Button button = new Button("Enter", 80, 80);
            s.Controls.Add(button);
            driver.RenderScreen(s);
        }
    }
}
```
## Output:
![button](https://github.com/sudopigeek/CGUI/blob/main/button.jpg?raw=true)