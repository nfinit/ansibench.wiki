This page stores various results obtained from running the LINPACK benchmark included in this package. _Italic_ text distinguishes the best result at a given optimization level (if applicable) while **bold** entries are both the best at their optimization level and the best overall result at that given precision.

## Desktops/Personal Computers
### Lenovo 3000 J (7387-26U)
Lenovo's first entry into the United States market under their own name; a fairly average entry-level PC based on AMD's Athlon 64 X2 3800+ microprocessor.

(results coming soon)

## Workstations
### HP VISUALIZE C3000 (9000/785/C3000)
A mid-range Unix workstation with a five-figure price tag released in 1999, based on HP's indigenous PA-8500 microprocessor with 1 MiB of on-die data cache, 512 KiB of on-die instruction cache and a clock frequency of 400 MHz. The C3000's microprocessor is interfaced to the "Astro" chipset through a 120 MHz Runway+ bus. The particular system tested had 2,560 megabytes of memory, also running at 120 MHz, and was _not_ specifically configured for benchmarking. All tests are performed under HP-UX 11.11 (11i v1).

#### 1000 x 1000 matrices

| Compiler        | Options       | Single-precision   | Double-precision   |
|:---------------:|:-------------:|:------------------:|:------------------:|
| HP C B.11.11.16 | none          | 39.638 MFLOPS      | _39.779 MFLOPS_    |
| GCC 4.2.3       | none          | _39.826 MFLOPS_    | 34.288 MFLOPS      |
| HP C B.11.11.16 | +O2           | _349.306 MFLOPS_   | _142.771 MFLOPS_   |
| GCC 4.2.3       | -O2           | 294.152 MFLOPS     | 121.498 MFLOPS     |
| HP C B.11.11.16 | +O3           | _364.493 MFLOPS_   | _142.999 MFLOPS_   |
| GCC 4.2.3       | -O3           | 292.868 MFLOPS     | 121.059 MFLOPS     |
| HP C B.11.11.16 | +O4           | 358.645 MFLOPS     | 144.540 MFLOPS     |
| HP C B.11.11.16 | -fast         | **399.206 MFLOPS** | **147.076 MFLOPS** |

Note that -Ofast is not tested with GCC since it is not available in versions prior to 4.7.