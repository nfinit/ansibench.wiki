This page stores various results obtained from running the Dhrystone benchmark included in this package. **Bold** text indicates the best result from a given compiler.

_Jump to: [Embedded Systems](https://github.com/nfinit/ansibench/wiki/Dhrystone-results#embedded-systems),
[Workstations](https://github.com/nfinit/ansibench/wiki/Dhrystone-results#workstations)_

## Embedded Systems
### HP t5325
The t5325 is a miniscule low-power thin client unveiled by HP in late 2009, designed around a Marvell Kirkwood 88F6281 system-on-a-chip implementing a Marvell designed ARMv5TE-compliant "Sheeva" processor core clocked at 1.2 GHz with independent 16 KiB instruction and data caches and a 256 KiB unified secondary cache. All tests are performed under the HP "ThinPro" operating system, a lightly customized variant of Debian Lenny, on a system not specifically configured for benchmarking.

#### GCC 4.2.4: 10,000,000 loops, without register variables
| Options           | Dhrystones/second | VAX MIPS    |
|:-----------------:|:-----------------:|:-----------:|
| none              | 714,285.7         | 406.5       |
| `-O1`             | 1,428,571.4       | 813.1       |
| `-O2`             | 1,428,571.4       | 813.1       |
| `-O3`             | ***1,666,666.7*** | ***948.6*** |
| `-O3 -ffast-math` | ***1,666,666.7*** | ***948.6*** |

#### GCC 4.2.4: 10,000,000 loops, with register variables
| Options           | Dhrystones/second | VAX MIPS    |
|:-----------------:|:-----------------:|:-----------:|
| none              | 769,230.8         | 437.8       |
| `-O1`             | 1,250,000         | 711.4       |
| `-O2`             | 1,250,000         | 711.4       |
| `-O3`             | ***1,428,571.4*** | ***813.1*** |
| `-O3 -ffast-math` | ***1,428,571.4*** | ***813.1*** |

## Workstations
### HP VISUALIZE C3000 (9000/785/C3000)
A mid-range Unix workstation released in 1999, based on HP's indigenous PA-8500 microprocessor with 1 MiB of on-die data cache, 512 KiB of on-die instruction cache and a clock frequency of 400 MHz. All tests are performed under HP-UX 11.11 (11i v1) on a system not specifically configured for benchmarking, using `time()` for timing and with an `HZ` value of 100.

The differences in performance between Dhrystone run with and without register variables is minimal, likely due to the PA-8500's large number of general-purpose registers (32 general-purpose and 32 floating-point) and fast, spacious on-die caches.

#### HP C B.11.11.16: 50,000,000 loops, without register variables
| Options | Dhrystones/second | VAX MIPS    |
|:-------:|:-----------------:|:-----------:|
| none    | 442,477.9         | 251.8       |
| `+O1`   | 666,666.7         | 379.4       |
| `+O2`   | 1,000,000         | 569.2       |
| `+O3`   | 1,282,051.3       | 729.7       |
| `+O4`   | ***1,851,851.9*** | ***1,054*** |
| `-fast` | 1,470,588.2       | 837         |

#### HP C B.11.11.16: 50,000,000 loops, with register variables
| Options | Dhrystones/second | VAX MIPS      |
|:-------:|:-----------------:|:-------------:|
| none    | 495,049.5         | 281.8         |
| `+O1`   | 657,894.7         | 374.4         |
| `+O2`   | 1,000,000         | 569.2         |
| `+O3`   | 1,282,051.3       | 729.7         |
| `+O4`   | ***1,785,714.3*** | ***1,016.3*** |
| `-fast` | 1,470,588.2       | 837           |

_Note: HP C `+O2` is roughly equivalent to GCC `-O1`_

#### GCC 4.2.3: 50,000,000 loops, without register variables
| Options           | Dhrystones/second | VAX MIPS    |
|:-----------------:|:-----------------:|:-----------:|
| none              | 431,034.5         | 245.3       |
| `-O1`             | 806,451.6         | 459         |
| `-O2`             | 833,333.3         | 474.3       |
| `-O3`             | ***1,136,363.6*** | ***646.8*** |
| `-O3 -ffast-math` | ***1,136,363.6*** | ***646.8*** |

#### GCC 4.2.3: 50,000,000 loops, with register variables
| Options           | Dhrystones/second | VAX MIPS    |
|:-----------------:|:-----------------:|:-----------:|
| none              | 438,596.5         | 249.6       |
| `-O1`             | 781,250.0         | 444.6       |
| `-O2`             | 806,451.6         | 459         |
| `-O3`             | ***1,162,790.7*** | ***661.8*** |
| `-O3 -ffast-math` | ***1,162,790.7*** | ***661.8*** |

_Note: `-Ofast` is only available in GCC >=4.7_