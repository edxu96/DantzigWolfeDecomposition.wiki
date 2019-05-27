
# 1,  `DantzigWolfeDecomposition` Module

The code is in five files, which should be stored in your working directory:

```
DantzigWolfeDecomposition.jl
    FuncDW.jl
    FuncSub.jl
    FuncMas.jl
    FuncStab.jl
```

Load other necessary packages:

```Julia
using JuMP
using CPLEX
using Gurobi
using GLPKMathProgInterface
using LinearAlgebra
using MathProgBase
using SparseArrays
```

There is only `doDWDecomp` in the module:

```Julia
using DantzigWolfeDecomposition
## Set parameter and start DW-Decomposition
dualPen = 10
dualPenMult = 0.1
dualPenThreshold = 0.01 - 1e-5
epsilon = 0.00001                # [maximum difference between two bounds]
whePrint = false                 # [whether to print detailed info]
whiSolver = 2                    # 1: Gurobi, 2: CPLEX, 3: GLPK
doDWDecomp(
    mat_a, vec_b, vec_c,                                  # Data in LP Problem
    vecSenseAll, indexMas, blocks, indexSub, numXPerSub,  # Data for DW-Decomp
    dualPen, dualPenMult, dualPenThreshold,               # Para for Stable
    epsilon, whePrint, whiSolver                          # Control Para
    )
```

Attention: The support for `GLPK` is not very well. The `Gurobi` solver does better than `CPLEX`. If you don't have `Gurobi` or `CPLEX`, you may need to comment out the two lines in the `DantzigWolfeDecomposition.jl` file.

```Julia
using CPLEX
using Gurobi
```

In `Test/test.jl`, you can see the example to use `doDWDecomp` to solve Generalized Assignment Problem.

# 2,  Parallel computational

According to James Richard Tebboth [1][1]:

> One particularly attractive feature of decomposition, and in contrast to the simplex method, is the relatively straightforward potential for a parallel computational version. The pricing phase of the algorithm consists of solving a set of mutually independent LP problems, which can be easily accomplished in parallel.

1. Tebboth, J. R., 2001. A computational study of Dantzig-Wolfe decomposition. University of Buckingham.

[1]: http://eaton.math.rpi.edu/CourseMaterials/PreviousSemesters/PreviousSemesters/Spring08/JM6640/tebboth.pdf
