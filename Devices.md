## Devices ##
Devices are either physical peripherals that can be connected to the camera or are "virtual" devices that provide some added functionality or information about the camera hardware. libpsinc provides some helper classes that make using many of these Devices trivial - and some are trivial to use to begin with.

### Devices with helper handlers ###
These devices can easily be used by instantiating the relevant class from the **libpsinc.device** namespace, though can still be accessed directly through the Camera.Devices property should you so wish.

To attach a device handler to the camera, simply create the device and pass the Camera it resides on in to the constructor. Once the camera is connected, the device is live:
```csharp
	this.camera = new Camera();
	this.led = new LEDArray(this.camera);
	this.camera.ConnectionChanged += (c) => {
		if(c)
		{  
			//the LED Array device can now be controlled...
			this.led.PrimaryMode = LEDArray.Mode.Sweep;
			this.led.PrimaryColour = LEDArray.Colour.Red;
			this.led.Flush();
		}
	};
	this.camera.Initialise();
```
Devices that don't have handlers are generally either so simple that they don't need them or are intended for internal use (see the Query device for an example).

Devices with handlers available are:
* **Prox reader**
A prox card reader. Hook into the CardPresented event to receive the data read from a prox card presented to the card reader. You can set the amount of data read through the ReadLength property. You can set the read length before or after connection is complete; it will be flushed through to the camera on each iteration of the polling thread after connection. Remember to dispose the prox object when you've finished with it in order for it to exit the thread.
```csharp
	this.prox = new Prox(this.camera);

	// ReadLength is the number of 16-byte pages to read in addition to the
	// initial 20-byte page which contains the unique card ID.
	this.prox.ReadLength = 2;

	// ID contains the unique ID of the card, converted to an int representation.
	// data contains all of the data read from the card.
	this.prox.CardPresented+= (ID, data) => { Console.WriteLine("Card " + ID +" presented");};
```

* **Electronic lock**
The electronic lock output on the camera can be controlled through the SimpleLock helper class. Simply construct it and after camera connection is complete you can send either Lock or Unlock signals:

```csharp
	this.door = new SimpleLock(this.camera)
	...
	// After the camera is connected you can then issue lock...
	this.door.Lock();
	// ...And unlock signals
	this.door.Unlock();
```

* **LED array**
The LED array, if fitted, is a bank of five multicoloured LEDs. They can be issued with a _mode_ and _colour_, both of which are applied to all LEDs, and an _override mode_ and _override colour_. The override mode specifies which LEDs to override with the specified colour. This allows you to, for example, have a sweeping red light (configured using the mode and colour) with a constant central blue LED (configured using the override mode and colour). Modes are not written to the camera when set; instead you should call Flush() when you have configured all four properties as desired:-

```csharp
	this.camera = new Camera();
	this.led = new LEDArray(this.camera);
	this.camera.ConnectionChanged += (c) => {
		if(c)
		{  
			// The LED Array device can now be controlled
			// so let's set it up as described above...
			this.led.PrimaryMode = LEDArray.Mode.Sweep;
			this.led.PrimaryColour = LEDArray.Colour.Red;
			this.led.OverrideMode = LEDArray.Override.Central;
			this.led.OverrideColour = LEDArray.Colour.Blue;
			this.led.Flush();
		}
	};
```

* **LED pair**
The LED pair, if fitted, is a pair of multicolour LEDs. This is a similar, but much simpler, signalling device to the LED Array and is commensurately simpler to use. The colour of both LEDs is set in one call through the Device:

```csharp
	this.led = new LEDPair(this.camera);
	...
	// After connection, when appropriate...
	this.led.Flush(LEDPair.Colour.Red, LEDPair.Colour.Green);
```

* **Serial number**
The serial number device simply returns the immutable serial string of the device, formatted nicely:
```csharp
	this.serialNumber = new SerialNumber(this.camera);
	...
	// After connection, when appropriate...
	Console.WriteLine(this.serialNumber.Read());
```

###Devices without handlers###
The following devices do not have handlers; you must access them directly through the Devices property of the Camera:

* **Device name**
This is the user-settable device name. When written, this is stored on the camera and used alongside the immutable serial number to modify the USB descriptors the camera provides so that cameras can be easily identified and selected at connection.
```csharp
	//Remember to wait until the camera is connected before performing Device access
	this.camera.Devices["Name"].Write("testname");
	string name = this.camera.Devices["Name"].ReadString();
```
* **Storage**
There are two areas of generic storage available on the Camera; Storage 0 has a capacity of 502 bytes and Storage 1 has a capacity of 127 bytes. These areas can be used to store any useful data (for example, the lens correction parameters for a camera can be stored on-board and then retrieved for application whenever it's used).
```csharp
	//Remember to wait until the camera is connected before performing Device access
	this.camera.Devices["Storage0"].Write((byte[])example);
	byte[] retrieved = this.camera.Devices["Storage0"].Read();
```
* **Defaults**
The Defaults device configures the default values that the camera sets at startup. It's not recommended that you modify these defaults as these are known safe values and will allow a camera that has been misconfigured to recover by resetting it to defaults or power cycling; it's safer to store your application-specific defaults locally and set up the camera after it has connected.

* **Query**
The Query device is used internally by libpsinc to determine the type of imaging chip and which devices the Camera firmware supports (note that the camera can only report what devices it supports - not which devices are physically connected).

* **Secure Lock**
The Secure Lock device operates similarly to the electronic lock, but using an encrypted channel to prevent man-in-the-middle attacks between PC, camera and lock. If you need to work with the secure lock, get in touch with [PSI](http://www.psi-ltd.com/) for further details.