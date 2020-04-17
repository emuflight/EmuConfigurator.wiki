Visit the the [EmuFlight Wiki](https://github.com/emuflight/EmuFlight/wiki) for the flight-firmware help and how-to.

Is OSX blocking your EmuConfigurator?  Run this command against your file:  
 `xattr -d com.apple.quarantine emuflight-configurator*.dmg`

Is Windows installation very slow?  Uninstall EmuConfigurator entirely, then delete the `C:\Program Files\Emuflight\` folder. Afterward, installation should be normal.  Due to this inherited bug: [betaflight/betaflight-configurator#1834](https://github.com/betaflight/betaflight-configurator/issues/1834), always use the install/uninstall/upgrade process.  