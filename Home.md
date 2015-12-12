Overview
==========
Decond calculates the decomposed electrical conductivity of ionic systems by decomposing the [Green-Kubo formula](https://www.wikiwand.com/en/Green%E2%80%93Kubo_relations). The time correlation functions of velocities of ions needed by the formula is provided by molecular dynamics simulations (MD). Currently only the trajectories of [GROMACS](http://www.gromacs.org/) is supported.

Decond mainly consists of two parts:

1. A Fortran binary (`decond`) that reads in an MD trajectory and outputs the decomposed velocity correlation.
2. A Python script (`dec`) that reads in the decomposed velocity correlation and outputs various analysis results.

In addition, several Python scripts (plot-*.py) that demonstrate how to read and plot the analysis results are included. Users can create their own plotting scripts based on these examples.


Installing
==========
The general setup process is:

1. For the Fortran binary (`decond`):
    - Compile and install the customized XTC library, which is included in this repository at `fortran/lib/xdrfile-1.1.4-d`. ([[Details...|XTC Library]])
    - Compile and install the Parallel [HDF5 library](https://www.hdfgroup.org/HDF5/), if it is not available on your system already. ([[Details...|HDF5 library]])
    - Compile and install [FFTW library](http://www.fftw.org/), if it is not available on your system already.
    - Manually edit the file `fortran/Makefile` to suit your environment and then compile with `make`, `decond` should then be ready to use in the `bin` directory. ([[Details...|Makefile]])
2. For the Python script (`dec`):
    - Download and install [Anaconda Python Distribution](https://www.continuum.io/downloads). (remember to download the Python 3+ version)
    - Set the PYTHONPATH to include the decond package: `export PYTHONPATH=<decond_directory>/python:$PYTHONPATH`. The `dec` script should then be ready to use in the `bin` directory.

Using
==========
[[Decond Usage]]

Citing
==========
- [J. Chem. Phys. 141, 044126 (2014)](http://dx.doi.org/10.1063/1.4890741)
- [J. Chem. Phys. 141, 244507 (2014)](http://dx.doi.org/10.1063/1.4904382)

FAQ
==========
- [What is the difference between `<numFrameToRead>` and `<maxlag>` in `decond` arguments?](https://github.com/kmtu/decond/wiki/What-is-the-difference-between-numFrameToRead-and-maxlag%3F)