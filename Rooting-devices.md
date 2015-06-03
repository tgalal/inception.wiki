To indicate in your config that you want your device rooted, you have to set the following property:
```json
{
    "update": {
        "root_method": "supersu"
    }
}
```

where root methods are found under common.root.methods, at the moment supersu is only supported and has the following propertes:

```json
{
    "common": {
        "root" : {
            "methods": {
                 "supersu": {
                      "path": "path/to/supersu.zip",
                      "include_archs": [],
                      "include_apk": true
                  }
             }
    }
}
```

To generate an autoroot package without an explicit configuration, see [incept autoroot](https://github.com/tgalal/inception/wiki/incept-autoroot)