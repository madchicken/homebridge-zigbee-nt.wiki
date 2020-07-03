# How to support new devices

This plugin is based on [Herdsman](https://github.com/Koenkk/zigbee-herdsman) and [Herdsman Converters](https://github.com/Koenkk/zigbee-herdsman-converters) libraries. It uses the former to access the ZigBee protocol and the latter to talk with different devices.

## Defining a new device
If you can find your device model in the Herdsman device list, then you can map it here in this plugin. Another good place to look for your device is on the [ZigBee2MQTT](https://www.zigbee2mqtt.io/information/supported_devices.html) project page.
Once you identified your model, you need to add a new class for it. The class will be created by the platform once it will recognise the device.
The class represent an HomeKit device for Homebridge and must extend the base class [ZigBeeAccessory](https://github.com/madchicken/homebridge-zigbee-nt/blob/master/src/accessories/zig-bee-accessory.ts). The class is `abstract` and you need to implement the method

`public abstract getAvailableServices(): Service[];`

where you have to return an array of services exposed by your device. You can use pre-defined builders to build some very simple service if you want. See an already implemented device as example.
The final step is the registration of your device: in the `index.ts` file you need to register all the models you want to map on your new HomeKit accessory. For example:

`registerAccessoryClass('Philips', ['LWA001', 'LWA002', 'LWB006', 'LWB014'], PhilipsHueWhite);`

maps models 'LWA001', 'LWA002', 'LWB006', 'LWB014' to the same accessory `PhilipsHueWhite`.
Note that, since the plugin uses herdsman under the hood, a new HomeKit accessory can map multiple ZigBee devices (in many cases, the code will  be the same since the real difference is implemented inside the communication layer, i.e. the converters)
