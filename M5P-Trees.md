# Overview
M5P trees were an older concept that I came up with that are less accurate than the interpolation methods. Still, they scored better on single optimization (attempting to return only droplet size or only droplet rate), so I decided to keep them in the repo.

M5P trees are decision trees that have a linear equation for each leaf that is fit to the data points within the leaf instead of a single value.

No data in this method is normalized.

## Making the Trees
The trees are made in R. In the folder `M5P_outputs/`, use the commands `Rscript M5P_rate_output.r > generation_rate.tree` and `Rscript M5P_size_output.r > droplet_size.tree`

## Traversing the Trees 
The user inputs a generation rate _r_ and a droplet size _s_. We first find the real data point _a_ that is closest to our desired values by minimizing _|a[rate] - r| + |a[size] - s|_. Then, we follow _a_ down our regression trees to get two linear equations: _f_ for the generation rate and _g_ for the droplet size. Note that we only use the slopes of the linear equation returned from the tree. We force the line to intersect with the real data point by changing the constant (b in y=mx+b).

## Solving the Linear Equations
We declare a set dv that contains the change to every chip parameter _p_ necessary to solve the linear equations. In other words, dv is constrained to _f(a+dv) = r_ and _g(a+dv) = s_. Now, we find the optimal dv so that _|dv[p0] / standard deviation of p0| + |dv[p1] / standard deviation of p1| + ... + |dv[p8] / standard deviation of p8|_ (the normalized change of the variables) is minimized.

We return _a[p] + dv[p]_ for every _p_.