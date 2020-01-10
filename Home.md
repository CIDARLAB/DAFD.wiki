# Design Automation for Fluid Dynamics
DAFD is a design automation tool for microfluidic droplet generators that can suggest design parameters which will meet user-supplied desired generation rates and size. 

# Folder Structure
The code for DAFD is distributed in several folders based on their logical functions. We go over the various folders here.
* **root** - The root directory of the repository contains executable files for DAFD. _DAFD\_CMD.py_ is meant to be executed by a command line program and outputs results to the console. This program reads inputs from the file _cmd\_inputs.txt_ (as described in the README). _DAFD\_GUI.py_ produces a GUI application with which to use DAFD.
* **bin** - The bin folder contains secondary executable files. _DAFD\_Interface.py_ is called by _DAFD\_CMD.py_ and _DAFD\_GUI.py_ in order to delegate the processing tasks. _ForwardModelTester.py_ is a script used for gathering data on the accuracy of our forward models.
* **core\_logic** - The scripts here constitute the main logic of DAFD. _RegimeClassifier.py_ predicts the regime (dripping or jetting) of an inputted chip design. _Regressor.py_ predicts the droplet size and generation rate of an inputted chip design. _ForwardModel.py_ uses both _RegimeClassifier.py_ and _Regressor.py_ to predict regime, droplet size, and generation rate. _InterModel.py_ implements the reverse model in which a design is suggested to produce desired droplet size and generation rate.
* **helper\_scripts** - Here, we have experimental data, the DAFD logo, and _ModelHelper.py_, a script which loads and normalizes the experimental data for training.
* **model\_data** - This folder contains visualization scripts that we use for examining our models. The data visualized here can be produced from _bin/ForwardModelTester.py_. 
* **models** - The subfolders _forward\_models_ and _regime\_models_ contain scripts which train or load the models for use. 