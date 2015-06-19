```json
{
    "recovery": {
        "img": "img/recovery.img",
        "stock": "img/stock_recovery.img"
    }
}
```
Usually a "recovery.img" property that has a value set as filepath, is found in base configs. When you bootstrap a variant out of this base, and recovery.\_\_make\_\_ = true in the config tree, the img will then be unpacked and placed inside the variants dir. The variant's config will also have recovery.img expanded and looks something like this:

```json
{
    "recovery": {
        "img": {
            "ramdisk": "img/recovery/ramdisk", 
            "kernel": "img/recovery/recovery.img-zImage", 
            "second_size": 0, 
            "dt_size": 534528, 
            "pagesize": 2048, 
            "tags_offset": "0x00000100", 
            "second_offset": "0x00f00000", 
            "cmdline": null, 
            "base": "0x10000000", 
            "dt": "img/recovery/recovery.img-dt", 
            "ramdisk_offset": "0x01000000"
        },
        "stock": "img/stock_recovery.img"
    }
}
```

This allows you to customize the kernel and ramdisk directly inside the variant's file system. And then when you compile your variant (using make), it repacks the img again, including all your changes.

## Stock Recovery

If you'd like to restore a stock recovery after installing your update on a device:

- Set "recovery.stock" to point to the device's stock recovery img if not set already.
- Set "update.restore_stock_recovery:true" 

