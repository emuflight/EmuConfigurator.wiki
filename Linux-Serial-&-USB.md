## Linux Serial/USB device access
### Debian/Ubuntu:

Edit/create `udev` rules (use vi, nano, or any text editor).  *Note: If you already have a `45-stdfu-permissions.rules` file, edit that one instead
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

Often, ModemManger is installed by default, but we rarely use phone-line dial-up modems any more, so fix some issues by removing it:
```
sudo systemctl stop ModemManager.service
sudo apt remove modemmanager
```

Required: After all of the above, you **_must_** logout/login to update user access rights.  Afterward, you may run EmuConfigurator which should properly connect to flight controllers.

### RHEL/Fedora:
May have to use `GROUP="plugdev"`, rather than `GROUP="users"` but you must add yourself to plugdev group with `sudo usermod -a -G plugdev $USER` and also logout/login to update access rights.

### Arch:
Similar to all of the above, except `GROUP`/`MODE` can be replaced with `TAG`:
```
# ALL STMicroelectronics devices & DFU
SUBSYSTEM=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="****",  TAG+="uaccess"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="****",  TAG+="uaccess"
```
