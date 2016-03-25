The `decond` command has the following structure:
```
$ decond <mode arguments> <parameters> <optional arguments>
```
where `<mode arguments>` and `<parameters>` are necessary arguments.

Below lists all the available arguments:
```
Necessary arguments
==================================================================

Mode arguments (select only one of the modes and provide the corresponding arguments)
--------------------------------
-ec0 <trajectory.trr> <topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]:
     calculate the electrical conductivity with the system topology file provided

-ec1 <trajectory.trr> <molecule1> <charge1> <number1> [<molecule2> <charge2> <number2>...]:
     calculate the electrical conductivity with the molecule charges and numbers specified manually

-vsc <trajectory.xyz> <molecule1> <number1> [<molecule2> <number2>...]:
     calculate the viscosity

Parameters
--------------------------------
-T <temperature> or <GROMACS logfile>:
   either manually input the temperature value or provide a GROMACS logfile

-n <numFrameToRead>:
   the number of frames to read in the trajectory file


Optional arguments
==================================================================
-v: show version number

-o <outfile>: output filename. default = corr.h5

-l <maxlag>: maximum time lag in frames. default = <numFrameToRead - 1>

-skiptrj <skip>: skip=1 means no frames are skipped, which is default.
                 skip=2 means reading every 2nd frame.

-skipeng <skip>: skip=1 means no frames are skipped, which is default.
                 skip=2 means reading every 2nd frame.

-sd: do spatial decomposition.

-ed <engtraj> <engtraj> ...: do energy decomposition.

-sbwidth <sBinWidth(nm)>:
         spatial-decomposition bin width. default = 0.01.
         only meaningful when -sd is given.

-ebwidth <ebinwidth(kcal/mol)>:
         energy-decomposition bin width. default = 0.1
         only meaningful when -ed is given.

-d <num_domain_r> <num_domain_c>:
   manually assign the MPI decomposition pattern
```

## Mode arguments
The mode arguments tell `decond` which physical quantity to calculate and what the necessary parameters are. Only one mode should be given at a time. Each mode has a similar argument structure:
```
-mode <trajectory file> <arguments for 1st molecule> [arguments for 2nd molecule] ...
```

- In `ec0` mode, `decond` reads the number of molecules in the system and the mass and charge of each atom from the given topology file automatically.

- In `ec1` mode, `decond` reads the number of molecules and the charges from the user input with the assumption that the ions are all monoatomic ions.

- In `vsc` mode, `decond` reads the arguments in a similar way as `ec1` with the difference that no charges are needed.

### Note:
- `<molecule1>` is the name of the first molecule of which the correlation is going to be calculated, and it must be consistent with one of the molecule names listed at the end of `<topfile.top>` in `ec0` mode.

- `<start_index1>` in `ec0` mode is the starting _**atom index**_ of the first atom of `<molecule1>`; it can be obtained by looking at the `gro` file of the system.

- Currently, `ec0` and `ec1` support only `trr` trajectory file and `vsc` supports only [`xyz`](http://www.ks.uiuc.edu/Research/vmd/plugins/molfile/xyzplugin.html) trajectory file.

### Example:
- `-ec0 trrfile.trr topfile.top Na 1 Cl 11`:  
   For a system composed of 10 NaCl (atoms 1 to 10 are Na, 11 to 20 are Cl)

- `-ec0 trrfile.trr topfile.top c4 1 ntf2 5401`:  
   For a system composed of 216 [C4mim][NTf2] \(atoms 1 to 5400 are [C4mim], 5401 to 8640 are [NTf2])

- `-ec1 trrfile.trr Na 1 10 Cl -1 10`:  
   For a system composed of 10 NaCl

- `-ec1 trrfile.trr c4 1 216 ntf2 -1 216`:  
   For a system composed of 216 [C4mim][NTf2] with its trajectory being transformed to the **center-of-mass trajectory**.

- `-vsc xyzfile.xyz LJ 1000`:  
   For a system of 1000 LJ particles

## Parameters
Parameters should already be quite self-explanatory in the argument list.

## Optional arguments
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