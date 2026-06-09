# OpenFOAM HPC / Slurm toolkit

These are the gist of the scripts I used to run my simulations for two individual projects,
which resulted in the papers **[1]** and **[2]** below. They cover the parallel run, the
scaling study, and the parameter sweeps — cleaned up a bit so they're easy to reuse.

**Reference papers**

- **[1]** — *Systematic Evaluation of Physical Parameters Affecting the Terminal Settling
  Velocity of Microplastic Particles in Lakes Using CFD*, Frontiers in Environmental Science
  (2022), doi:10.3389/fenvs.2022.875220. A single rigid particle settling in water, solved
  with an overset / dynamic-mesh rigid-body approach (a custom `overInterDyMFoam` variant).
- **[2]** — *Summer Hydrodynamics as a Dual Driver of Microplastic Retention and Settling in
  Shallow Water Columns*, Water, Air, & Soil Pollution (2026), doi:10.1007/s11270-026-09551-9.
  A shallow water column with buoyant convection and fluid–particle interactions (e.g.
  `buoyantBoussinesqPimpleFoam` with a Lagrangian cloud).

The scripts are solver-agnostic: set `SOLVER` to whatever binary your case uses.

> These are reusable templates, **not** a turnkey package. Anything marked `<-- ADAPT`
> (module name, partition, account, cores/node) is cluster-specific — set those once and the
> rest works unchanged.

---

## Files

| File | Purpose |
|------|---------|
| `run_openfoam.slurm`        | Production parallel run: decompose → (renumber) → `solver -parallel` → reconstruct. |
| `make_decomposeParDict.sh`  | Generate `system/decomposeParDict` for N ranks (scotch / hierarchical / kahip). |
| `bench.slurm`               | One strong-scaling data point: fixed steps on N ranks, appends timing to CSV. |
| `submit_scaling.sh`         | Submit a scaling sweep (one clean allocation per core count). |
| `analyze_scaling.py`        | Speedup, parallel efficiency, recommended core count, and a plot. |
| `submit_param_sweep.sh`     | Scenario study: vary one dictionary entry across values as a Slurm array. |

---

## 1. Run a single case in parallel

```bash
# edit the #SBATCH ADAPT lines first (partition, account, cores/node, module)
SOLVER=overInterDyMFoam CASE_DIR=$PWD/settlingCase sbatch run_openfoam.slurm
```

`--ntasks` (in the script header) sets both the MPI rank count and the number
of subdomains — they are always kept equal.

## 2. Strong-scaling study (find the efficient core count)

```bash
BASE_CASE=$PWD/settlingCase SOLVER=overInterDyMFoam CORES_PER_NODE=64 \
    ./submit_scaling.sh 1 2 4 8 16 32 64 128

# after the jobs finish:
python3 analyze_scaling.py scaling_results.csv --eff-cutoff 0.7
```

Every point runs the **same** problem for the **same** number of time steps
(`BENCH_STEPS`), so the timings are a fair strong-scaling comparison. The
analyzer reports speedup vs. ideal, parallel efficiency, and the largest core
count that still holds efficiency above the cutoff.

## 3. Parameter / scenario sweep

```bash
# particle-density sweep (settling case)
BASE_CASE=$PWD/settlingCase SOLVER=overInterDyMFoam \
DICT=constant/transportProperties ENTRY=rhoParticle \
    ./submit_param_sweep.sh 920 950 1050 1200 1400

# water-temperature sweep (convection case)
BASE_CASE=$PWD/columnCase SOLVER=buoyantBoussinesqPimpleFoam \
DICT=constant/transportProperties ENTRY=TRef \
    ./submit_param_sweep.sh 278 283 288 293 298
```

Each value becomes its own case directory and runs as one array task.

---

## Decomposition & scaling notes

- **Cells per core:** aim for ~50k–100k. Fewer than that and MPI halo exchange
  dominates, so efficiency falls off (the classic strong-scaling knee).
- **Method:** `scotch` is the safe default — no manual coefficients and it
  handles complex/overset meshes well. `hierarchical` gives reproducible,
  geometry-aligned splits (N is auto-factorised into `(nx ny nz)`).
- **Overset / dynamic mesh:** keep ranks equal to subdomains; `renumberMesh`
  reduces matrix bandwidth and usually buys a few percent. Reconstruct moving-
  mesh results with `reconstructPar -newTimes`.
- **mpirun vs. srun:** the scripts use `mpirun -np $SLURM_NTASKS`. If your site
  mandates the PMIx launcher, swap in the commented `srun --mpi=pmix` line.
- **I/O bias:** the benchmark sets a huge `writeInterval` so disk writes don't
  contaminate the timing — measure compute, not I/O.

## Requirements

- OpenFOAM (ESI `v`-series for overset) available via `module load`.
- Slurm with `mpirun` from the matching MPI (OpenMPI/Intel MPI).
- Python 3 with `pandas` and `matplotlib` for the analysis step.
