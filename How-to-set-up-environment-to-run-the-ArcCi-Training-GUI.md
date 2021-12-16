# How to set up environment required to run the ArcCi Training GUI

The ArcCi Training GUI requires a certain set of packages installed on the users environment before the code will run properly. This page contains step by step instructions on how to set up the Python environment required for the ArcCi Training GUI.

**If you haven't already, we recommend having the git repository cloned in a directory of your choice**

## Step 1: Install Anaconda

The package manager we will be using to set up our environment is Anaconda, to install Anaconda go to [Anacondas website](https://www.anaconda.com/products/individual) and install the required installation file for your operating system. If you are having trouble installing Anaconda, [this website](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html#regular-installation) contains detailed installation instructions for Windows, MacOS, and Linux.

## Step 2: Set up environment

To start setting up the environment you will need the environment.yml file from the git repository. Once you have obtained the environment.yml file, open a conda prompt or terminal session and navigate to the directory containing the environment.yml file. Once you have navigated to the directory containing the environment.yml you can create the environment by running `conda env create -f environment.yml --name myEnvironmentName` in your terminal session, and then install the environment in ipykernel by using the command `python -m ipykernel install --user --name myEnvironmentName --display-name "Python (myEnvironmentName)"`.

## Step 3: Compiling Cython

A small amount of the ArcCi Training GUIs code is in Cython, since Cython needs to be built, you will need to build the Cython code manually. To build the Cython code navigate to the lib directory in your cloned repository, once in the lib directory run the command `python setup.py build_ext --inplace`

And with that the ArcCi Training GUI has all of the dependencies it needs to run. From here you may launch the Jupyter notebook in your IDE of choice, and run it accordingly.