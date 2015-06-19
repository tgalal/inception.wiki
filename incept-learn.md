```
$ incept learn
usage: learn [-h] -v VARIANT

Analyzes settings from a connected device via USB, and outputs only the diff
data that you'd need to update the specified variant's config file to match
the connected one's

optional arguments:
  -h, --help            show this help message and exit

Required args:
  -v VARIANT, --variant VARIANT
                        variant config code to use, in the format A.B.C
```

Inception can then try to learn how the device is configured. Using this command, it connects to your device and compares your config to the device's settings, and generates what you need to add to your config to make it match that device.

The connected device has to be a rooted device, or running in recovery mode on a custom recovery for this to work.