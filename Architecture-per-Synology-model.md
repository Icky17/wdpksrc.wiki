
# List of wdpksrc architecture per WDMyCloud NAS model

_Not complete, please feel free to add._

An overview of which exact CPU is used per model can be found on the CLI / Terminal. Enter your NAS per SSH and type the command `cat /proc/cpuinfo` to find out which model your NAS has.

### Models that have **(x64)** listed can use the general `x64` testing packages and the models `armv5` should use the normal `arm`, if armv7 doesn't work.

----------

### WD MyCloud EX2 Ultra
* **Marvell ARMADA 385 Dual-Core @ 1.3GHz**
    * armv7

### WD MyCloud EX2100
* **Marvell ARMADA 385 Dual-Core @ 1.3GHz**
    * armv7

### WD MyCloud EX2
* **Marvell ARMADA 370 (MV6710) Single Core ARMv7 @ (1.2 GHz)**
    * armv7

### WD MyCloud EX4100
* **Marvell ARMADA 388 Dual-Core-Prozessor @ (1,6-GHz)**
    * armv7

### WD MyCloud EX4
* **Marvell Kirkwood 88F6282A1 Single-Core @ (2.0 GHz)**
    * armv5hf

### WD MyCloud Mirror Gen2
* **Marvell ARMADA 385 Dual-Core @ 1.3GHz**
    * armv7

### WD MyCloud Mirror
* **Marvell ARMADA 370 SoC with a single-core @ (1.2 GHz)**
    * armv7

### WD MyCloud
* **Marvell Armada A375 Dual-Core @ (1Ghz)**
    * armv7

### WD MyCloud PR2100 
* **Intel Pentium N3710 (4x 1.6GHz)**
    * x86-64

### WD MyCloud PR4100 
* **Intel Pentium N3710 (4x 1.6GHz)**
    * x86-64

### WD MyCloud DL2100
* **Intel Atom C2350 Dual-Core-Prozessor @ (1,7 Ghz)**
    * x86-64

### WD MyCloud DL4100
* **Intel Atom C2350 Dual-Core-Prozessor @ (1,7 Ghz)**
    * x86-64