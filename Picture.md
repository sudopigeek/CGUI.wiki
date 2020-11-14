The Picture control is self-explanatory; it renders an image. First, create an instance:
```c#
Picture picture = new Picture(Image.FromFile(...), 30, 30);
```
The Picture control has two properties:
* Image { get; set; } Gets or sets the image.
* borderColor { get; set; } Gets or sets the border color of the image; set this to Color.Empty to disable.

If the border or image has changed, simply run the update method to apply the changes:
```c#
picture.Update();
```