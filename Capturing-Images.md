Once the camera is initialised, it will begin capturing images immediately. All you need to do to get access to the captures images is to handle the Acquired event:
```csharp
	this.camera.Acquired += i => this.OnCapture(i as Bitmap);
```
And do whatever you want with the image you just received.

### Custom image handlers ###
By default libpsinc produces images as System.Drawing.Bitmap objects. For many applications this is perfectly adequate, but if you'd rather receive your images in some other format you just need to produce an image handler for libpsinc to use when converting the data from the camera into an object. When you receive the Acquired event, simply cast the image to the appropriate type:
```csharp
// An image handler for Gtk applications that produces a Pixbuf image
public class GtkImageHandler : ImageHandler
{
	public override object Decode(ColourMode colour, byte [] buffer, int width, int height)
	{
		Pixbuf result	= null;
		int w 			= colour == ColourMode.Monochrome ? width : width - 4;
		int h			= colour == ColourMode.Monochrome ? height : height - 4;
		
		if (w > 0 && h > 0)
		{
			result = new Pixbuf(Colorspace.Rgb, false, 8, w, h);
			
			unsafe 
			{
				switch (colour)
				{
					case ColourMode.Monochrome:		this.DecodeMono(buffer, (byte *)result.Pixels, width, height, result.Rowstride);			break;
					case ColourMode.BayerGrey:		this.DecodeGrey(buffer, (byte *)result.Pixels, width, height, result.Rowstride);			break;
					case ColourMode.BayerColour:	this.DecodeColour(buffer, (byte *)result.Pixels, width, height, result.Rowstride, true);	break;
				}
			}
		}
			
		return result;
	}
}

///And then, when setting up your camera...
class Example
{
	protected Camera camera = new Camera();
	public Example()
	{
		this.camera.ImageHandler = new GtkImageHandler();
		this.camera.Acquired += i => this.Render(i as Gdk.Pixbuf);
		this.camera.Initialise();
	}
...
}

```

### Pausing and resuming ###
If you don't want to keep streaming images from the camera constantly, you can pause it then resume when you're ready to receive more data:
```csharp
	//Pause the camera when we're not using it...
	this.camera.Pause();

	//Do something time consuming that doesn't require any image capture
	this.DoComplicatedStuff();

	//...and then resume again when we're ready
	this.camera.Resume();

```
Note that while the camera is paused you won't get timely ConnectionChanged events as these are emitted by the main thread of the camera.