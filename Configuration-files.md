An inception config is a JSON file that has the following keys

- [common](https://github.com/tgalal/inception/wiki/configkey:-common)
- [boot](https://github.com/tgalal/inception/wiki/configkey:-boot)
- [recovery](https://github.com/tgalal/inception/wiki/configkey:-recovery)
- [cache](https://github.com/tgalal/inception/wiki/configkey:-cache)
- [update](https://github.com/tgalal/inception/wiki/configkey:-update)
  - [apps](https://github.com/tgalal/inception/wiki/configkey:-update.apps)
  - [files](https://github.com/tgalal/inception/wiki/configkey:-update.files)
  - [network](https://github.com/tgalal/inception/wiki/configkey:-update.network)
  - [property](https://github.com/tgalal/inception/wiki/configkey:-update.property)
  - [script](https://github.com/tgalal/inception/wiki/configkey:-update.script)
  - [settings](https://github.com/tgalal/inception/wiki/configkey:-update.settings)
  - [root_method](https://github.com/tgalal/inception/wiki/Rooting-devices)
- [odin](https://github.com/tgalal/inception/wiki/configkey:-odin)

# Makeables

Except for "common" and "device" keys, each outermost key (boot, recovery, cache, update, odin) has a dedicated "[maker](https://github.com/tgalal/inception/wiki/Makers)" that generates an output out of this key's data and are called "Makeables"

# Special property names

## \_\_extends\_\_

A configuration can extend another one by setting value of "__extend__" to code name of its parent. When a config B extends config A, it inherits **and extends** all its properties by default. That is, a child's arrays will be **merged** with its parent's array, and its objects (key-val pairs) are merged with its parents: 

config_a.json:
```json
{
    "device": {
        "name": "This is config A name",
        "type": "This is config A type",
        "vals": ["config_a_val1", "config_a_val2"]
    }
}
```

config.b
```json
{
    "__extends__": "config_a",
    "device": {
        "name": "This is config B name",
        "vals": ["config_b_val1", "config_b_val2"]
    }
}
```
```
> configB.get("device.vals")
["config_a_val1", "config_a_val2", "config_b_val1", "config_b_val2"]

> configB.get("device.name")
This is config B name

> configB.get("device.type")
This is config A type
```

## \_\_override\_\_

- To prevent merging of an object with its parent, set the property "__override__": true
- To prevent merging of an array with its parent, add the string "__override__" to the array. 

## \_\_make\_\_

Boolean property can be set for each Makeable to tell inception whether it should make  it or not.
It can be also set for each submakeable under "update".

## \_\_depend\_\_

- An object can depend on existence of another property, and this other property's "\_\_make\_\_" value. 