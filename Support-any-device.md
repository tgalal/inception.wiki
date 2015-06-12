If there isn't a base config yet for a device that you have, you can create a base config yourself in simple steps

# 1- Find a custom recovery

A custom recovery is necessary for [installing the OTA update package](https://github.com/tgalal/inception/wiki/Prerequisites#for-installing-the-update-package) inception generates for a device. Therefore it is preferred that your new config should ship with it already. A quick googling for  "twrp your_device_model" or "cwm your_device_model" or "philz your_device_model" will return promising results most of the time.

# 2- Bootstrap your new config as a variant

If there is already a base config for the device's model, for example samsung.common, use this as a base for the new variant, otherwise use inception.device

## With custom recovery installed

If you have access to a physical device with a custom recovery installed, you can tell inception to automatically fetch all necessary configuration options from the device. Connect the device via USB in recovery mode and running the following:

```
incept bootstrap --base inception.device --variant mydevice --learn-settings --learn-props --learn-imgs --learn-partitions
```

If all went fine, then you are basically done and can skip directly to [step 5](https://github.com/tgalal/inception/wiki/Support-a-new-device#5--test)

## Without physical device/ without custom recovery

```
incept bootstrap --base inception.device --variant mydevice
```

# 3- Find some device info

Inception needs to learn some information about the target device to be able to generate compatible output.

- [See prerequisites for generating an Update Package](https://github.com/tgalal/inception/wiki/Prerequisites#for-generating-an-update-package)
- [See prerequisites for generating a Cache image](https://github.com/tgalal/inception/wiki/Prerequisites#for-generating-cache-img)

# 4- Configuring the custom recovery

Create a new directory called imgs beside your bootstrapped mydevice.json file, and save the custom_recovery.img file inside. Update mydevice.json with this:
```json
{
    "recovery": {
        "img": "imgs/custom_recovery.img"
    }
}
```
If you are able to find the stock recovery img somewhere, it would be also a nice addition to your config, allows you/others create an [autoroot package](https://github.com/tgalal/inception/wiki/incept-autoroot), or to just have the option to [restore stock recovery](https://github.com/tgalal/inception/wiki/configkey:-recovery#stock-recovery) after installation. For example.

```json
{
    "recovery": {
        "img": "imgs/custom_recovery.img",
        "stock": "imgs/stock_recovery.img"
    }
}
```

# 5- Test

## Make

Make the new config an make sure all looks good

```
incept make --variant inception.device.mydevice
```

## Bootstrap variants out of it

```
incept bootstrap --base inception.device.mydevice --variant homeconfig
inception make --variant inception.device.homeconfig
```

# 6- Convert to a base config

Converting a variant config to a base config is done by simply moving the config directory to the base directory, by default at "~/.inception/base", under exactly 1 parent.

For example the above config dir should move from

> ~/.inception/variants/inception/device/mydevice

to

> ~/.inception/base/someparent/mydevice

and then you bootstrap new variants out of it via

```
incept bootstrap --base someparent.mydevice --variant new_variant
```

