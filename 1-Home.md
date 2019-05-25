
# 1,  Introduction

Originally presented in (Dantzig and Wolfe, 1960), Dantzig-Wolfe decomposition can speed up and parallelize the solution of linear programs. With more and more advanced algorithms developed to solve linear programs, DW-decomp becomes less and less competitive. However, the adaptation of DW-decomp in Branch and Price algorithms has proven to be useful to solve MILP problems.

DW-decomp is composed of two parts:
1. Dantzig-Wolfe Reformulation
2. Dantzig-Wolfe Column Generation

Because there are usually too many variables in Dantzig Wolfe relaxation, it is usually solved using column generation.

# 2,  What can It do Right Now ?

- [x] Relaxed Mixed Integer Linear Programming Problems (Reformulation)
- [ ] Bounded Mixed Integer Linear Programming (with Extreme Points)
- [ ] Unbounded Mixed Integer Linear Programming (with Extreme Rays)

The DW-Decomp must be combined with an efficient branch-and-cut algorithm to solve a MILP.

# 3,  Test

```
#### Begin Iteration ###########################################################
vec_pi = [-1000.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0]
vec_kappa = [0.0 0.0 0.0 0.0]
--------------------------------------------------------------------------------
1-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1037.0.
objCoef = 37.0.
Reduced cost of 2-th sub model is 1031.0.
objCoef = 31.0.
Reduced cost of 3-th sub model is 1035.0.
objCoef = 35.0.
Reduced cost of 4-th sub model is 1039.0.
objCoef = 39.0.
best reduced cost is 1039.0
vec_pi = [552.5 -515.5 0.0 -2.0 -521.5 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0]
vec_kappa = [0.0 0.0 0.0 -513.5]
--------------------------------------------------------------------------------
2-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1071.0.
objCoef = 34.0.
Reduced cost of 2-th sub model is 1060.0.
objCoef = 23.0.
Reduced cost of 3-th sub model is 1062.0.
objCoef = 23.0.
Reduced cost of 4-th sub model is 1585.5.
objCoef = 35.0.
best reduced cost is 1585.5
vec_pi = [17.0 1091.0 0.0 -1073.0 14.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0 0.0]
vec_kappa = [-1071.0 0.0 0.0 22.0]
--------------------------------------------------------------------------------
3-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1085.0.
objCoef = 32.0.
Reduced cost of 2-th sub model is 1098.0.
objCoef = 25.0.
Reduced cost of 3-th sub model is 1100.0.
objCoef = 27.0.
Reduced cost of 4-th sub model is 1086.0.
objCoef = 35.0.
best reduced cost is 1100.0
vec_pi = [-342.333 724.667 0.0 -347.333 373.333 0.0 -1.0 0.0 0.0 0.0 1444.33 0.0 0.0 374.333 0.0]
vec_kappa = [-1789.67 0.0 0.0 -1436.33]
--------------------------------------------------------------------------------
4-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1777.6666666666665.
objCoef = 23.0.
Reduced cost of 2-th sub model is 712.6666666666666.
objCoef = 23.0.
Reduced cost of 3-th sub model is 718.6666666666666.
objCoef = 29.0.
Reduced cost of 4-th sub model is 2150.0.
objCoef = 24.0.
best reduced cost is 2150.0
vec_pi = [281.75 273.75 0.0 276.75 294.75 0.0 -1.0 0.0 0.0 0.0 290.75 0.0 -545.5 -249.75 -529.5]
vec_kappa = [-809.25 0.0 0.0 -282.75]
--------------------------------------------------------------------------------
5-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1639.5.
objCoef = 29.0.
Reduced cost of 2-th sub model is 1347.75.
objCoef = 23.0.
Reduced cost of 3-th sub model is 1338.75.
objCoef = 14.0.
Reduced cost of 4-th sub model is 1639.5.
objCoef = 32.0.
best reduced cost is 1639.5
vec_pi = [7.66667 -0.333333 0.0 2.66667 20.6667 -1069.67 -1097.33 1096.33 -1097.0 0.0 16.6667 0.0 -1072.67 -2.33333 1089.0]
vec_kappa = [13.0 1075.33 0.0 18.0]
--------------------------------------------------------------------------------
6-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 2207.666666666666.
objCoef = 26.0.
Reduced cost of 2-th sub model is 2181.333333333333.
objCoef = 17.0.
Reduced cost of 3-th sub model is 4345.666666666666.
objCoef = 9.0.
Reduced cost of 4-th sub model is 4333.666666666666.
objCoef = 15.0.
best reduced cost is 4345.666666666666
vec_pi = [367.333 359.333 542.5 15.0 17.0 723.667 189.167 -537.5 -353.333 188.167 -173.167 549.5 6.0 194.167 182.167]
vec_kappa = [-1261.17 -901.833 -556.5 -550.5]
--------------------------------------------------------------------------------
7-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1991.8333333333335.
objCoef = 26.0.
Reduced cost of 2-th sub model is 1804.6666666666665.
objCoef = 12.0.
Reduced cost of 3-th sub model is 1628.5.
objCoef = 8.0.
Reduced cost of 4-th sub model is 1630.5.
objCoef = 16.0.
best reduced cost is 1991.8333333333335
vec_pi = [1335.22 3739.44 118.111 -2039.89 -2037.89 1810.67 -2409.22 -961.889 733.667 493.444 370.333 973.889 6.0 856.778 -1210.11]
vec_kappa = [-3129.89 609.556 -132.111 -126.111]
--------------------------------------------------------------------------------
8-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 5067.666666666664.
objCoef = 20.0.
Reduced cost of 2-th sub model is 5892.444444444441.
objCoef = 15.0.
Reduced cost of 3-th sub model is 6767.222222222217.
objCoef = 14.0.
Reduced cost of 4-th sub model is 8802.111111111104.
objCoef = 17.0.
best reduced cost is 8802.111111111104
vec_pi = [8.48276 1089.76 -1079.55 3262.55 5.48276 -1083.07 4.48276 1093.93 1083.76 -2163.69 1090.76 5.41379 3262.28 1088.38 -1.86207]
vec_kappa = [-1077.86 -2165.69 -2171.1 -3252.45]
--------------------------------------------------------------------------------
9-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 4329.413793103446.
objCoef = 15.0.
Reduced cost of 2-th sub model is 6517.8620689655145.
objCoef = 24.0.
Reduced cost of 3-th sub model is 6511.275862068962.
objCoef = 12.0.
Reduced cost of 4-th sub model is 7598.758620689652.
objCoef = 20.0.
best reduced cost is 7598.758620689652
vec_pi = [-20047.5 23319.5 42275.0 30352.0 -24372.5 -20579.0 18420.0 31983.5 -7587.0 -12470.5 -7583.0 -1075.0 26560.5 -12453.5 15183.0]
vec_kappa = [-32530.0 -24384.5 -16805.5 -9205.5]
--------------------------------------------------------------------------------
10-th iteration. obj_master = -1000.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 54180.99999999998.
objCoef = 19.0.
Reduced cost of 2-th sub model is 96993.49999999999.
objCoef = 27.0.
Reduced cost of 3-th sub model is 94289.99999999999.
objCoef = 15.0.
Reduced cost of 4-th sub model is 86697.99999999997.
objCoef = 23.0.
best reduced cost is 96993.49999999999
vec_pi = [4.20588 10.4608 8.26471 9.10784 8.80392 7.36275 -0.0882353 8.9902 1.58824 2.79412 8.29412 9.10784 8.30392 6.91176 4.15686]
vec_kappa = [-3.33333 1.42157 -8.16667 1.57843]
--------------------------------------------------------------------------------
11-th iteration. obj_master = 89.76470588235293.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 10.078431372549021.
objCoef = 23.0.
Reduced cost of 2-th sub model is 7.784313725490195.
objCoef = 15.0.
Reduced cost of 3-th sub model is 12.87254901960784.
objCoef = 9.0.
Reduced cost of 4-th sub model is 10.303921568627446.
objCoef = 34.0.
best reduced cost is 12.87254901960784
vec_pi = [8.15044 7.30973 9.0708 13.0708 6.89381 4.53982 5.57522 3.34513 7.28319 6.57522 7.80531 4.40708 5.51327 9.90265 2.44248]
vec_kappa = [0.256637 1.37168 -10.4336 -0.185841]
--------------------------------------------------------------------------------
12-th iteration. obj_master = 92.8938053097345.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 8.707964601769918.
objCoef = 34.0.
Reduced cost of 2-th sub model is 5.300884955752212.
objCoef = 17.0.
Reduced cost of 3-th sub model is 11.778761061946899.
objCoef = 12.0.
Reduced cost of 4-th sub model is 7.929203539823004.
objCoef = 24.0.
best reduced cost is 11.778761061946899
vec_pi = [8.66667 13.3095 3.83333 11.1905 1.80952 3.11905 3.90476 2.61905 0.261905 8.7619 9.04762 5.2381 5.64286 5.2381 0.214286]
vec_kappa = [0.761905 11.0476 -3.92857 4.28571]
--------------------------------------------------------------------------------
13-th iteration. obj_master = 95.02380952380956.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 6.214285714285714.
objCoef = 26.0.
Reduced cost of 2-th sub model is 5.976190476190476.
objCoef = 26.0.
Reduced cost of 3-th sub model is 8.714285714285714.
objCoef = 11.0.
Reduced cost of 4-th sub model is 11.047619047619042.
objCoef = 31.0.
best reduced cost is 11.047619047619042
vec_pi = [10.375 19.1875 6.6875 13.3125 6.125 6.875 3.125 3.8125 6.625 10.25 10.3125 11.4375 6.25 3.75 4.75]
vec_kappa = [-13.1875 1.5625 -11.0 -3.8125]
--------------------------------------------------------------------------------
14-th iteration. obj_master = 96.4375.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 6.0000000000000036.
objCoef = 22.0.
Reduced cost of 2-th sub model is 3.187499999999999.
objCoef = 19.0.
Reduced cost of 3-th sub model is 12.4375.
objCoef = 9.0.
Reduced cost of 4-th sub model is 9.375.
objCoef = 16.0.
best reduced cost is 12.4375
vec_pi = [9.03846 10.0865 8.07692 7.45192 4.02885 5.73077 2.75 3.10577 2.625 4.81731 8.93269 10.1538 3.57692 7.08654 1.88462]
vec_kappa = [1.25 6.27885 -1.19231 1.375]
--------------------------------------------------------------------------------
15-th iteration. obj_master = 97.05769230769234.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 3.4615384615384635.
objCoef = 21.0.
Reduced cost of 2-th sub model is 2.384615384615387.
objCoef = 22.0.
Reduced cost of 3-th sub model is 3.8173076923076916.
objCoef = 18.0.
Reduced cost of 4-th sub model is 4.365384615384617.
objCoef = 26.0.
best reduced cost is 4.365384615384617
vec_pi = [7.0 10.0 6.66667 8.66667 5.33333 4.66667 0.333333 5.33333 4.66667 7.33333 10.0 7.0 5.66667 7.0 3.0]
vec_kappa = [1.33333 6.33333 -3.33333 2.33333]
--------------------------------------------------------------------------------
16-th iteration. obj_master = 99.33333333333334.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 3.3333333333333304.
objCoef = 29.0.
Reduced cost of 2-th sub model is 0.6666666666666679.
objCoef = 24.0.
Reduced cost of 3-th sub model is 3.9999999999999964.
objCoef = 1.0.
Reduced cost of 4-th sub model is 4.666666666666664.
objCoef = 26.0.
best reduced cost is 4.666666666666664
vec_pi = [6.83333 7.5 6.66667 7.0 3.83333 4.5 0.333333 3.83333 1.5 6.5 6.83333 7.66667 4.83333 4.5 2.16667]
vec_kappa = [7.16667 8.83333 0.666667 9.0]
--------------------------------------------------------------------------------
17-th iteration. obj_master = 100.16666666666666.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1.6666666666666643.
objCoef = 25.0.
Reduced cost of 2-th sub model is 0.4999999999999982.
objCoef = 22.0.
Reduced cost of 3-th sub model is 2.0.
objCoef = 19.0.
Reduced cost of 4-th sub model is 3.333333333333332.
objCoef = 30.0.
best reduced cost is 3.333333333333332
vec_pi = [6.5 10.5 8.0 9.0 4.5 5.5 3.0 3.5 4.5 7.5 8.5 9.0 4.5 7.5 0.5]
vec_kappa = [1.5 7.5 -2.0 1.0]
--------------------------------------------------------------------------------
18-th iteration. obj_master = 100.49999999999999.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 2.5.
objCoef = 30.0.
Reduced cost of 2-th sub model is 2.5000000000000018.
objCoef = 26.0.
Reduced cost of 3-th sub model is 2.9999999999999956.
objCoef = 5.0.
Reduced cost of 4-th sub model is 2.499999999999999.
objCoef = 32.0.
best reduced cost is 2.9999999999999956
vec_pi = [8.16667 8.79167 6.29167 8.125 5.79167 6.75 0.875 3.08333 4.08333 6.66667 8.5 8.58333 5.375 5.79167 1.79167]
vec_kappa = [2.75 5.375 0.125 4.0]
--------------------------------------------------------------------------------
19-th iteration. obj_master = 100.91666666666667.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 0.7916666666666647.
objCoef = 28.0.
Reduced cost of 2-th sub model is 0.8749999999999956.
objCoef = 21.0.
Reduced cost of 3-th sub model is 0.916666666666667.
objCoef = 5.0.
Reduced cost of 4-th sub model is 1.5833333333333321.
objCoef = 36.0.
best reduced cost is 1.5833333333333321
vec_pi = [7.33333 8.33333 7.0 7.33333 4.66667 5.66667 1.33333 2.66667 3.66667 7.0 8.66667 8.33333 5.33333 5.33333 2.0]
vec_kappa = [3.66667 6.66667 1.0 5.33333]
--------------------------------------------------------------------------------
20-th iteration. obj_master = 101.33333333333333.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 0.33333333333333215.
objCoef = 30.0.
Reduced cost of 2-th sub model is 0.0.
Reduced cost of 3-th sub model is 1.0000000000000018.
objCoef = 12.0.
Reduced cost of 4-th sub model is 0.6666666666666714.
objCoef = 32.0.
best reduced cost is 1.0000000000000018
vec_pi = [7.0 8.66667 6.66667 8.33333 4.33333 4.66667 1.33333 2.0 4.0 6.0 8.66667 8.66667 5.0 5.33333 2.33333]
vec_kappa = [3.33333 8.0 1.66667 6.0]
--------------------------------------------------------------------------------
21-th iteration. obj_master = 102.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 1.0000000000000018.
objCoef = 25.0.
Reduced cost of 2-th sub model is 0.6666666666666679.
objCoef = 22.0.
Reduced cost of 3-th sub model is 0.33333333333333215.
objCoef = 4.0.
Reduced cost of 4-th sub model is 1.9999999999999982.
objCoef = 36.0.
best reduced cost is 1.9999999999999982
vec_pi = [7.0 8.0 7.0 8.0 5.0 5.0 1.0 3.0 3.0 6.0 9.0 8.0 5.0 5.0 2.0]
vec_kappa = [5.0 7.0 1.0 7.0]
--------------------------------------------------------------------------------
22-th iteration. obj_master = 102.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 0.0.
Reduced cost of 2-th sub model is 0.0.
Reduced cost of 3-th sub model is 0.0.
Reduced cost of 4-th sub model is 1.0.
objCoef = 30.0.
best reduced cost is 1.0
vec_pi = [7.0 8.0 7.0 8.0 5.0 5.0 1.0 3.0 3.0 6.0 8.0 8.0 5.0 5.0 2.0]
vec_kappa = [5.0 7.0 1.0 8.0]
--------------------------------------------------------------------------------
23-th iteration. obj_master = 102.0.
--------------------------------------------------------------------------------
Reduced cost of 1-th sub model is 0.0.
Reduced cost of 2-th sub model is 8.881784197001252e-16.
Reduced cost of 3-th sub model is 0.0.
Reduced cost of 4-th sub model is 0.0.
best reduced cost is 8.881784197001252e-16
################################################################################
Optimization Done After 23 Iterations.
obj_master = 102.0
################################################################################
lambda_3 = 0.5, sub = 2,
extr.point = Any[1.0, 0.0, 1.0, 0.0, 1.0, 0.0, 0.0, -0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0]

lambda_51 = 0.5, sub = 2,
extr.point = Any[-0.0, 0.0, 1.0, 0.0, 1.0, 1.0, 0.0, -0.0, 0.0, 0.0, 0.0, 0.0, -0.0, 0.0, 1.0]

lambda_58 = 0.5, sub = 1,
extr.point = Any[0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0]

lambda_60 = 0.5, sub = 3,
extr.point = Any[0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0]

lambda_70 = 0.5, sub = 1,
extr.point = Any[1.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0]

lambda_77 = 0.5, sub = 4,
extr.point = Any[0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 1.0, 1.0, 1.0, 0.0, 1.0, 0.0]

lambda_79 = 0.5, sub = 3,
extr.point = Any[0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 1.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0, 0.0]

lambda_85 = 0.5, sub = 4,
extr.point = Any[0.0, 0.0, 0.0, 0.0, 0.0, 1.0, 1.0, 0.0, 1.0, 0.0, 0.0, 1.0, 0.0, 1.0, 0.0]

x_{1,1} = 0.5
x_{1,2} = 1.0
x_{1,9} = 0.5
x_{1,11} = 0.5
x_{1,13} = 0.5
x_{1,15} = 0.5
x_{2,1} = 0.5
x_{2,3} = 1.0
x_{2,5} = 1.0
x_{2,6} = 0.5
x_{2,13} = 0.5
x_{2,15} = 0.5
x_{3,4} = 1.0
x_{3,8} = 1.0
x_{3,10} = 0.5
x_{4,6} = 0.5
x_{4,7} = 1.0
x_{4,9} = 0.5
x_{4,10} = 0.5
x_{4,11} = 0.5
x_{4,12} = 1.0
x_{4,14} = 1.0
################################################################################
Elapsed time is 4.758713006973267 seconds.
End
################################################################################
```
