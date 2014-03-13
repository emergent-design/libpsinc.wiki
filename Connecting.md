By default the Camera class will attempt to connect to the first compatible camera that it finds on any USB bus when you call Camera.Initialise(). It's useful to have hooked into the ConnectionChanged event on the Camera before this point, as there is no guarantee that the Camera has actually connected when the Initialise call exits. Instead you should perform any post-connection configuration of the camera when the ConnectionChanged event fires.

```csharp
	this.camera = new Camera();
	...
	this.camera.ConnectionChanged += c => {
		if (c)
		{
			//We can only set values on the camera after it's connected...
			this.camera.Aliases.AutoGain.Value	= 1;
			this.camera.Aliases.AutoExposure.Value	= 1; 
		}
	};
	this.camera.Initialise();
```

### Connecting to specific cameras ###
It can be useful in systems with multiple cameras to be able to connect to a specific device. Camera.Initialise() takes two parameters to help with this - a bus index and a serial string.

If the bus is non-zero, the Camera will only look for devices on the bus indexed. If you only have two cameras and they each get plugged into a different bus, this may be all you need to use. For systems with multiple cameras on the same bus, or where there is no guarantee which bus the desired camera will be connected to, you can set a serial string. This takes the form of a regular expression and the first camera found presenting a serial descriptor which matches the expression in the string will be connected to.

The serial descriptor is a concatenation of the unique serial number of the camera with the mutable name of the camera. By either noting the serial number of a given camera or by setting the camera name to a known value, an appropriate serial regex can be used to connect to the camera:

```csharp
	this.camera1 = new Camera();
	this.camera2 = new Camera();
	...
        //camera1 will always connect to the camera with the name "main"
	this.camera1.Initialise(".*:main");
        //camera2 will always connect to the camera with the name "secondary"
	this.camera2.Initialise(".*:secondary");
```

Use the SerialNumber [Device](Devices) to read the fixed serial number of the camera, or use the Name Device to set or read the camera name (which is written to non-volatile memory in the camera).