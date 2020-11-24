The TextBox control is the most complex control in CGUI (as of version 1.2.0). It renders a box on the screen with a cursor that the user can use to enter text, numbers, and symbols. First, create an instance using one of the multiple overloads:
```c#
TextBox textbox = new Textbox(10, Color.White, 30, 30);
```
The TextBox control has eight properties:
* UnfocusForeColor { get; set; } : The textbox's foreground (text) color when it is not in focus.
* UnfocusBackColor { get; set; } : The textbox's background color when it is not in focus.
* ForeColor { get; set; } : The textbox's text color, including the cursor.
* BackColor { get; set; } : The textbox's background color.
* Filter { get; set; } : Gets or sets the characters that are allowed in the textbox. Set this to blank ("") to disable.
* Mask { get; set; } : Gets or sets the mask character; set this to '~' to disable.
* BeepOnLimit { get; set; } : Determines whether or not to beep when the user attempts to enter characters outside of the textbox's character limit.
* Text { get; } : Gets the text currently in the textbox. 

As of CGUI version 1.2.0, the TextBox control has three events:
* OnDelete : Raised when a character is deleted from the textbox.
* OnKeyPress : Raised when a character is entered into the textbox, and returns the character entered in the 'sender' object.
* OnLimit : Raised when the user attempts to enter or delete characters outside of the textbox's character limit.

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
            TextBox tbox = new TextBox(15, 100, 100);
            s.Controls.Add(tbox);
            driver.RenderScreen(s);
        }
    }
}
```
## Output:
![textbox](https://github.com/sudopigeek/CGUI/blob/main/textbox.jpg?raw=true)