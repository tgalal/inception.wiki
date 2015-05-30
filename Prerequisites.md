# Prerequisites

Inception automates all the manual work that you'd do on a device to set it up, however, you still need to do some homework first. Inception needs to know some information about the target device in order to achieve the best results (and correct ones). You can find most of this information online, or even easier if you have already a rooted version of the device, or at least one that has a custom recovery (cwm/twrp.. etc).

## Prerequisites for the generating an update Package

### update.settings

If you are generating key-val settings databases, for each database you must find:

- Database schema
- Database version

from the target device. For example the following database, which is the main device settings database:

```json
{
    "update": {
        "settings": {
            "com.android.providers.settings": {
                "path": "/data/data/com.android.providers.settings/databases/settings.db",
                "schema": null,
                "version": "98"
            }
        }
    }
}
```
You must fill the schema and version with the correct data. To do so, connect your (rooted/ in custom recovery mode) device and:
```
adb shell mount /data
adb pull /data/data/com.android.providers.settings/databases/settings.db
sqlite3 settings.db .schema
sqlite3 settings.db "pragma user_version"
```