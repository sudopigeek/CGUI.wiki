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