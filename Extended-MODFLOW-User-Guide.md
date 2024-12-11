# Introduction
This guide describes how to obtain and run the extended version of MODFLOW 6 to utilize the advanced capabilities that have become available:

* Parallel Computing
* NetCDF4 I/O

The extended edition is a true extension in that it provides these extra features and still contains all functionality available in the standard executable. Any simulation input configuration that is valid for standard MODFLOW 6 is compatible with this extended version. Reversely, any simulation set up to be run in parallel, can be run with the standard executable.

# Installation
The extended edition is a separate executable that, together with 3rd-party dependencies, is used in place of the standard MODFLOW executable. It can be either downloaded or built from sources, depending on the target OS and the available software environment. There are three major external dependencies to the program that need to be available on the system: 
* MPI library for communication between the processes
* PETSc library (https://petsc.org/release/) for the parallel iterative solution
* NetCDF library for array-oriented scientific data, including the NetCDF Fortran API

## Windows
A distribution for Windows (`win64ext.zip`) is made available as part of the nightly build. It can be downloaded from [this page](https://github.com/MODFLOW-USGS/modflow6-nightly-build/releases). Alternatively, if your system administrator allows it, you can install WSL on your Windows machine and follow the instructions for Linux below.

## Linux, MacOS
For Linux and MacOS, you can build Extended MODFLOW yourself with the following recipe. It requires a modern fortran compiler (check the MODFLOW 6 github continuous integration workflows for supported compilers), a git client, and conda (or an alternative such as micromamba) installed.

### Cloning MODFLOW Resources from GitHub
First clone the GitHub repository for MODFLOW 6 to get the program source files

```
git clone https://github.com/MODFLOW-USGS/modflow6.git
```

### Installing the `mf6xtd` Conda Environment
Next, you will create a conda environment, called `mf6xtd`. This `mf6xtd` environment will have all of the software needed to compile serial and extended versions of MODFLOW 6. Here it is assumed that you have `conda` installed on your system, but the instruction for alternatives such as `micromamba` or `miniconda ` are equivalent.

Create an environment file that has the following contents and call it, e.g., `mf6xtd_environment.yml`

```
name: mf6xtd

channels:
  - conda-forge

dependencies:
  - pkg-config
  - openmpi
  - libnetcdf
  - netcdf-fortran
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

To build the extended version of MODFLOW, activate the environment

```
conda activate mf6xtd
```

and run the following commands from a terminal

```
cd modflow6
meson setup builddir -Ddebug=false -Dextended=true --prefix=$(pwd) --libdir=bin
meson install -C builddir
meson test --verbose --no-rebuild -C builddir
```

If everything is working properly, then the last command should show that the tests completed ok and without errors.

### Custom installations
The installation from sources in described in more detail in the [PARALLEL.md](https://github.com/MODFLOW-USGS/modflow6/blob/develop/PARALLEL.md) file.

# Getting started with Parallel MODFLOW

## Setting up the model

## Running the program

The following command runs MODFLOW in parallel on 8 cores
```
mpiexec -np 8 mf6 -p
```

## Postprocessing results

# Other Resources
## Courses
Recent classes on MODFLOW 6 have included many of the new features that come with the extended edition of the software. The presentation material and the exercises are a good starting point for learning how to include the advanced functionality of the extended edition into your simulations.

* Sep '24:  [5-day class Advanced Modeling of Groundwater Flow (GW3099) in Boise, ID](https://github.com/jdhughes-usgs/GW3099-2024) - **NetCDF, Parallel**

* May '24: [2-Day MODFLOW 6 and FloPy class at the 2024 MODFLOW and More Conference in Princeton, NJ](https://github.com/langevin-usgs/modflow-training-princeton2024) - **NetCDF, Parallel**

* Nov '23: [1-Day parallel MODFLOW 6 class in Delft, Netherlands](https://github.com/mjr-deltares/parallel-modflow-dsd23) - **Parallel**

* Jul '23: [2-Day parallel MODFLOW 6 class in Lakewood, CO](https://github.com/jdhughes-usgs/parallel-modflow6-class) - **Parallel**

## Autotests
Basic examples scripted in FloPy, mostly consisting of synthetic models, are part of the autotest suite of MODFLOW 6 and can be a useful reference. The parallel test cases follow the file pattern `test_par_*.py`, the NetCDF test cases `test_netcdf_*.py`, both can be found in the folder [autotest](https://github.com/MODFLOW-USGS/modflow6/tree/develop/autotest)


# Limitations and Known issues
## Parallel MODFLOW
Parallel MODFLOW has been designed as a generic component that is targeted to be used for all hydrologic models in the MODFLOW 6 simulator. It is (near) feature complete: every package and formulation in the serial simulation is available in a parallel setup. The few exceptions to this rule will be documented here. The currently supported process models are GWF, GWT, and GWE.

### Limitations
* The parallelization is based on a domain-decomposition: the simulated domain can be split over multiple models and run in parallel. It is not possible to run multiple instances of a model type on the same spatial domain in parallel. This would be the case when simulating the transport of multiple species on the same domain, for example.

### Known Issues
* The GNC package on GWF-GWF exchanges that connects two models that are being run in parallel is not supported. A more convenient alternative is to set the XT3D option to improve the flow calculation at the interface.
* The mover package in the GWT-GWT exchange (MVT) to move solute between models is not yet supported.
* The mover package in the GWE-GWE exchange (MVE) to move energy between models is not yet supported.
* ...

## NetCDF4 I/O
* ...
# Common errors and FAQs
...