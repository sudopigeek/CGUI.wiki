### Welcome to the Usage page!

#### To begin, add `using CGUI;` at the top of your file.

```c#
using System;
using CGUI;
using Sys = Cosmos.System;
using System.Drawing;

namespace cguitest
{
    public class Kernel : Sys.Kernel
    {
        protected override void BeforeRun()
        {
            
        }

        protected override void Run()
        {
            
        }
    }
}
```

#### Add a VGADriver class variable right before your `BeforeRun()` method, and initialize it in that method:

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
            
        }
    }
}
```

#### Now you can implement the controls defined in CGUI in your `Run()` method. In this example, we create a label:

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
            Label label = new Label("Text", 10, 10);
        }
    }
}
```

#### Controls in CGUI can't be standalone and need a screen to be on. Therefore, we create a Screen and add the control (the Label in this case) to the Screen's list of controls:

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
            Label label = new Label("Text", 10, 10);
            Screen s = new Screen();
            s.Controls.Add(label);
        }
    }
}
```

#### When all the controls' properties for a given screen are configured, we tell the driver to render the screen:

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
            Label label = new Label("Text", 10, 10);
            Screen s = new Screen();
            s.Controls.Add(label);
            driver.RenderScreen(s);
        }
    }
}
```

#### The Button control has an event that fires when the user presses Enter/Return while it has focus. To use it, create a button and make a event method called Btn_OnEnter, then link it to the Buttons' OnEnter event, like so:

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
            Label label = new Label("Text", 10, 10);
            Button btn = new Button("Enter", 50, 50);
            btn.OnEnter += Btn_OnEnter;
            Screen s = new Screen();
            s.Controls.Add(label);
            s.Controls.Add(btn);
            driver.RenderScreen(s);
        }

        private void Btn_OnEnter(object sender, EventArgs e)
        {
            
        }
    }
}
```

#### Then you can put whatever you want to run in the event method, such as changing the label's text or creating and rendering a whole new screen. 

#### This walkthrough is just scratching the surface on CGUI's features; explore CGUI's docs on the right or look through the XML documentation in Visual Studio for more!