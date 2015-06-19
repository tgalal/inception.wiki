## How to add a new device

See [Support any device](https://github.com/tgalal/inception/wiki/Support-any-device)

## How to set device's the timezone

Timezone is stored in "/data/property/persist.sys.timezone", therefore to generate this file add the following to your configuration.
```json
{
    "update": {
        "property": {
            "sys": {
                "timezone": "Europe/Berlin"
            }
        }
    }
}
```

See [list of possible timezone values](https://www.vmware.com/support/developer/vc-sdk/visdk400pubs/ReferenceGuide/timezone.html).


## How to sign the update package

To sign an update package you first need to define your signing keys, and then reference them in "update". For example, this defines signing keys named release, and then tell "update" to use those keys:

```json
{
    "__config__": {
        "host": {
            "keys": {
                "release": {
                    "private": "keys/release.pk8",
                    "public": "keys/release.x509.pem"
                }
            }
        }
    },
    "update": {
        "keys": "release"
    }
}
```

## How to restore stock recovery

```json
{
    "recovery": {
        "stock": "imgs/stock_recovery.img"
    },
    "update": {
        "restore_stock_recovery": true
    }
}
```

## How to enable/disable USB debugging

```json
{
    "update": {
        "property": {
            "sys": {
                "usb": {
                    "config": "mtp,adb"
                }
            }
        }
    }
}
```