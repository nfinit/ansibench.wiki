This page hosts various results obtained from running the NBench benchmark included in this package.

_Jump to: [Embedded Systems](https://github.com/nfinit/ansibench/wiki/NBench-results#embedded-systems),
          [Mobile Phones](https://github.com/nfinit/ansibench/wiki/NBench-results#mobile-phones),
          [Workstations](https://github.com/nfinit/ansibench/wiki/NBench-results#workstations)_

## Embedded Systems
### HP t5700
Released in early 2003, the t5700 was among HP's first PC-compatible thin clients, featuring Transmeta's Crusoe TM5800 x86-compatible 128-bit VLIW microprocessor with independent 64 KiB instruction and data caches as well as a 512 KiB unified secondary cache. One of the Crusoe's dual on-die memory controllers is directly interfaced to 256 MiB of 266 MT/s DDR memory through a 64-bit wide data bus. All tests are performed under Debian 9.0.3 on a system not specifically configured for benchmarking.

**GCC 6.3.0, `-O2`**

*Overall index*
| Index | Integer | Floating-point | Memory |
|:-----:|:-------:|:--------------:|:------:|
| K6    | 5.679   | 2.966          | 4.171  |
| P90   | 19.939  | 5.348          | *N/A*  |

*Result breakdown*
| Test                     | Iterations/sec | P90 Index | K6 Index |
|:------------------------:|:--------------:|:---------:|:--------:|
| Numeric Sort             | 427.71         | 10.97     | 3.60     |
| String Sort              | 30.613         | 13.68     | 2.12     |
| Bitfield Manipulation    | 1.3471e+08     | 23.11     | 4.83     |
| Floating-Point Emulation | 59.657         | 28.63     | 6.61     |
| Fourier Coefficients     | 3838.8         | 4.37      | 2.45     |
| Assignment Algorithm     | 7.1969         | 27.39     | 7.10     |
| Huffman Compression      | 701.34         | 23.71     | 7.04     |
| IDEA Encryption          | 1550           | 19.45     | 6.21     |
| Neural Net               | 3.3733         | 5.42      | 2.28     |
| LU Decomposition         | 124.82         | 6.47      | 4.67     |

## Mobile Phones
### Palm Pre Plus
Announced at CES 2010 and launched on Verizon Wireless on March 2010, the Pre Plus was an updated version of Palm's innovative Pre smartphone with double the RAM (512 MiB) and storage (16 GiB), as well as a new touch-based gesture area rather than the previous home button. Like the original Pre, the Pre Plus is designed around Texas Instruments' OMAP3430 multimedia processor featuring an ARM Cortex-A8 core clocked at 500 MHz with independent 16 KiB instruction and data caches as well as a unified 256 KiB second-level cache.

The Pre Plus features 512 MiB of 400MT/S LPDDR memory mounted directly on the OMAP3430 package and attached to its on-die memory controller via a 32-bit bus. All tests are performed under WebOS 1.4.5 with WebOS Internals' *UberKernel* allowing for greater range of clock frequency tweaking, but otherwise no benchmarking-specific configuration.

**GCC 4.2.3, `-O2`, Palm default profile (500 MHz underclock)**

*Overall index*
| Index | Integer | Floating-point | Memory |
|:-----:|:-------:|:--------------:|:------:|
| K6    | 2.073   | 0.213          | 1.980  |
| P90   | 8.147   | 0.384          | *N/A*  |

*Result breakdown*
| Test                     | Iterations/sec | P90 Index | K6 Index |
|:------------------------:|:--------------:|:---------:|:--------:|
| Numeric Sort             | 188.8          | 4.84      | 1.59     |
| String Sort              | 22.343         | 9.98      | 1.55     |
| Bitfield Manipulation    | 4.4853e+07     | 7.69      | 1.61     |
| Floating-Point Emulation | 20.686         | 9.93      | 2.29     |
| Fourier Coefficients     | 202.79         | 0.23      | 0.13     |
| Assignment Algorithm     | 3.1689         | 12.06     | 3.13     |
| Huffman Compression      | 441.38         | 6.75      | 2.00     |
| IDEA Encryption          | 285.77         | 7.92      | 2.53     |
| Neural Net               | 0.30925        | 0.50      | 0.21     |
| LU Decomposition         | 9.5599         | 0.50      | 0.36     |

**GCC 4.2.3, `-O2`, 1 GHz overclock**

*Overall index*
| Index | Integer | Floating-point | Memory |
|:-----:|:-------:|:--------------:|:------:|
| K6    | 4.1     | 0.432          | 4.003  |
| P90   | 16.262  | 0.779          | *N/A*  |

*Result breakdown*
| Test                     | Iterations/sec | P90 Index | K6 Index |
|:------------------------:|:--------------:|:---------:|:--------:|
| Numeric Sort             | 378.04         | 9.70      | 3.18     |  
| String Sort              | 45.32          | 20.25     | 3.13     |
| Bitfield Manipulation    | 9.1075e+07     | 15.62     | 3.26     |
| Floating-Point Emulation | 41.397         | 19.86     | 4.58     |
| Fourier Coefficients     | 408.1          | 0.46      | 0.26     |
| Assignment Algorithm     | 6.356          | 24.19     | 6.27     |
| Huffman Compression      | 879.67         | 13.45     | 3.99     |
| IDEA Encryption          | 547.09         | 15.17     | 4.84     |
| Neural Net               | 0.63352        | 1.02      | 0.43     |
| LU Decomposition         | 19.291         | 1.00      | 0.72     |

## Workstations
### HP VISUALIZE C3000 (9000/785/C3000)
A mid-range Unix workstation released in 1999, based on HP's indigenous PA-8500 microprocessor with 1 MiB of on-die data cache, 512 KiB of on-die instruction cache and a clock frequency of 400 MHz. The C3000's microprocessor is interfaced to the "Astro" chipset through a 120 MHz Runway+ bus. The particular system tested had 2,560 megabytes of SDRAM, also running at 120 MHz, and was _not_ specifically configured for benchmarking. All tests are performed under HP-UX 11.11 (11i v1).

**GCC 4.2.3, `-O2`**
*Overall index*
| Index | Integer | Floating-point | Memory |
|:-----:|:-------:|:--------------:|:------:|
| K6    | 1.788   | 4.813          | 2.262  |
| P90   | 7.925   | 8.678          | *N/A*  |

*Result breakdown*
| Test                     | Iterations/sec | P90 Index | K6 Index |
|:------------------------:|:--------------:|:---------:|:--------:|
| Numeric Sort             | 157.22         | 4.03      | 1.32     |
| String Sort              | 33.493         | 14.97     | 2.32     |
| Bitfield Manipulation    | 4.3017e+07     | 7.38      | 1.54     |
| Floating-Point Emulation | 19.142         | 9.19      | 2.12     |
| Fourier Coefficients     | 3943.6         | 4.49      | 2.52     |
| Assignment Algorithm     | 3.2838         | 12.50     | 3.24     |
| Huffman Compression      | 373.65         | 10.36     | 3.31     |
| IDEA Encryption          | 242.46         | 3.71      | 1.10     |
| Neural Net               | 5.9469         | 9.55      | 4.02     |
| LU Decomposition         | 294.48         | 15.26     | 11.02    |
