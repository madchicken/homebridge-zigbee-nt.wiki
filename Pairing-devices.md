# Pairing devices
Pairing devices is sometimes tricky, since you need to reset the device to factory defaults and every manufacturer has different ways to achieve it.
Once you reset the device, you should be able to pair it.

## Permit join
The pairing is disabled by default, you need to enable it by turning on the virtual HomeKit switch that this plugin automatically creates for you in the Home app. Once you tap the button if the ZigBee dongle finds some compatible device in its range, it will automatically mount it as a new HomeKit device. See the list of supported devices [here](https://github.com/madchicken/homebridge-zigbee-nt/wiki/Supported-devices)

## Touchlink support
Touchlink is a feature of Zigbee which allows devices physically close to each other to communicate with each other without being in the same network.

_Note that not all Zigbee devices support Touchlink, but most bulbs of common brands like Philips and IKEA support this._

This plugin supports Touchlink by creating a virtual HAP switch in the Home app. Once you turn on the switch it starts the Touchlink process, by scanning all channels to find compatible devices: this can take up to 1 minute and during this scan your network cannot be used. After some time the device will identify itself (e.g. a bulb will start blinking).
This is especially handy for e.g. Philips Hue bulbs as they cannot be factory resetted by turning them on/off 5 times.
