If there isn't a base config yet for a device that you have, you can create a base config yourself in simple steps

# 1- Find a custom recovery

A custom recovery is necessary for [installing the OTA update package](https://github.com/tgalal/inception/wiki/Prerequisites#for-installing-the-update-package) inception generates for a device. Therefore it is preferred that your new config should ship with it already. A quick googling for  "twrp your_device_model" or "cwm your_device_model" or "philz your_device_model" will return promising results most of the time.

# 2- Bootstrap your new config as a variant

If there is already a base config for the device's model, for example samsung.common, use this as a base for the new variant, otherwise use inception.device

## With custom recovery installed

If you have access to a physical device with a custom recovery installed, you can tell inception to automatically fetch all necessary configuration options from the device. Connect the device via USB in recovery mode and running the following:

> incept bootstrap --base inception.device --variant mydevice --learn-settings --learn-props --learn-imgs --learn-partitions

If all went fine, then you are basically done and can skip directly to [step 5](https://github.com/tgalal/inception/wiki/Supporting-a-new-device#5--test)

## Without physical device/ without custom recovery

> incept bootstrap --base inception.device --variant mydevice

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
If you are able to find the stock recovery img somewhere, it would be also a nice addition to your config, allows you/others create an [autoroot package](https://github.com/tgalal/inception/wiki/incept-autoroot) for example.

```json
{
    "recovery": {
        "img": "imgs/custom_recovery.img",
        "stock": "imgs/stock_recovery.img"
    }
}
```

# 5- Test

> incept make --variant inception.device.mydevice

