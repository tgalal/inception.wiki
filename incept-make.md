```
$ incept make -h

usage: make [-h] -v VARIANT [--learn-settings]

Make mode cmd

optional arguments:
  -h, --help            show this help message and exit
  -v VARIANT, --variant VARIANT
                        variant config code to use, in the format A.B.C

Optional opts:
  --learn-settings      Learn settings from a connected device, and use in
                        generated update package
```

This compiles your config and generates output in ~/.inception/out/A/B/C/