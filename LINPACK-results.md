This page stores various results obtained from running the LINPACK benchmark included in this package. **Bold** text indicates the highest result for a given precision.

## Desktops/Personal Computers
### Lenovo 3000 J115 (7387-26U)
Released in late 2006 as one of Lenovo's first entries into the United States market under their own name; a fairly average entry-level PC built around AMD's dual-core Athlon 64 X2 microprocessor with 64+64 KiB shared instruction and data caches, 512 KiB per-core second level cache and a 2 GHz clock frequency (model 3800+). The 3000 J115 employs NVIDIA's nForce 410 chipset, which connects to the system processor through a 1 GHz HyperTransport bus. This system is configured with 1 GiB of DDR2 SDRAM clocked at 266 MHz (for 533 MT/s data rate) and directly interfaced to the Athlon 64 X2's on-die memory controller. All tests are performed under CentOS 7.5.1804 on a system not specifically configured for benchmarking.

**All results reflect single-threaded execution. This version of LINPACK does not take any advantage of multi-core processors.**

#### GCC 4.8.5: 100 x 100 matrices

| Options  | Single-precision | Double-precision |
|:--------:|:----------------:|:----------------:|
| none     | 155.954 MFLOPS   | 164.460 MFLOPS   |
| `-O1`    | 804.030 MFLOPS   | 952.140 MFLOPS   |
| `-O2`    | 1.049 GFLOPS     | **1.005 GFLOPS** |
| `-O3`    | 1.234 GFLOPS     | **1.005 GFLOPS** |
| `-Ofast` | **1.304 GFLOPS** | **1.005 GFLOPS** |

#### GCC 4.8.5: 1000 x 1000 matrices

| Options  | Single-precision   | Double-precision   |
|:--------:|:------------------:|:------------------:|
| none     | 169.574 MFLOPS     | 159.683 MFLOPS     |
| `-O1`    | 588.304 MFLOPS     | 368.498 MFLOPS     |
| `-O2`    | 644.872 MFLOPS     | **374.674 MFLOPS** |
| `-O3`    | 715.378 MFLOPS     | 352.982 MFLOPS     |
| `-Ofast` | **717.291 MFLOPS** | 349.305 MFLOPS     |

## Workstations
### HP VISUALIZE C3000 (9000/785/C3000)
A mid-range Unix workstation with a five-figure price tag released in 1999, based on HP's indigenous PA-8500 microprocessor with 1 MiB of on-die data cache, 512 KiB of on-die instruction cache and a clock frequency of 400 MHz. The C3000's microprocessor is interfaced to the "Astro" chipset through a 120 MHz Runway+ bus. The particular system tested had 2,560 megabytes of SDRAM, also running at 120 MHz, and was _not_ specifically configured for benchmarking. All tests are performed under HP-UX 11.11 (11i v1).

#### GCC 4.2.3: 100 x 100 matrices

| Options | Single-precision   | Double-precision   |
|:-------:|:------------------:|:------------------:|
| none    | 30.977 MFLOPS      | 31.991 MFLOPS      |
| `-O1`   | 183.197 MFLOPS     | 190.428 MFLOPS     |
| `-O2`   | 211.587 MFLOPS     | 215.045 MFLOPS     |
| `-O3`   | **223.342 MFLOPS** | **228.996 MFLOPS** |
 
#### GCC 4.2.3: 1000 x 1000 matrices

| Options | Single-precision   | Double-precision   |
|:-------:|:------------------:|:------------------:|
| none    | 39.779 MFLOPS      | 34.786 MFLOPS      |
| `-O1`   | 247.936 MFLOPS     | 115.235 MFLOPS     |
| `-O2`   | **294.152 MFLOPS** | **127.990 MFLOPS** |
| `-O3`   | **294.152 MFLOPS** | 127.261 MFLOPS     |

_Note: `-Ofast` is only available in GCC >=4.7_

#### HP C B.11.11.16: 100 x 100 matrices

| Options | Single-precision   | Double-precision     |
|:-------:|:------------------:|:--------------------:|
| none    | 26.526 MFLOPS      | 31.407 MFLOPS        |
| `+O1`   | 31.850 MFLOPS      | 38.989 MFLOPS        |
| `+O2`   | 143.009 MFLOPS     | 143.009 MFLOPS       |
| `+O3`   | 159.389 MFLOPS     | 155.954 MFLOPS       |
| `+O4`   | 144.725 MFLOPS     | 148.284 MFLOPS       |
| `-fast` | **291.785 MFLOPS** | **235.709 MFLOPS**   |

#### HP C B.11.11.16: 1000 x 1000 matrices

| Options | Single-precision   | Double-precision     |
|:-------:|:------------------:|:--------------------:|
| none    | 39.731 MFLOPS      | 40.256 MFLOPS        |
| `+O1`   | 40.844 MFLOPS      | 47.363 MFLOPS        |
| `+O2`   | 349.761 MFLOPS     | 147.037 MFLOPS       |
| `+O3`   | 364.493 MFLOPS     | 148.542 MFLOPS       |
| `+O4`   | 357.689 MFLOPS     | 148.707 MFLOPS       |
| `-fast` | **396.844 MFLOPS** | **150.542 MFLOPS**   |

_Note: HP C `+O2` is roughly equivalent to GCC `-O1`_