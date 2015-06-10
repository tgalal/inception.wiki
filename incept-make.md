```
$ incept make -h
usage: make [-h] (-v VARIANT | -c CONFIG) [-o OUTPUT] [-k] [--learn-settings]

Make mode cmd

optional arguments:
  -h, --help            show this help message and exit
  -v VARIANT, --variant VARIANT
                        variant config code to use, in the format A.B.C
  -c CONFIG, --config CONFIG
                        Explicit path to config to use instead of passing
                        variant code, requires --output

Optional opts:
  -o OUTPUT, --output OUTPUT
                        Override default output path
  -k, --keep-work       Don't delete work dir when finished
  --learn-settings      Learn settings from a connected device, and use in
                        generated update package
```

This compiles your config and generates output in ~/.inception/out/A/B/C/ by running [Makers](https://github.com/tgalal/inception/wiki/Makers) relevant to your config