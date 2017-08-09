# Overview
The accuracy tests are how we determine if our methods will work on real data. The 2500 random data points that were used to train DAFD were created artificially.

## Data Generation
The chip parameters were random numbers in the following ranges.
* Orifice Size: 50-300
* Aspect Ratio: 1-3
* Width Ratio: 2-4
* Normalized Orifice Length: 1-9
* Normalized Oil Input Width: 2-4
* Normalized Water Input Width: 2-4
* Capillary Number: 0.02-0.2222,
* Flow Rate Ratio: 2-20

These random numbers were fed into the following two equations to get drop size and generation rate.

`Drop Size = (Orifice Size * Aspect Ratio * Width Ratio * Orifice Length * Water Input Width)/(Oil Input Width * Capillary Number * Flow Rate Ratio *10)`

`Generation Rate = ([Oil Input Width + Aspect Ratio + Width Ratio + Orifice Length + Water Input Width + Flow Rate Ratio] * Capillary Number * 5000) / (Orifice Size)`
 

## Validation
For all of our models, we tested 1000 points generated in the same way as the train data was generated as seen above. We fed the generation rate and drop size of these test points into the model to get a suggested chip parameter set. We can validate the results by running the chip parameter set through our drop size and generation rate equations and measuring the difference between the desired drop size and generation rate and the yielded drop size and generation rate.

This same validation can be done with the real data, but it will take much longer. We enter an arbitrary desired drop size and generation rate and run DAFD. We mill a chip with the chip parameters that DAFD outputs. Then, we can measure the observed drop size and generation rate and compare to our desired drop size and generation rate.

The results are logged as _|fr(x) - f(x)| / f(x)_ where f(x) is the model you are validating, x is the chip parameter set, and fr is the equation used to generate the data.