# Usage
To start the program, use the following command in console.

`python3 DAFD_GUI.py`

This program reads from a file called MicroFluidics_Random.csv to build the interpolation models. This is currently simulated data, so the results can not be used in actual chip design.

Once we have collected and validated the real data though, the GUI will work exactly the same.

## Constraints
At the top of the GUI, there is a list of input boxes for each chip design parameter.

If one of your chip design parameters need to be a certain value, simply enter in that number next to the entry in the box.

If one of your chip design parameters needs to be in a certain range, enter the start of the range followed by a "-" followed by the end of the range.

## Desired Values
Enter in your desired droplet generation rate and droplet diameter. Note that you can leave one of these inputs blank if you do not care about it's value. For instance, if you want droplets with diameter of 100 micrometers produced at any rate, put 100 in the droplet size input box and nothing in the generation rate input box. 

## Outputs
Once you run DAFD, your suggested chip parameters should appear at the bottom of the GUI.