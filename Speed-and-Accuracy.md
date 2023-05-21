We present our limit test on the following package for portfolio selection

* [SSQP](https://github.com/PharosAbad/StatusSwitchingQP.jl), an analytical Status Switching Method (active-set method) for Quadratic Programming and Linear Programming
* [OSQP](https://osqp.org/): an Operator Splitting QP numerical Solver
* [Clarabel](https://github.com/oxfordcontrol/Clarabel.jl): a Julia implementation of an interior point numerical solver

To replicate our result, download and run [SSQPspeed.jl](https://github.com/PharosAbad/StatusSwitchingQP.jl/raw/main/examples/SSQPspeed.jl) . The result files are [here](https://github.com/maxchendt/FuturesHedge/tree/master/data/SSQP)

# Versions

```
(@v1.9) pkg> st
Status `~/.julia/environments/v1.9/Project.toml`
  [61c947e1] Clarabel v0.5.0
  [cc5db6c5] EfficientFrontier v2.1.2
  [ab2f91bb] OSQP v0.8.0
  [73a7d86c] StatusSwitchingQP v0.2.5

```

Remark: OSQP was running in single thread (I do not know how to run it in multi-thread), Clarabel and SSQP are in 6 threads.

# Accuracy

Accuracy is the portfolio weights z relative to the true value `z0`, reported by `norm(z-z0, Inf)`. 

stdout-476.txt: SP500, mu version
```
------- Accuracy -------SSQP/OSQP/Clarabel   [2.49e-13, 0.0004, 1.67e-5]
---- quantile 99% ----   [2.11e-13, 3.41e-8, 2.34e-6]
------- median -------   [1.94e-16, 4.88e-12, 3.04e-10]
---- quantile  1% ----   [6.94e-17, 4.09e-15, 7.5e-14]
```

stdoutL-476.txt: SP500, L version
```
------- Accuracy -------SSQP/OSQP/Clarabel   [6.9e-15, 8.2e-7, 3.48e-6]
---- quantile 99% ----   [1.93e-15, 6.23e-11, 2.16e-6]
------- median -------   [1.18e-16, 8.27e-16, 5.92e-10]
---- quantile  1% ----   [1.39e-17, 2.08e-16, 7.67e-14]
```


# Speed

Given by time used, less time for faster speed

stdout-476.txt: SP500, mu version
```
--- Speed (time span, smaller for faster speed) ---SSQP/OSQP/Clarabel   [0.0614, 116.0, 1.11]
---- quantile 99% ----   [0.0542, 61.0, 0.801]
------- median -------   [0.0297, 0.165, 0.322]
---- quantile  1% ----   [0.00282, 0.109, 0.247]

```

stdoutL-476.txt: SP500, L version
```
--- Speed (time span, smaller for faster speed) ---SSQP/OSQP/Clarabel   [0.0509, 0.767, 0.787]
---- quantile 99% ----   [0.0473, 0.419, 0.628]
------- median -------   [0.0316, 0.163, 0.214]
---- quantile  1% ----   [0.0137, 0.133, 0.17]
```


# Summary

SSQP are the best for speed and accuracy. for other comments, see the [Summary](https://github.com/PharosAbad/LightenQP.jl/wiki/Speed-and-Accuracy#summary)
