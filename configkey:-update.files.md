```json
{
    "update": {
        "files": {
            "add": {
                "fs/data/misc/wifi/wpa_supplicant.conf": {
                    "destination": "/data/misc/wifi/wpa_supplicant.conf",
                    "gid": "1010",
                    "mode": "0660",
                    "uid": "1000"
                }
            }
        }
    }
}
```

You can add any files to your update package and specify where it goes on the device. For each item under **update.files.add**, key is a relative path on your machine. Absolute paths are resolved with the config's "fs" directory as their root, and not the root of the machine's filesystem. If absolute path is used, inception will automatically infer the destination path. For example, a simpler version of the above config which achieves the same result:

```json
{
    "update": {
        "files": {
            "add": {
                "/data/misc/wifi/wpa_supplicant.conf": {
                    "gid": "1010",
                    "mode": "0660",
                    "uid": "1000"
                }
            }
        }
    }
}
```

- update
  - files
    - add
      - localFilePath
        - uid:
        - gid:
        - mode:
        - mode_dirs