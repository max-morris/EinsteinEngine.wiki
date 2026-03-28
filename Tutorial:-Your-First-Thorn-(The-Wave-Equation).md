# Introduction
This tutorial assumes you already have a working install of the Einstein Engine, and are aware of how to run a recipe file. If not, please consult [the README](../blob/master/README.md). 

First, let's begin with the smallest possible recipe. We'll just declare a thorn with no functionality and generate it:
```py
from EinsteinEngine import *  # Import symbols from the Einstein Engine DSL.

my_thorn = ThornDef(  # Declare our thorn.
    "MyFirstArrangement",  # The arrangement name.
    "MyFirstThorn"  # The thorn name.
)

my_thorn.bake()  # "Baking" is the penultimate step of generating a thorn; it performs various critical functions, including verification and optimization.

CppCarpetXWizard(  # A "wizard" orchestrates the generation of a thorn. This particular wizard generates a CarpetX thorn in C++.
    my_thorn
).generate_thorn()
```

After executing this recipe, you should end up with a valid thorn that does absolutely nothing. For more verbose output, you can set the environment variable `EINSTEINENGINE_VERBOSE=1`.

# The Wave Equation
For our first *functional* thorn, we will implement the scalar wave equation in 2d.

## Formulation

The scalar [wave equation](https://en.wikipedia.org/wiki/Wave_equation) is defined for 3d space as the following PDE:

![3d wave equation](https://wikimedia.org/api/rest_v1/media/math/render/svg/93c233f158b73dcc5b532d5627060b2f45003d72)

We will adapt this to 2d space as:
```
del^2 u / del t^2 = c^2 (del^2 u / del x^2 + del^2 u / del y^2)
```

We can take advantage of a PDE-solving thorn (ODESolvers in the case of CarpetX) to solve the above for `u`. ODESolvers can only take a single time derivative at once, so we decompose the second-order PDE into a system of single-order PDEs:
```
del rho / del t = c^2 (del^2 u / del x^2 + del^2 u / del y^2)
del u / del t = rho
``` 

ODESolvers solves a PDE by reading its right-hand side from a given grid function and storing the result into another grid function. The input grid function is thus known as "the RHS" of the output grid function. Since we are evolving two fields, and each field needs two grid functions (one to store its true value, the other to store the RHS), we will need to declare a total of four grid functions.

## Recipe
We will begin by declaring our grid functions with `decl`. Grid functions represent the values of a specific scalar or tensor quantity across the entire grid. Symbol and function declarations are made by calling methods on a `ThornDef` object, which is the central data structure containing everything about our thorn. When we use `decl`, we get back a SymPy symbol that can be used in expressions.

```py
thorn = ThornDef("TestEinsteinEngine", "WaveEqn")

# Declare RHSes of u and rho. The empty list indicates that these are 0-dimensional tensor quantities (scalars).
u_t = thorn.decl("u_t", [])
rho_t = thorn.decl("rho_t", [])

# Declare u and rho, using the `rhs` kwarg to inform Einstein Engine of the corresponding RHSes.
u = thorn.decl("u", [], rhs=u_t)
rho = thorn.decl("rho", [], rhs=rho_t)
```

We will also declare a parameter, `spd`, denoting the wave speed (the `c` term in the wave equation). The `add_param` method of `ThornDef` exposes a parameter which can be set via parfile when running the simulation. The symbol returned by `add_param` is a SymPy symbol that can be used in expressions, like those returned by `decl`.

```py
spd = thorn.add_param("spd", default=1.0, desc="The wave speed")
```

Next, we will declare a function called `evolveWave` which evolves the `u` and `rho` fields. 

The `create_function` method on `ThornDef` returns a `ThornFunction` object. This object maintains a list of equations in SSA (static single assignment) format, meaning that each equation has a single addressable symbol on the left-hand side, and that each left-hand side must be unique throughout a single function. Equations are added to a `ThornFunction` via the `add_eqn` method.

Since the `u` and `rho` fields need to be set to a PDE solution, we will instead set `u_t` and `rho_t` (the corresponding RHSes) and allow ODESolvers to update our main fields:
```py
evo = thorn.create_function("evolveWave", ScheduleBin.Evolve)  # See the `ScheduleBin` enum for other possible bins.

evo.add_eqn(u_t, rho)  # From: del u / del t = rho
evo.add_eqn(rho_t, spd ** 2 * (D(u, l0, l0) + D(u, l1, l1)))  # From: del rho / del t = c^2 (del^2 u / del x^2 + del^2 u / del y^2)
```

The `D` function refers to a runtime finite difference taken with respect to a spatial coordinate. The first argument specifies a symbol, and the subsequent arguments give the spatial coordinates. In the Einstein Engine, indices use a binomial naming convention in which the first letter is either l (for "lower") or u (for "upper"), and any subsequent characters comprise the name of the symbol. For example, `la` and `ua` refer to the same symbol `a` used as an index in the lower or upper positions. Most indices are free symbols, but the special indices `l0`, `u0`, `l1`, etc. refer to the literal spatial indices 0, 1, and 2 (for x, y, and z). Accordingly, `D(u, l0, l0)` can be read as "the second derivative of u with respect to x", or `(del^2 u / del x^2)`. The DSL provides a few predeclared free indices for you, including `li`, `ui`, `lj`, etc.

A derivative may also be taken symbolically, at generation-time, with the `diff` method provided by SymPy.

We need to add one more function: `initWave`. This will initialize `u` and `rho` with sensible initial data:
```py
# Add some more parameters for determining the shape of the initial data.
from math import pi
kx = thorn.add_param("kx", default=pi / 20, desc="The wave number in the x-direction")
ky = thorn.add_param("ky", default=pi / 20, desc="The wave number in the y-direction")
amp = thorn.add_param("amp", default=10, desc="The amplitude")

# Obtain symbolic time and space coordinates.
t, x, y, z = thorn.mk_coords(with_time=True)

# Declare the initWave function.
init = thorn.create_function("initWave", ScheduleBin.Init)

# Get initial data for the wave analytically.
w = spd*sqrt(kx**2 + ky**2)  # c = w/k
rho_fun = amp*sin(kx * x) * sin(ky * y) * sin(w * t)
u_fun = rho_fun.diff(t)

# Set the u and rho fields.
init.add_eqn(rho, rho_fun)
init.add_eqn(u, u_fun)
```

Finally, generate the thorn:
```py
CppCarpetXWizard(thorn).generate_thorn()
```

## Full Wave Equation Recipe
```py
from EinsteinEngine import *  # Import symbols from the Einstein Engine DSL.
from math import pi

thorn = ThornDef("TestEinsteinEngine", "WaveEqn")

# Declare RHSes of u and rho. The empty list indicates that these are 0-dimensional tensor quantities (scalars).
u_t = thorn.decl("u_t", [])
rho_t = thorn.decl("rho_t", [])

# Declare u and rho, using the `rhs` kwarg to inform Einstein Engine of the corresponding RHSes.
u = thorn.decl("u", [], rhs=u_t)
rho = thorn.decl("rho", [], rhs=rho_t)

spd = thorn.add_param("spd", default=1.0, desc="The wave speed")
kx = thorn.add_param("kx", default=pi / 20, desc="The wave number in the x-direction")
ky = thorn.add_param("ky", default=pi / 20, desc="The wave number in the y-direction")
amp = thorn.add_param("amp", default=10, desc="The amplitude")

evo = thorn.create_function("evolveWave", ScheduleBin.Evolve)  # See the `ScheduleBin` enum for other possible bins.

evo.add_eqn(u_t, rho)  # From: del u / del t = rho
evo.add_eqn(rho_t, spd ** 2 * (D(u, l0, l0) + D(u, l1, l1)))  # From: del rho / del t = c^2 (del^2 u / del x^2 + del^2 u / del y^2)

# Obtain symbolic time and space coordinates.
t, x, y, z = thorn.mk_coords(with_time=True)

# Declare the initWave function.
init = thorn.create_function("initWave", ScheduleBin.Init)

# Get initial data for the wave analytically.
w = spd*sqrt(kx**2 + ky**2)  # c = w/k
rho_fun = amp*sin(kx * x) * sin(ky * y) * sin(w * t)
u_fun = rho_fun.diff(t)

# Set the u and rho fields.
init.add_eqn(rho, rho_fun)
init.add_eqn(u, u_fun)

thorn.bake()

CppCarpetXWizard(thorn).generate_thorn()
```