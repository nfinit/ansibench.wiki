This page hosts various results obtained from running the NBench benchmark included in this package.

_Jump to: [Embedded Systems](https://github.com/nfinit/ansibench/wiki/NBench-results#embedded-systems)_

## Embedded Systems
### HP t5700
Released in early 2003, the t5700 was among HP's first PC-compatible thin clients, featuring Transmeta's Crusoe TM5800 x86-compatible 128-bit VLIW microprocessor with independent 64 KiB instruction and data caches as well as a 512 KiB unified secondary cache. One of the Crusoe's dual on-die memory controllers is directly interfaced to 256 MiB of 266 MT/s DDR memory through a 64-bit wide data bus. All tests are performed under Debian 9.0.3 on a system not specifically configured for benchmarking.

#### GCC 6.3.0, `-O2`

##### Overall index
| Index | Integer | Floating-point | Memory |
|:-----:|:-------:|:--------------:|:------:|
| K6    | 5.679   | 2.966          | 4.171  |
| P90   | 19.939  | 5.348          | *N/A*  |

##### Test results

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