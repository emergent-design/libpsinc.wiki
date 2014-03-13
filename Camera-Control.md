All of the features of the imaging chip are exposed to be modified as you see fit. The details of the features available is beyond the scope of this documentation - take a look at the xml file for the chip you're using for a full listing of what's available.

### Common features ###
There are some features that are so fundamental that they're supported in some form by all imaging chips that could be built into the camera range. Rather than have to modify the application code should feature names vary between imaging chips, these can be accessed through the Aliases property of the Camera object.
These also tend to be the most useful features of the camera, so simply exploring the features available through the Aliases property is usually a quicker and easier way to get to grips with a camera than turning to the raw XML description of the whole feature set.

```csharp
	// Regardless of the imaging chip in the camera, 
	// these instructions will enable automatic gain and exposure control.
	this.camera.Aliases.AutoGain.Value	= 1;
	this.camera.Aliases.AutoExposure.Value	= 1;
	// (Plus you get code completion working on your side)
```

The one common feature that isn't accessed through the Aliases property is the flash. The flash is accessible directly through Camera.Flash. This is a simple numeric value - set it to zero to turn the flash off. The higher the number, the brighter the flash.

### Chip-specific features ###
More esoteric features of a chip must be accessed using the feature name as declared in the embedded xml.
To use one of these features, first look it up in the xml file and take note of the feature name for use thus:

```csharp
	this.camera.Features["Black Level Calibration Value"].Value = 100;
```

Both Common and Chip-specific Features are written to the camera when they are set, but rather than causing a read from the camera whenever they are read a local cache of the feature values is maintained. When the camera connection is made, all features are synchronised with the camera and from that point on should normally only be changed by the current connection (so the cache should remain synchronised). If you suspect a feature may have changed on the hardware for some reason you can call Refresh() on the feature in question prior to reading its value, though unless a feature is specifically stated to behave in such a way this is unlikely to occur.