## Some useful dev tips:

### Linux

Run debug mode
* `yarn gulp clean-debug ; yarn gulp debug ;`
* right-click the UI and select "Inspect" (Ctrl-Shift-I)

Delete yarn cache
* `yarn cache clean`

Delete and reinstall node_modules
* `rm -r node_modules ; yarn install`

Delete personal EmuConfigurator settings
 * `rm -r ~/.config/emuflight-configurator/`

Delete local presets cache
* `rm /tmp/user/$(id -u $(whoami))/presets-*.json`