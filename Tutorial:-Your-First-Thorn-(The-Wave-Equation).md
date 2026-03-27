# Introduction
This tutorial assumes you already have a working install of the Einstein Engine, and are aware of how to run a recipe file. If not, please consult [the README](../blob/master/README.md). 

First, let's begin with the smallest possible recipe. We'll just declare a thorn with no functionality and generate it:
```py
from EinsteinEngine import *  # Import symbols from the Einstein Engine DSL.

my_thorn = ThornDef(  # Declare our thorn.
    "MyFirstArrangement",  # The arrangement name.
    "MyFirstThorn"  # The thorn name.
)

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
We will begin by declaring our grid functions. Grid functions represent the values of a specific scalar or tensor quantity across the entire grid.

```py
thorn = ThornDef("TestEinsteinEngine", "WaveEqn")

# Declare RHSes of u and rho. The empty list indicates that these are 0-dimensional tensor quantities (scalars).
u_t = thorn.decl("u_t", [])
rho_t = thorn.decl("rho_t", [])

# Declare u and rho, using the `rhs` kwarg to inform Einstein Engine of the corresponding RHSes.
u = thorn.decl("u", [], rhs=u_t)
rho = thorn.decl("rho", [], rhs=rho_t)
```