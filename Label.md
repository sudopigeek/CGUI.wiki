The Label control is for displaying text on the screen.  To begin, create an instance:
```c#
Label label = new Label("Label Text", Color.White, 50, 50);
```
The Label class has two properties:
* Text { get; } : Gets the label's text.
* foreColor { get; set; } Gets or sets the label's text color.

Then we can do the usual process of adding it to our screens' control list and rendering the screen:
```c#
screen.Controls.Add(label);
driver.RenderScreen(screen);
```
You can also change the label's text:
```c#
label.Update("This is new text.");
```
As of CGUI version 1.2.0, you can now render multiline labels. Simply put "\n" in the label's text where you want it to render another line, like so:
```c#
Label label = new Label("First Line\nSecond Line", Color.White, 50, 50);
// OR
label.Update("First Line\nSecond Line");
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
            Label label = new Label("This is a label.", 20, 20);
            s.Controls.Add(label);
            driver.RenderScreen(s);
        }
    }
}
```
## Output:
![Label](https://github.com/sudopigeek/CGUI/blob/main/label.jpg?raw=true)