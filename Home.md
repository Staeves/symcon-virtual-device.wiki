# Introduction
The automation software IP-Symcon provides the possibility to control different devices from various manufacturers. It also unifies how developers can interact with their devices to a certain extent. However especially between devices that use different standards, the way they are controlled can vary greatly. For example to turn a HomeMattic light on, one might have to use the function `HM_WriteValueBoolean` whereas a KNX device might need a call to the `EIB_Switch` function. This Module solves this problem, by adding an abstraction over Homematic and KNX devices in IPSymcon, that unifies how they can be controlled.

Another downside to how IP-Symcon handles differnt devices, is that the user has little control over how physical devices are mapped to IP-Symcon instances. E.g. Each channel of a HomeMattic device results in one instance being created. This might be confusing to the end user, if the functionality is split up between different channels, such as with a dimmable light, where one channel is used to turn it on, and another to set the brightness. This module solves the problem, by allowing a flexible mapping between IP-Symcon instances, that represent physical devices and virtual devices.

IP-Symcon instances only provide the functionality, that the physical device provides. Therefore, the user has to have knowledge about a devices capabilities. This can lead to confusion, as for example some lights provide the option to turn off after a certain time period, whereas others don't. To solve this problem, this module follows the inverse approach, defining certain device types, and providing fitting functionality, regardless of the physical devices capabilities. 

In summary this module:
- Unifies the interaction with devices from different manufacturers
- Allows for device definitions the way a user thinks of them
- Allows to switch devices into more complex states, than the physical device is capable of.

This module achieves all that by introducing a new type of instance; a *virtual device*. Once configured, the user only has to interact with the virtual device, which provides a universal set of functionality, regardless of the hardware used.

# Instances
This module adds 3 different instances with the Vendor *VirtDevice*
| Device | Description |
|-----|-----|
| Virtual Device | The instance used for each virtual device |
| Virtual Device Settings | A configuration instance that can be used to define common settings for all virtual devices |
| Termite Master | An more abstract virtual device, that decides, whether the windows should be opened for ventilation |
