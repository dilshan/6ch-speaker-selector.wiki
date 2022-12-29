The firmware of the 6-channel speaker selector is developed using [SDCC](https://sdcc.sourceforge.net/). To build the firmware, install the SDCC version 4.0.0 or newer version.

After cloning the project repository, issue the following commands to build the *STC15W201* firmware:

```
cd firmware
make
```

If the compilation is successful, the output file (`spk-selector.ihx`) is generated in the same directory.