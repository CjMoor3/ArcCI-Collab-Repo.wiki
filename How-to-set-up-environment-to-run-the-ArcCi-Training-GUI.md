# How to set up environment required to run the ArcCi Training GUI

The ArcCi Training GUI requires a certain set of packages installed on the users environment before the code will run properly. This page contains step by step instructions on how to set up the Python environment required for the ArcCi Training GUI.

**If you haven't already, we recommend having the git repository cloned in a directory of your choice**

## Step 1: Install Anaconda

The package manager we will be using to set up our environment is Anaconda, to install Anaconda go to [Anacondas website](https://www.anaconda.com/products/individual) and install the required installation file for your operating system. If you are having trouble installing Anaconda, [this website](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation) contains detailed installation instructions for Windows, MacOS, and Linux.

## Step 2: Set up environment

To start setting up the environment you will need the environment.yml file from the git repository. Once you have obtained the environment.yml file, open a conda prompt or terminal session and navigate to the directory containing the environment.yml file. Once you have navigated to the directory containing the environment.yml you can create the environment by running the following in your terminal session.

`conda env create -f environment.yml --name myEnvironmentName` 

If you plan on using and IDE such as Visual Studio Code, the environment should work from here, but if you would like to use the built in Jupyter Notebook, you will need to install the environment in to ipykernel. You can do this by running the following command.

`python -m ipykernel install --user --name myEnvironmentName --display-name "Python (myEnvironmentName)"`.

## Step 3: Extracting Cython

Some of the ArcCi Training GUI is coded in Cython, due to this you will need to extract the appropriate compiled Cython code. To extract the Cython code navigate to the environment/ directory, and then navigate to the folder for your respective operating system, currently there is only support for Windows and Linux based machines. Once in the directory for your respective operating system, move all of the contents in to the lib/ directory. For example if you are on Windows, you will navigate to environment/Windows/ and extract the contents from that directory to the lib/ directory.

And with that the required files to run the ArcCi Training GUI are in place, just start up your preferred IDE or Jupyter Notebook and run the .ipynb.