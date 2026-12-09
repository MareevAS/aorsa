# Jaeger Fig. 7 profile runs

These are the `aorsa2d.in` files from the twelve completed Ioffe runs with the [Solov'ev v1.2 solver](../../docs/solovev-v1.2.md). They use the Jaeger v1.3 density parameters for a D–H plasma with 33% hydrogen, a source at 31 MHz, and toroidal mode `nphi_array=20`.

| Profile | Density model |
| --- | --- |
| `01_reference_beta2` | Reference core profile with beta = 2 |
| `02_beta2p5` | Fitted core profile with beta = 2.5 |
| `03_beta3` | Fitted core profile with beta = 3 |
| `04_beta3p5` | Fitted core profile with beta = 3.5 |
| `05_beta2_SOL_fast` | Reference core profile with a faster density falloff in the SOL |
| `06_beta2_SOL_slow` | Reference core profile with a slower density falloff in the SOL |

| Input directory | Spectral modes | MPI layout | MPI ranks |
| --- | ---: | ---: | ---: |
| [`200x100/`](200x100/) | 200 × 100 | 8 × 12 | 96 |
| [`240x138/`](240x138/) | 240 × 138 | 12 × 16 | 192 |

To run a case, copy its `aorsa2d.in` into a fresh run directory and make `Ztable` and `grfont.dat` from [`examples/DIIID-helicon`](../DIIID-helicon/) available there. Start the solver from that directory inside a scheduler allocation with `nprow * npcol` MPI ranks. For a different allocation, update both layout parameters in the run copy of `aorsa2d.in`.

Both grids use `nzeta_wdote=0` and `nzeta_wdoti=0`, matching the completed cluster runs. Use the `Re(E*·J)` diagnostic for species absorption. These cases fit an approximate conversion curve from Fig. 7 and use their own density profiles and antenna placement.
