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

#### This walkthrough is just scratching the surface on CGUI's features; look through CGUI's XML documentation in Visual Studio for more!