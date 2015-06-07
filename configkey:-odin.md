Generate a tar.md5 package that you can flash to a Samsung device using [Odin](http://en.wikipedia.org/wiki/Odin_%28firmware_flashing_software%29).

```json
{
    "odin": {
        "__make__": true,
        "checksum": true
    }
}
```

What will eventually go inside the output package depending on what your configuration generates in general (cache, recovery, boot) 