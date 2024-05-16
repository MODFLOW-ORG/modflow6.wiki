# Introduction
This guide describes the parallel capabilities in MODFLOW. Because these capabilities have recently been developed, this will be a living document for now.

# Applicability
Parallel MODFLOW has been designed as a generic component that is targeted to be used for all hydrologic models in the MODFLOW 6 simulator. It is (near) feature complete: every package and formulation in the serial simulation is available in a parallel setup. The few exceptions to this rule will be documented here. The currently supported process models are GWF, GWT, and GWE.

## Parallel GWF
All packages and features supported, except for
* the GNC package on GWF-GWF exchanges that connects two models that are being run in parallel. A more convenient alternative is to set the XT3D option to improve the flow calculation at the interface.
* ...

## Parallel GWT
All packages and features supported, except for
* ...

## Parallel GWE
All packages and features supported, except for
* ...


# Installation
## Windows
A distribution for Windows (`win64par.zip`) is made available as part of the nightly build. It can be downloaded from [this page](https://github.com/MODFLOW-USGS/modflow6-nightly-build/releases). Alternatively, if your system administrator allows it, you can install WSL on your Windows machine and follow the instructions for Linux below.

## Linux, MacOS
For Linux and MacOS, you can build parallel MODFLOW yourself with the following recipe. It requires a modern fortran compiler (check the MODFLOW 6 github continuous integration workflows for supported compilers), a git client, and conda (or an alternative such as micromamba) installed.

### Cloning MODFLOW Resources from GitHub
First clone the GitHub repository for MODFLOW 6 to get the program source files

```
git clone https://github.com/MODFLOW-USGS/modflow6.git
```

### Installing the `mf6xtd` Conda Environment
Next, you will create a conda environment, called `mf6xtd`. This `mf6xtd` environment will have all of the software needed to compile serial and parallel versions of MODFLOW 6, and the Python packages needed to pre- and post-process MODFLOW models.

Create a an environment file that has the following contents and call it `mf6xtd_environment.yml`

```
name: mf6xtd

channels:
  - conda-forge

dependencies:
  - pkg-config
  - openmpi
  - gcc
  - gfortran
  - petsc
  - meson>=1.1.0
  - ninja
```

With this file, the `mf6xtd` environment will be created by executing the following command

```
conda env create -f mf6xtd_environment.yml
```

### Building MODFLOW

To build the parallel version of MODFLOW, activate the environment

```
conda activate mf6xtd
```

and run the following commands from a terminal

```
cd modflow6
meson setup builddir -Ddebug=false -Dparallel=true --prefix=$(pwd) --libdir=bin
meson install -C builddir
meson test --verbose --no-rebuild -C builddir
```

If everything is working properly, then the last command should show that the tests completed ok and without errors.

### Custom installations
The installation from sources in described in more detail in the [PARALLEL.md](https://github.com/MODFLOW-USGS/modflow6/blob/develop/PARALLEL.md) file.

# Getting started
There have been two classes on parallel MODFLOW in 2023. The presentation material and the exercises are a good starting point for running simulations with MODFLOW in parallel.

[1-Day parallel MODFLOW 6 class in Delft, Netherlands](https://github.com/mjr-deltares/parallel-modflow-dsd23)

[2-Day parallel MODFLOW 6 class in Lakewood, CO](https://github.com/jdhughes-usgs/parallel-modflow6-class)

Basic examples scripted in FloPy, mostly consisting of synthetic models, are part of the autotest suite of MODFLOW 6 and can be a useful reference. The parallel test cases follow the file pattern `test_par_*.py` and can be found in the folder [autotest](https://github.com/MODFLOW-USGS/modflow6/tree/develop/autotest)

# Limitations and Known issues
...

# Common errors and FAQs
...