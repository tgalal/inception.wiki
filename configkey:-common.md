```json
{
    "common": {
        "tools": {
            "java": {
                 "bin": "/usr/bin/java"
             },
            "signapk": {
                "bin": "bin/signapk.jar",
                "keys": {
                    "test": {
                        "private": "keys/testkey.pk8",
                        "public": "keys/testkey.x509.pem"
                    }
                }
            }
        }
    }
}

```
# common
"common" property is where you define general configuration data that should be shared across all makers.

## tools
Configuration for shared tools that are used across all of inception. It should contain key-value data where key is the tool name, and data is an object holding its properties. All binaries used by inception have their paths defined here, with the tool.bin point to the binary path as in the example above

