The Picture control is self-explanatory; it renders an image. To use it, we first create a bitmap instance and then pass it to the Picture:
```c#
Bitmap bitmap = new Bitmap("somefile.bmp");
Picture picture = new Picture(bitmap, 30, 30);
```
The Picture control has two properties:
* Image { get; set; } Gets or sets the image.
* borderColor { get; set; } Gets or sets the border color of the image; set this to Color.Empty to disable.

If the border or image has changed, simply run the update method to apply the changes:
```c#
picture.Update();
```