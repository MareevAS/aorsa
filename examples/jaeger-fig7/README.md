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

## Boundary excitation

[`boundary-32x32/aorsa2d.in`](boundary-32x32/aorsa2d.in) uses the
reference equilibrium and profiles, with one MPI rank and `nboundary=1`.
It sets `boundary_excitation=.true.`, `m_boundary=1`, and `E_boundary=1.0` V/m.
Keep `nphi_number=1`. For the constant-phase check, set `m_boundary=0`.

With the default boundary polarization, the exterior collocation nodes impose `E_parallel = E_boundary * exp(i*m_boundary*theta)`
and zero perpendicular components. The geometric angle is measured from the
outboard midplane about the magnetic axis, increasing toward positive Z.
The interior uses the original wave operator and zero antenna current. The
optional inner metal wall still sets all three components to zero. The new
mode uses unity power scaling and disables the post-solve spectral filters
so the imposed nodal field is preserved in the reconstructed field.

Set `boundary_polarization='poloidal'` to direct the applied field along
the normalized flux tangent in the R–Z plane. Its phase still follows the
geometric poloidal angle. AORSA projects the prescribed vector onto all
three components of its local field basis at each exterior node.

Use the same runtime files as above. Compare `out_fields` with the target
at exterior nodes and evaluate `fields_fourier` on the geometric contour
`psi=psilim` to measure the difference there. This version uses constant
amplitude throughout the exterior and constrains all three components in
that region.
