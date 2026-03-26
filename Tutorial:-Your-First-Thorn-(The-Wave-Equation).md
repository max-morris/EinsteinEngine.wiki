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

For the purposes of formulating this numerically, we will call the state of the field at the current timestep `u`, and the state of the field at the previous timestep `v`. Thus, when determining the state of `u` at a given timestep, we need to solve:

```
del^2 u / del t^2 = c^2 (del^2 v / del x^2 + del^2 v / del y^2)
```

