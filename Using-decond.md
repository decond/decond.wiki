`decond` accepts the following arguments:

```
$ decond <trrfile> <logfile> <numFrameToRead> <-pa | -pm ...> [options]
options:
  -pa <topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]:
   read charges automatically from topology file. ignored when -pm is given

  -pm <molecule1> <charge1> <number1> [<molecule2> <charge2> <number2>...]:
   manually assign charges for single-atom-molecule system

  -o <outfile>: output filename. default = corr.c5

  -l <maxlag>: maximum time lag in frames. default = <numFrameToRead - 1>

  -skiptrr <skip>: skip every <skip>th frame when reading trr.
                   skip=1 means no frames are skipped, which is default.
                   skip=2 means reading every 2nd frame.

  -skipeng <skip>: skip every <skip>th frame when reading energy trajectory.
                   skip=1 means no frames are skipped, which is default.
                   skip=2 means reading every 2nd frame.

  -sd: do spatial decomposition if this flag is given. default no sd.

  -ed <engtraj> <engtraj> ...:
   do energy decomposition with the given energy trajectories. default no ed.

  -sbwidth <sBinWidth(nm)>: spatial-decomposition bin width. default = 0.01.
                            only meaningful when -sd is given.

  -ebwidth <eBinWidth(kcal/mol)>: energy-decomposition bin width. default = 0.1
                                  only meaningful when -ed is given.

  -d <numDomain_r> <numDomain_c>:
   manually assign the MPI decomposition pattern
```

### Necessary positional arguments
`decond` takes three necessary positional arguments `<trrfile>`, `<logfile>` and `<numFrameToRead>`, which are the MD trajectory file, GROMACS log file, and the number of frames to read, respectively. They are followed by the last set of necessary arguments, which must be either `-pa ...` or `-pm ...`.

`-pa` and `-pm` are the two modes for `decond` to read the topology and charges of the system. `-pa` means automatic mode; in such a mode, `decond` reads the topology and charges from the given topology file automatically. `-pm` means manual mode, which makes `decond` read only the charges from the user input commands with the assumption that the ions are all monoatomic ions. They are mutually exclusive; only one can be given at a time. Each of them takes different set of arguments.

- **-pa** `<topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]`  
  * In this mode, the program reads the topology file `<topfile.top>` for the number of molecules in the system and the mass and charge of each atom.  
  * `<molecule1>` is the name of the first molecule of which the velocity correlation is going to be calculated, and it must be consistent with one of the molecule names listed at the end of `<topfile.top>`.  
  * `<start_index1>` is the starting _**atom index**_ of the first atom of `<molecule1>`; it can be obtained by looking at the `gro` file of the system.
  * Multiple sets of `<molecule> <start_index>` pair can be given.

  Example:
  - `-pa topfile.top Na 1 Cl 11`: For a system composed of 10 NaCl (atoms 1 to 10 are Na, 11 to 20 are Cl)
  - `-pa topfile.top c4 1 ntf2 5401`: For a system composed of 216 [C4mim][NTf2] \(atoms 1 to 5400 are [C4mim], 5401 to 8640 are [NTf2])

- **-pm** `<molecule1> <charge1> <number1> [<molecule2> <charge2> <number2>...]`  
  * In this mode, users specify the molecule names, charges, and the number of molecules for each molecule type.

  Example:
  * `-pm topfile.top Na 1 10 Cl -1 10`: For a system composed of 10 NaCl
  * `-pm topfile.top c4 1 216 ntf2 -1 216`: For a system composed of 216 [C4mim][NTf2] with its trajectory being transformed to the **center-of-mass trajectory**.


### Optional arguments
`decond` also accepts several optional arguments, which are explained below.
- **-o** `<outfile>`  
  One can choose whatever output filename. Default is `corr.c5`. Note that `decond` will refuse to overwrite any existing HDF5 data file. Therefore when running `decond` for multiple times in the same directory, one has to either rename the old file first or use this option to change the output filename.

- **-l** `<maxlag>`  
  This option sets the maximum time lag to `<maxlag>` in the unit of simulation frames. Default is `<numFrameToRead> - 1`. The `<maxlag>` controls the integration upper limit of Eq. (1) in the [paper][Tu2014]:  
  ![Imgur](./assets/tu2014-eq1.png)  
  Theoretically, `<maxlag>` should be infinity. Practically, we cannot afford to do such a long integration, and thus a finite `<maxlag>` is used. The `<maxlag>` has a critical impact on the program running time. Setting it to a low value speeds up the program, but may make the results deviate from the theoretical value significantly. Therefore it is better to set `<maxlag>` as large as possible.

- **-skiptrr** `<skip>`  
  When `<skip>` is set to _N_, trr file will be read every _N_th frame.  
  Example:  
  * skip=1 means no frames are skipped, which is default.
  * skip=3 means reading every 3rd frame. That is frame 3, 6, 9, ...

- **-skipeng** `<skip>`  
  Similar to `-skiptrr` but the `<skip>` is set for reading the energy trajectory files.

- **-sd**  
  By default `decond` only performs the ionic species decomposition. If this option is given, spatial decomposition will also be performed.

- **-ed** `<engtraj.h5> <engtraj.h5> ...`  
  By default `decond` only performs the ionic species decomposition. If this option is given, energy decomposition will also be performed. Note that one needs to provide the [[energy trajectories|Energy trajectory]] after the option.

- **-sbwidth** `<sBinWidth(nm)>`  
  The histogram bin size for the spatial dimension. Default is 0.01 nm. It is ignored when `-sd` is not given.

- **-ebwidth** `<eBinWidth(kcal/mol)>`  
  The histogram bin size for the energy decomposition. Default is 0.1 kcal/mol. It is ignored when `-ed` is not given.

- **-d** `<numDomain_r> <numDomain_c>`  
  Manually assign the MPI domain decomposition pattern. By default the value is set to `-d 0 0`, which means the program will determine the pattern automatically. The default should be sufficient to use. The performance may improve slightly if this option is adjusted to some "good values". To know what are good values, please read the [[Parallel scheme]] of `decond`.

[Tu2014]: http://dx.doi.org/10.1063/1.4890741