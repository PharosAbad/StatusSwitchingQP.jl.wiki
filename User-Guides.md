[StatusSwitchingQP.jl](https://github.com/PharosAbad/StatusSwitchingQP.jl) computes the solutions to the following Quadratic Programming problem natively by closed-form formulas

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{x}^{\prime}\mathbf{Vx}+\mathbf{x}^{\prime}
\mathbf{q}\\
s.t. & \mathbf{Ax}=\mathbf{b}\in\mathbb{R}^{M}\\
& \mathbf{Gx}\leq\mathbf{g}\in\mathbb{R}^{J}\\
& \boldsymbol{d}\leq\mathbf{x}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

and computes the following Linear Programming problem

$$
\begin{array}
[c]{cl}
\min & \mathbf{c}^{\prime}\mathbf{x}\\
s.t. & \mathbf{Ax}=\mathbf{b}\in\mathbb{R}^{M}\\
& \mathbf{Gx}\leq\mathbf{g}\in\mathbb{R}^{J}\\
& \boldsymbol{d}\leq\mathbf{x}\leq\boldsymbol{u}\in\mathbb{R}^{N}
\end{array}
$$

natively using status switching method and simplex method.

# Solve a QP/LP model
We will show how to solve an example QP problem both natively and also by using either JuMP or MathOptInterface

## Native Interface

```Julia
    using StatusSwitchingQP

    V = 2.0 * [3.0 0; 0 2]
    q = [-1.0, -4]
    d = [-1.0, -1]
    u = [1.0, 1]
    A = [1.0 -2]
    b = [0.0]

    Q = QP(V; q=q, d=d, u=u, A=A, b=b)
    display(Q)

    ts = @elapsed res = solveQP(Q)
    println("solveQP:  ", ts, "  seconds")
    display(res)

```

outputs

```
QP{Float64}([6.0 0.0; 0.0 4.0], [1.0 -2.0], Matrix{Float64}(undef, 0, 2), [-1.0, -4.0], [0.0], Float64[], [-1.0, -1.0], [1.0, 1.0], 2, 1, 0)
solveQP:  5.3481e-5  seconds
([0.42857142857142866, 0.21428571428571436], Status[IN, IN], 2)
```

## Using JuMP

To use StatusSwitchingQP with JuMP, use `StatusSwitchingQP.Optimizer`:



```Julia
using StatusSwitchingQP, JuMP

op2 = JuMP.Model(StatusSwitchingQP.Optimizer)
@variable(op2, -1 .<= x[1:2] .<= 1)
@constraint(op2, x[1] == 2x[2])
@objective(op2, Min, 3x[1]^2 + 2x[2]^2 - x[1] - 4x[2])
optimize!(op2)
display(JuMP.value.(x))
```

the optimal solution

```
2-element Vector{Float64}:
 0.42857142857142866
 0.21428571428571436
```

## MathOptInterface API

The StatusSwitchingQP optimizer supports the following constraints and attributes.

* supported objective functions:
  * MOI.ObjectiveFunction{MOI.ScalarAffineFunction{Float64}}
  * MOI.ObjectiveFunction{MOI.ScalarQuadraticFunction{Float64}}

* supported constraint types:
  * MOI.ScalarAffineFunction{Float64} in MOI.EqualTo{Float64}
  * MOI.ScalarAffineFunction{Float64} in MOI.GreaterThan{Float64}
  * MOI.ScalarAffineFunction{Float64} in MOI.Interval{Float64}
  * MOI.ScalarAffineFunction{Float64} in MOI.LessThan{Float64}
  * MOI.VariableIndex in MOI.GreaterThan{Float64}
  * MOI.VariableIndex in MOI.Interval{Float64}
  * MOI.VariableIndex in MOI.LessThan{Float64}

we have `QP2MOI` and `MOI2QP` to convert the model representations.

```Julia
import MathOptInterface as MOI
using StatusSwitchingQP

V = 2.0 * [3.0 0; 0 2]
q = [-1.0, -4]
d = [-1.0, -1]
u = [1.0, 1]
A = [1.0 -2]
b = [0.0]

Q = QP(V; q=q, d=d, u=u, A=A, b=b)

QM = StatusSwitchingQP.QP2MOI(Q)
x = MOI.get(QM, MOI.ListOfVariableIndices())
print(QM)

opt = StatusSwitchingQP.Optimizer()
MOI.copy_to(opt, QM)
MOI.optimize!(opt)

xo = MOI.get(opt, MOI.VariablePrimal(), x)
display(xo)

```

Outputs

```
Minimize ScalarQuadraticFunction{Float64}:
 0.0 - 1.0 v[1] - 4.0 v[2] + 3.0 v[1]² + 0.0 v[1]*v[2] + 2.0 v[2]²

Subject to:

ScalarAffineFunction{Float64}-in-EqualTo{Float64}
 0.0 + 1.0 v[1] - 2.0 v[2] == 0.0

VariableIndex-in-Interval{Float64}
 v[1] ∈ [-1.0, 1.0]
 v[2] ∈ [-1.0, 1.0]
2-element Vector{Float64}:
 0.42857142857142866
 0.21428571428571436
```
