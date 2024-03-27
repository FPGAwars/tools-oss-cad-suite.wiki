![](https://github.com/FPGAwars/tools-oss-cad-suite/raw/main/wiki/Logos/Apio-tool-oss-cad-suite-github.png)

# Tools-oss-cad-suite

Apio package with selected binaries from the [YosysHQ/oss-cad-suite project](https://github.com/YosysHQ/oss-cad-suite-build)

## Install

* Install [APIO](https://github.com/FPGAwars/apio/wiki/Quick-start)
* Execute the following command:
```
apio install oss-cad-suite
```

![](https://github.com/FPGAwars/Apio-wiki/blob/main/wiki/Apio-packages/apio-install-osscad-suite.png)  

## Usage

The **oss-cad-suite** contains multiple toolchains and utilities, all in the **same package**

### System tools

The **Systems tools** are the commands `lsusb` and `lsftdi`. They were previously located in the apio system package

* For listing the ids of the USB devices:
```
$ apio system --lsusb
04f2:b369 (bus 3, device 3) path: 1.3
8087:07da (bus 3, device 4) path: 1.2
1d6b:0003 (bus 2, device 1)
8087:0024 (bus 4, device 2) path: 1
1d6b:0002 (bus 4, device 1)
8087:0024 (bus 3, device 2) path: 1
1d6b:0002 (bus 3, device 1)
0458:003a (bus 1, device 2) path: 3
1d6b:0002 (bus 1, device 1)
```

* For listing the FTDI devices:

```
$ apio system --lsftdi
Number of FTDI devices found: 1
Checking device: 0
Manufacturer: bqlabs, Description: IceZUM Alhambra - 3 (bqlabs)
```

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)