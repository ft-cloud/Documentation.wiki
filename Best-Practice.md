## When to use Device Config and Device Status Info and Device Online State?

* You should use Device Config when you want to store settings or something which can be changed by the user
* Use the Device Status Info when you want to display a device state like the position, the current device mode or something like this
* The Device Online State can't hold any information except a true or false for the online state

## Using different spaces in your application for devices

When you develop your own FT-Cloud frontend you should implement a different area for Device-Settings and Device-Controll.
The area for Device-Settings are for every Device-Type the same. There you can change the name, settings,...
In the Device-Controll space you can controll the device. For example you have controlls for a game, a map for a position, etc.
Which Device-Controll-Spaces for which Device you implement is up to you, but you should clearly specify it.

## Undocumented API-Request
If you find any undocumented API-Request you should never use them in your app. Usually their are only used for testing purpose and can be removed at any time without any warning