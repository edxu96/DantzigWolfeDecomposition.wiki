
# 1,  Functions in `FuncSub.jl`

All the data for sub-problem is stored in the mutable struct `ModelSub`:

```Julia
mutable struct ModelSub
    mod::JuMP.Model
    mat_e
    vec_l
    mat_d
    vec_q
    vec_x
end
```

Function `setModelSub` then is used to generate all the needed sub-problems:

```Julia
function setModelSub(num_sub, num_border, vec_c, mat_a, vec_b)
    vecModelSub = Vector{ModelSub}(undef, num_sub)
    for k = 1: num_sub
        vecModelSub[k] = ModelSub(
            Model(solver = GurobiSolver(OutputFlag = 0, gurobi_env)),
            mat_a[1: num_border, index_sub[k]],                           # mat_e
            vec_c[index_sub[k]],                                          # vec_l
            hcat(mat_a[(num_border + k), index_sub[k]])',                 # mat_d
            vec_b[(num_border + k), 1],                                   # vec_q
            0                                                             # vec_x
            )
    end
    # Branch
    vecModelSub = setBranch(vecModelSub, 1, 2)
    #
    for k = 1: num_sub
        vecModelSub[k].vec_x = setVariableSub(vecModelSub[k].mod, vecModelSub[k].mat_d, vecModelSub[k].vec_q)
    end
    return vecModelSub
end
```

# 2,  How to Use

```Julia
vecModelSub = setModelSub(num_sub, num_border, vec_c, mat_a, vec_b)
```

Every iteration

```Julia
costReduceBest = -1
    for k = 1: num_sub
        (costReduce, vec_x_result) = solveSub(vecModelSub[k], vec_pi, vec_kappa[k])
        println("Reduced cost of $(k)-th sub model is $costReduce.")
        if costReduce > costReduceBest
            costReduceBest = costReduce
        end
        # remember to look for negative reduced cost if we are minimizing.
        if costReduce > epsilon
            lambdaNew = addColToMaster(mod_mas, vecModelSub[k], vec_x_result, vec_consRef, vec_consConvex[k])
            push!(vec_lambda, lambdaNew)
            push!(extremePoints, vec_x_result)
            push!(extremePointForSub, k)
            done = false
        end
    end
```
