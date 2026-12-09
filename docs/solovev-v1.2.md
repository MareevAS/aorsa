# Solov'ev v1.2 for AORSA

This branch records the AORSA source used for the Jaeger-profile field and MPI scaling runs on Ioffe. It starts from [ORNL-Fusion/aorsa commit `8cd6e41`](https://github.com/ORNL-Fusion/aorsa/commit/8cd6e41e7ef0b789067045b61259b51505001b12).

## Source changes

- **Analytic equilibrium.** The `igeom=2` branch evaluates magnetic-field derivatives and the local basis using forms that stay finite where individual field components vanish. It handles the magnetic-axis limit, initializes `iqprof=0,1,2`, and computes the outboard midplane field and weighted poloidal line integrals on closed Solov'ev flux surfaces.
- **Straight Gaussian antenna.** For `igeom=2`, `i_antenna=0`, and `curved_ant=.false.`, the radial Gaussian is normalized on the sampled outboard mesh. `curdnx`, `curdny`, and `curdnz` set the radially integrated source amplitudes. The solver checks the antenna location and Gaussian widths before constructing the source.
- **ScaLAPACK.** Rank-local matrix storage is computed in 64-bit arithmetic and checked against the integer range used by the solver before allocation. The distributed factorization uses a corrected pivot buffer, a complex workspace query, and a pre-factorization matrix norm for the condition estimate.

## Cluster build and inputs

The recorded `src/aorsa2dMain.F` has SHA-256 `b4aef03862c1618134cb139cf6fb6a7d6ba0328a2353d9315602f6faf05ae7ee`, matching the source used by the Ioffe build. That build used Intel Fortran (`mpiifort`), Intel MPI, MKL ScaLAPACK LP64, NetCDF Fortran, and PGPLOT.

The runs used six `iprofile=3` density parameter sets from the Jaeger v1.3 input archive with the v1.2 solver. The cases had `igeom=2`, `iqprof=0`, a deuterium plasma with 33% hydrogen by electron density, `freqcy=31e6`, `nphi_array=20`, and a straight Gaussian antenna centered at `rant=2.25`. The rectangular boundary used `nboundary=0`. On both grids the jobs set `nzeta_wdote=0` and `nzeta_wdoti=0` and used the `Re(E*·J)` diagnostic for species absorption.

The original Jaeger figure used Gaussian plasma profiles. The Jaeger v1.3 cases use parameterized density and SOL profiles fitted to the approximate cold-plasma conversion curve from the figure. These input choices are independent of the source changes described above.

The [Jaeger examples](../examples/jaeger-fig7/) contain the twelve input files used on Ioffe and the required MPI layouts.

## Branch workflow

Keep `master` aligned with ORNL and commit local adaptations on a separate branch. The fork uses `origin` for publication and `upstream` for ORNL. If a clone of the fork lacks `upstream`, add it once:

```bash
git remote add upstream https://github.com/ORNL-Fusion/aorsa.git
```

To update the clean branch and bring upstream changes into the patch branch:

```bash
git fetch upstream
git switch master
git merge --ff-only upstream/master
git push origin master

git switch codex/solovev-v1.2
git merge master
```

Review changes to the equilibrium, antenna normalization, and solver before publishing an updated patch branch. Record each related change in its own commit with its purpose and verification.
