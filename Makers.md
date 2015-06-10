When you run [incept make](https://github.com/tgalal/inception/wiki/incept-make), inception executes a number of Makers depending on your configuration. Each Maker is responsible for producing a specific output. The following Makers are included:

- BootImageMaker
- RecoveryImageMaker
- UpdateMaker
  - FsSubmaker
  - WifiSubmaker
  - AdbKeysSubmaker
  - AppsSubmaker
  - SettingsSubmaker
  - DatabasesSubmaker
  - PropertySubmaker
  - SuperSuSubmaker
  - BusyBoxSubmaker
  - UpdateScriptSubmaker
  - UpdateZipSubmaker
- CacheImageMaker
- OdinMaker