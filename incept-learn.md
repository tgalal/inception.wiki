```
$ incept learn
usage: learn [-h] -v VARIANT

Learn mode cmd

optional arguments:
  -h, --help            show this help message and exit

Required args:
  -v VARIANT, --variant VARIANT
```

Inception can then try to learn how the device is configured. Using this command, it connects to your device and compares your config to the device's settings, and generates what you need to add to your config to make it match that device. At the moment it supports doing this for [update.settings](https://github.com/tgalal/inception/wiki/configkey:-update.settings), and [update.property](https://github.com/tgalal/inception/wiki/configkey:-update.property).

For now this works only if you connect a device in recovery mode, and it has to be a custom recovery (cwm/twrp/philz..etc)