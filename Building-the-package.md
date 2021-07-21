[![](https://github.com/FPGAwars/tools-oss-cad-suite/raw/main/wiki/Logos/apio-tool-oss-cad-suite.svg)](https://github.com/FPGAwars/tools-oss-cad-suite/wiki)

## Manual Building

For building the packages ejecute the `build.sh` script passing the **target arquitecture** as a parameters

* **Target architectures**:

| Architecture  | Description |
|-------------- |-------------|
| linux_x86_64  | Linux 64 bits |
| windows_amd64 | Windows 64 bits |
| darwin        | Mac 64 bits |

Final packages will be deployed in the **\_packages** directory.

* **Example**: Building the package for Linux 64-bits:

```
./build.sh linux_x86_64
```

This is the generated package:

```
packages/tools-oss-cad-suite-linux_x86_64-0.0.3.tar.gz
```

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)