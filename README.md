# Finite-Volume Gauss-Seidel Solver for 1D Biot Consolidation

This repository preserves the original numerical implementation developed
during undergraduate research. It solves the coupled displacement and
pore-pressure equations with finite volumes and Gauss-Seidel iteration.

The [consolidated Biot project](https://github.com/gustavoddoki/poroelasticity-pi-deeponet)
contains the maintained solver and benchmark scripts. The
[companion neural repository](https://github.com/gustavoddoki/Poroelasticity-DeepLearning)
contains the original physics-informed neural operator.

## Biot model

On the one-dimensional domain $0 \le x \le L$, displacement $u$ and pore
pressure $p$ satisfy

```math
-Eu_{xx}+p_x=U,\qquad u_{xt}-Kp_{xx}=P.
```

Here $E$ is the elastic modulus, $K$ is the hydraulic conductivity, $U$ is
the body-force source and $P$ is the fluid source. The boundary conditions
are $u_x(0,t)=p(0,t)=0$ and $u(L,t)=p_x(L,t)=0$. The initial profiles are
$u(x,0)=u_0(x)$ and $p(x,0)=p_0(x)$.

## Numerical method

The method uses a cell-centered finite-volume grid and implicit Euler time
stepping. Ghost cells impose the boundary conditions. At each time step,
the solver sweeps through displacement and then pressure. The driver
compares the infinity norms of the residuals with their initial values
to determine convergence.

| File | Role |
| --- | --- |
| [SolverGaussSeidel.py](SolverGaussSeidel.py) | Implements the coupled Gauss-Seidel sweep |
| [ComputeResiduals.py](ComputeResiduals.py) | Evaluates displacement and pressure residuals |
| [ComputeResults.py](ComputeResults.py) | Builds the manufactured benchmark and advances the solution in time |
| [main.py](main.py) | Records the original driver settings and intended spreadsheet export |

## Running the maintained solver

The original snapshot contains inconsistent imports and solver call signatures.
For a runnable baseline, clone the consolidated repository and run these
commands in an activated Python environment at its root.

```bash
python -m pip install -e ".[dev]"
python experiments/run_gauss_seidel.py --spatial-cells 8 --time-steps 16
```

The current benchmark also includes a compiled solver for the integrated
formulation. See the [benchmark and reproduction notes](https://github.com/gustavoddoki/poroelasticity-pi-deeponet/blob/main/TRAINING.md)
for the material parameters, grid sizes and timing protocol.
