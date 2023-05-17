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
  [ab2f91bb] OSQP v0.8.0
  [73a7d86c] StatusSwitchingQP v0.1.3

```

Remark: OSQP was running in single thread (I do not know how to run it in multi-thread), Clarabel and SSQP are in 6 threads.

# Summary

SSQP are the best for speed and accuracy. for other comments, see the [Summary](https://github.com/PharosAbad/LightenQP.jl/wiki/Speed-and-Accuracy#summary)
