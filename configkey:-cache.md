```json
{
    "cache": {
        "restore_stock_recovery": true,
        "sparsed": true,
        "size": 209715200,
        "out": "cache.img"
    }
}
```

Inception uses this config to generate a cache.img file that contains the OTA update package, and instructions for android to install the update once it boots into recovery mode [[see prerequisites for installing update pkg](https://github.com/tgalal/inception/wiki/Prerequisites#for-installing-the-update-package)]. To be able to generate the cache partition though, inception needs to know the path to **make_ext4s** binary by setting "common.tools.make_ext4fs.bin" to path of the binary.

- **update**
  - **cache**
    - **restore_stock_recovery**[bool/optional] Restore stock recovery after installing the update, requires setting "recovery.stock"
    - **sparsed**[bool/required] Whether the generated ext4s img should be sparsed or not. The value here depends on how you are going to write the img to your device. Usually true for samsung device that are to be flashed in download mode. Default value is **false** for non samsung devices
    - **size**[int/required] Size in bytes of the cache partition on target device
    