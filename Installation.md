Both the native and C# implementations of libpsinc rely on libusb-1.0 to communicate with the hardware. Platform specific instructions for installation can be found on this page.

# Linux

The libusb-1.0 libraries should be installed using your package manager of choice. For example, on Ubuntu:

```bash
$ sudo apt-get install libusb-1.0-0
```

To access a PSI camera with normal user permissions you will need to create a udev rule. In a new file at _/etc/udev/rules.d/40-camera.rules_ enter the following:

```
SUBSYSTEM=="usb", ATTR{idVendor}=="0525", ATTR{idProduct}=="aaca", SYMLINK+="camera%n", MODE="0666", GROUP="plugdev"
```

and make sure your user account is a member of the group _plugdev_.

# Windows

On Windows, the simplest way to install the PSI camera is using [zadig](http://zadig.akeo.ie/).
* Simply download the version of zadig that is appropriate for your platform.
* Ensure the camera is plugged in.
* Run zadig and from the _Options_ menu select _List All Devices_.
* The camera should be called "ASC_L" or "PSILOC" depending upon the model, but even if the name is different it will still have the USB ID `0525 AACA`.
* Choose the appropriate driver from the drop-down (WinUSB is recommended, but if you have trouble communicating with the camera please try libusb-win32).
* Click the install button.


# Example Application

To build and run the example you will need Gtk#. 

## Linux

If you are developing with C# under Linux then you will already have Mono and the Gtk# libraries installed, so the example can be opened and built in MonoDevelop. 

## Windows

Under Windows the simplest solution is to install [Mono for Windows](http://www.go-mono.com/mono-downloads/download.html). This can be safely installed alongside the .NET framework and the GTK# libraries will be available through both Mono and .NET, which means you can then open the solution in Visual Studio or MonoDevelop and build the example.

If you are running 64-bit Windows then be aware that the native Gtk+ libraries are 32-bit only at this time, so you will need to modify the build target platform from _Any CPU_ to _x86_. 