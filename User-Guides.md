[StatusSwitchingQP.jl](https://github.com/PharosAbad/StatusSwitchingQP.jl) computes the solutions to the following Quadratic Programming problem (`SSQP`) natively by closed-form formulas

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

and computes the following Linear Programming problem (``SSLP``)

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

    # for LP: SimplexLP using simplex method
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
print(QM)

opt = StatusSwitchingQP.Optimizer()
MOI.copy_to(opt, QM)
MOI.optimize!(opt)

x = MOI.get(opt, MOI.VariablePrimal())
display(x)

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


# Define the model

## QP model
Object

```Julia
QP(V; q=q, u=u, d=d, G=G, g=g, A=A, b=b)
```
defines the standard `SSQP` model. Note that

```Julia
QP(V)
```
using the default values: `q = 0, u = +∞, d = 0, G = [], g = [], A = ones(1,N), b = [1]`:

$$
\begin{array}
[c]{cl}
\min & \frac{1}{2}\mathbf{x}^{\prime}\mathbf{Vx}\\
s.t. & \mathbf{1^{\prime}x}=1\\
& \mathbf{x}\geq 0\in\mathbb{R}^{N}
\end{array}
$$

furthermore

*  `QP(P::QP, q, L)`  :  replace the `q'z` term in the objective function by `-L * q`
*  `QP(P::QP, mu, q)` :  add `q'z=mu` to the last row of `Az=b`, and remove `q'z` in the objective function

## LP  model

Object

```Julia
LP(c, A, b; G=G, g=g, d=d, u=u)
```
defines the standard `SSLP` model. The default `LP(c, A, b)` takes  `G = [], g = [], d = 0, u = +∞`

Remark: The `solveLP` using status switching method is slower than `SimplexLP`

## Model Information

the field `mc` recorded the construction information of the model

```
1	    OK
0	    infeasible	"infeasible: Ax=b"
-1 	    numerical errors
-10	    "redundant rows in Ax=b"
-20	    "no inequalities and bounds"
-30	    "downside bound == upper bound detected"
-70	    "variance matrix is not positive-semidefinite"
```
If `mc<0`, `solveLP`, `solveLP` and `SimplexLP` returns status indicates "numerical errors". However, for MOI and JuMP, some presolves are done.

# Settings

The fields of struct Settings are (for Float64)

```Julia
struct Settings{T<:AbstractFloat}
    maxIter::Int    #7777
    tol::T          #2^-26 ≈ 1.5e-8  general scalar
    tolG::T         #2^-33 ≈ 1.2e-10 for Greeks (beta and gamma)
    pivot::Symbol   #pivot for purging redundant rows (Gauss-Jordan elimination) {:column, :row}
    rule::Symbol    #rule for Simplex {:Dantzig, :maxImprovement}
end
```

