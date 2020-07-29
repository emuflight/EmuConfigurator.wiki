## Linux Serial/USB device access
Edit/create `udev` rules: (use vi, nano, or any text editor)
```
sudo nano /etc/udev/rules.d/50-myusb.rules
```
Copy/paste this content and save it:  (See STM list here: https://devicehunt.com/view/type/usb/vendor/0483)
```
# ALL STMicroelectronics devices & DFU
SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="****", GROUP="users", MODE="0664"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="****", GROUP="users", MODE="0664"
```

Then reload the rules:
```
sudo udevadm control --reload
```
Add yourself to the dialout group for tty/serial permissions: (Fixes `Failed to open serial port: FILE_ERROR_ACCESS_DENIED`)

```
sudo usermod -a -G dialout $USER
```
You **_must_** now logout/login to update user access rights.  Afterward, you may run EmuConfigurator which should properly connect to flight controllers.