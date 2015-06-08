If there isn't a base config yet for a device that you have, you can create a base config yourself in simple steps

# 1- Bootstrap it as a variant

If there is already a base config for the device's model, for example samsung.common, use this as a base for the new variant, otherwise use inception.device

> incept bootstrap -b inception.device -v mydevice

# 2- Find a custom recovery.

A custom recovery is necessary for [installing the OTA update package](https://github.com/tgalal/inception/wiki/Prerequisites#for-installing-the-update-package) inception generates for a device. Therefore it is preferred that your new config should ship with it already. A quick googling for  "twrp device_model" or "cwm device_model" or "philz device_model" will return promising results most of the time.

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

# 3- Find some device info

## Using incept learn

## Manually