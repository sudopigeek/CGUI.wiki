Custom keypresses are useful if you want to run something when a specific key or combination of keys are pressed. Below is an example for creating a custom keypress for a textbox:
```c#
using System;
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
            TextBox t = new TextBox(15, 10, 30);
            // Create keypress for the A key:
            KeyPress p = new KeyPress(ConsoleKey.A);
            // Attach the KeyPress' event to our Kernal_OnPress event method:
            p.OnPress += Kernel_OnPress;
            // Add keypress to the textbox's list of keypresses:
            t.KeyPresses.Add(p);
            Screen s = new Screen();
            s.Controls.Add(t);
            driver.RenderScreen(s);
        }

        private void Kernel_OnPress(object sender, CGUI.ConsoleKeyInfo info)
        {
            // This is run when the A key is pressed.
        }
    }
}
```
You can also make a keypress instance that listens for more than one key. For example, instead of `Keypress(ConsoleKey.A);`, you can do `KeyPress(ConsoleKey.A, ConsoleModifiers.Control);`, which will listen for the Control+A keyboard combination.