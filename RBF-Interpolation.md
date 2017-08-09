# Overview
RBF multiquadric interpolation from [scipy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.Rbf.html) is the type of model we fit to the data. RBF interpolation was chosen because it works quickly with multiple variables.

## Fitting the interpolation model.

First, the entire data-set must be min-max normalized to prevent scaling errors between parameters. We then make two interpolation models. We fit one to the chip parameters versus generation rate and the other to the chip parameters versus droplet size. Now, we have two functions. For a chip parameter set _i_ we have a function _f(i)_ which produces droplet generation rates and a function _g(i)_ which produces droplet size. 

## Returning Chip Design Parameters
The user inputs a generation rate _r_ and a droplet size _s_. These inputs are min-max normalized. We make an error function _e(i) = |f(i)-r| + |g(i)-s|_. First, find a real data point chip design parameters _a_ that has a minimal _e(a)_, given that _f(a)_ is the real data point's droplet generation rate (normalized but not interpolated) and _g(a)_ is the real data point's droplet size. This real point _a_ is our closest real point.

For each chip parameter _p_, check if the user put constraints on that _p_. If they did, assign a new value to your start set _t_ so that _t[p]_ is equal to the center value of the given constraint range. For every _p_ that had no constraints, assign _t[p] = a[p]_ where _a_ was our closest real point from before.

Now, beginning your search at _t_, find a chip parameter set _i_ such that _e(i)_ is minimized.

Now, denormalize the _i_ so that _i_ is back to its original scaling.
