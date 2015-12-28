Overview
==========
Decond calculates the decomposed electrical conductivity of ionic systems by decomposing the [Green-Kubo formula](https://www.wikiwand.com/en/Green%E2%80%93Kubo_relations), as described in [J. Chem. Phys. 141, 044126 (2014)][Tu2014]. The time correlation functions of velocities of ions needed by the formula is provided by molecular dynamics simulations (MD). Currently only the trajectories from [GROMACS](http://www.gromacs.org/) are supported.

The Decond package mainly consists of two parts:

1. A Fortran binary (`decond`) that reads in an MD trajectory and outputs the decomposed velocity correlation.
2. A Python script (`dec`) that reads in the decomposed velocity correlation and outputs the analysis results.

In addition, several Python scripts that demonstrate how to read and plot the analysis results are included in the `python/plot/` directory. Users can create their own plotting scripts based on these examples.

> Throughout the wiki, "decond" will refer to the Fortran binary `decond`, while "Decond" will refer to the whole Decond project including `decond` and `dec`.


Installing
==========
### Download the package
Download the latest Decond from https://github.com/decond/decond/releases and extract the files to the directory where you want Decond to be installed, let's call the directory `<Decond>`. For example,
```
wget https://github.com/decond/decond/archive/v0.4.2.tar.gz
tar -zxvf v0.4.2
mv decond-0.4.2/* <Decond>/
```
> Note that `<Decond>` should be replaced with the real directory path that the user chose, such as `$HOME/Decond`.

Or if you know [Git](https://git-scm.com/), you can simply run `git clone` to clone the whole repository to `<Decond>`.
```shell
git clone https://github.com/decond/decond.git <Decond>
```


### Compile the Fortran binary `decond`
1. Prepare the dependent libraries
   - Customized XTC library  
     It is included at `<Decond>/fortran/lib/xdrfile-1.1.4-d`. ([[Details...|XTC Library]])

   - Parallel [HDF5 library](https://www.hdfgroup.org/HDF5/)  
     It may already be available on your system. ([[Details...|HDF5 library]])

   - [FFTW library](http://www.fftw.org/)  
     It may already be available on your system. ([[Details...|FFTW library]])

2. Manually edit the file `<Decond>/fortran/Makefile` to suit your environment ([[Details...|Makefile]]) and compile with `make`
   ```
   cd <Decond>/fortran
   make
   ```
   `decond` should then be ready to use in the `<Decond>/bin` directory.


### Prepare Python environment for `dec`
1. The easiest way is to download and install [Anaconda Python Distribution](https://www.continuum.io/downloads). (Remember to download the Python 3+ version.) Alternatively, one can install [Python 3](https://www.python.org/downloads/), [SciPy](http://www.scipy.org/), and [h5py](http://www.h5py.org/) on one's own. Not an easy task, though.

2. Set the environment variable `PYTHONPATH=<decond>/python:$PYTHONPATH` to let the Decond Python package searchable in Python. To make it be set automatically in the future, add the following line to `~/.bashrc`:
   ```shell
   export PYTHONPATH=<Decond>/python:$PYTHONPATH
   ```

3. To use `dec` more conveniently, one can set `dec` in the `PATH` by adding the following line to `~/.bashrc`:
   ```shell
   export PATH=<Decond>/bin:$PATH
   ```

   Then `dec` can simply be run by
   ```shell
   dec -h
   ```
   > `-h` means to show the help message of `dec`, which is used simply for testing purposes here

   Alternatively, without setting the `PATH`, one should run `dec` by its full path
   ```shell
   <Decond>/bin/dec -h
   ```
   or if Python 3 is not in the `PATH`,
   ```shell
   python3 <Decond>/bin/dec -h
   ```


Using
==========
### Prepare MD files
Before running `decond`, one needs to prepare the necessary MD files for input. Currently, only MD files from GROMACS are supported.

- Trajectory  
  `decond` reads GROMACS `.trr` file for both positions and velocities. So don't forget to set both [nstxout][mdp_out] and [nstvout][mdp_out] when generating trajectories. Please refer to the paper [\[1\]][Tu2014] and [\[2\]][Tu2014a] for the details of MD procedures.

[mdp_out]: http://manual.gromacs.org/online/mdp_opt.html#out

- Log file  
  `decond` reads `.log` file just for the system temperature, which will be recorded in the output for `dec` to calculate the conductivity.

- Topology _(optional for monoatomic ionic systems)_  
  `decond` reads the topology file for the ion charges and for calculating the center of mass of each ion molecule. If the ionic system only consists of monoatomic ions (*e.g.* NaCl), one can choose not to use the topology file but manually specify the charges and indexes of ions, instead.
 
  If the topology file is "self-content" (without using any `#include` directive), it can be fed to `decond` directly. Otherwise, users have to preprocess the topology file with `cpp`, first. For example:
  ```
  cpp topology.top topology.cpp.top
  ```
  It is because `decond` only reads the given topology file stupidly without following any `#include` directive. Since it does no harm to preprocess an already "self-content" topology, it may be wise to run `cpp` first for all topology files anyhow.

  > `cpp` stands for [C Preprocessor](https://gcc.gnu.org/onlinedocs/cpp/)


### Run `decond`
When the input MD files are ready, one can start to run `decond`. `decond` reads in the MD files and outputs the [[decomposed correlation data|Correlation data file (corr.c5)]]. 

1. Input  
   The syntax for `decond` command is
   ```
   decond <trrfile> <logfile> <numFrameToRead> <-pa pa_options... | -pm pm_options...> [options..]
   ```
   Please read [[Using decond]] for details about the input options of `decond`.

2. Output  
   - The default output filename of `decond` is `corr.c5`, which can be changed via the `-o <filename>` option. Please read [[Correlation data file (corr.c5)]] for details about the format of `corr.c5`.

   - `decond` also prints information to standard output for users to validate their input data and to estimate the program running time. Please read [[decond standard output]] for details.


### Analyze with `dec`
`corr.c5` contains the decomposed velocity correlation data, which have to be processed by `dec` to give the decomposed electrical conductivities. The default output name for the resulting processed file is `decond.d5`. Please read [[Processed correlation data file (decond.d5)]] for the data format of `decond.d5`.

One has to use `dec` with the five subcommands: `new`, `add`, `fit`, `window`, and `report`. Except `report`, all the other commands essentially read in `corr.c5` and/or `decond.d5` files and then output new `decond.d5` file. Please read [[Using dec]] for the usage of each command, or click any of the commands below:

- [`dec new`](Using dec#new): new decond analysis from `corr.c5` data
- [`dec add`](Using dec#add): add `corr.c5` data to existing `decond.d5`
- [`dec fit`](Using dec#fit): change fit ranges of existing `decond.d5`
- [`dec window`](Using dec#window): change binning window of existing `decond.d5`
- [`dec report`](Using dec#report): show an overall report to standard output


### Visualize results
The data in `decond.d5` can be visualized in several ways.

1. Since `decond.d5` is just an HDF5 file, users can read and manipulate the HDF5 data through any [HDF5 tools](https://www.hdfgroup.org/products/hdf5_tools/toolsbycat.html) or programming interfaces ([C, C++, Fortran](https://www.hdfgroup.org/HDF5/doc/RM/RM_H5Front.html), [Java](https://www.hdfgroup.org/products/java/JNI/jhi5/index.html), or [Python](http://www.h5py.org/) ... etc.) they like. Thus plot the data with any tool that the users are familiar with.

2. If the users are not familiar with HDF5 format, they can choose to use the Python plotting scripts that are included in Decond. Currently, the following scripts are included in the [`<Decond>/python/plot/`](https://github.com/decond/decond/tree/master/python/plot) directory:
   * [`plot-corr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-corr.py):  
     plots [`/nCorr`](Correlation-data-file-(corr.c5)#explaining-the-datasets) data, that is Fig. 2 of the paper [\[1\]][Tu2014].

   * [`plot-rdf-D-ecdec.py`](https://github.com/decond/decond/blob/master/python/plot/plot-rdf-D-ecdec.py):  
     plots Fig. 1 of the paper [\[1\]][Tu2014].

   * [`plot-sdcorr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-sdcorr.py):  
     plots [`/spatialDec/decCorr`](Correlation-data-file-(corr.c5)#explaining-the-datasets), that is Fig. 3 of the paper [\[2\]][Tu2014a].

   * [`plot-edf-D-ecdec.py`](https://github.com/decond/decond/blob/master/python/plot/plot-edf-D-ecdec.py):  
     plots the figure that is similar to Fig. 1 in the paper [\[1\]][Tu2014] but with energy decomposition.

   * [`plot-edcorr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-edcorr.py):  
     plots [`/energyDec/decCorr`](Correlation-data-file-(corr.c5)#explaining-the-datasets), that is the figure similar to Fig. 3 in the paper [\[2\]][Tu2014a] but with energy decomposition.

   Users are suggested to use these scripts (`plot-*.py`) with the following steps:

   1. Read the help message and check the available options for the script  
      ```
      plot-*.py -h
      ```

   2. Provide the appropriate data file and plot the figure with the default settings 
      ```
      plot-*.py <corr.c5 or decond.d5>
      ```
      The output `.eps` files at this stage may look weird, users have to do some customization in the next step.

   3. Examine the output `.eps` files to have an idea about the data ranges and then modify the plotting script accordingly. In the script, a code block has been marked for the user, for example, at line 20 of [`plot-corr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-corr.py#L20):  
      ```python
      # ======= basic customization ==========
      if (args.custom):
          label = ['cation', 'anion']
          color = ['b', 'g', 'b', 'r', 'g']
          xmax = 3
      # ======================================
      ``` 
      This block is the starting place for the users to do some basic customization, such as the plotting label, color, and axis range. The scripts utilize the Python package [Matplotlib](http://matplotlib.org/). Thus users may do more advanced modification by referring to the [Matplotlib documents](http://matplotlib.org/devdocs/contents.html).

   4. After the customization, run the script again with the option `-c`, which tells the script to plot the data with the conditions provided in the `# ======= basic customization ==========` code block
      ```
      plot-*.py <corr.c5 or decond.d5> -c
      ```


Tutorial
==========


Citing
==========
Please cite the work with the following publications:  
\[1\] [J. Chem. Phys. 141, 044126 (2014)][Tu2014]  
\[2\] [J. Chem. Phys. 141, 244507 (2014)][Tu2014a]


[Tu2014]: http://dx.doi.org/10.1063/1.4890741
[Tu2014a]: http://dx.doi.org/10.1063/1.4904382