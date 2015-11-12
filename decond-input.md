Run the program `decond` without any argument will show the help message:

```
$ ./decond
usage: $ decond <trrfile> <logfile> <numFrameToRead> <-pa | -pm ...> [options]
options:
  -pa <topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]:
   read parameters from topology file. ignored when -pm is given

  -pm <molecule1> <charge1> <number1> [<molecule2> <charge2> <number2>...]:
   manually assign parameters for single-atom-molecule system

  -o <outfile>: output filename. default = corr.h5

  -skiptrr <skip>: skip=1 means no frames are skipped, which is default.
             skip=2 means reading every 2nd frame.

  -skipeng <skip>: skip=1 means no frames are skipped, which is default.
             skip=2 means reading every 2nd frame.

  -l <maxlag>: maximum time lag in frames. default = <numFrameToRead - 1>

  -sd: do spatial decomposition. default no sd.

  -ed <engtraj> <engtraj> ...: do energy decomposition. default no ed.

  -sbwidth <sBinWidth(nm)>: spatial-decomposition bin width. default = 0.01.
                            only meaningful when -sd is given.

  -ebwidth <eBinWidth(kcal/mol)>: energy-decomposition bin width. default = 0.1
                                  only meaningful when -ed is given.

  -d <numDomain_r> <numDomain_c>:
   manually assign the MPI decomposition pattern
```

Each option and argument is explained below.

The program takes two necessary positional arguments `<infile.trr>` and `<numFrameToRead>`, which are the input trajectory file and the number of frames to read, respectively.

The program then needs to know the topology of the system. There are two modes for this: topology automatic mode (`-pa`) and topology manual mode (`-pm`). They are mutually exclusive; only one can be given at a time. Each of them takes different set of arguments.

- **-pa** `<topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]`  
  In this mode, the program reads the topology file `<topfile.top>` for the number of molecules in the system and the mass and charge of each atom. `<molecule1>` is the name of the first molecule of which the velocity correlation is going to be calculated, and it must be consistent with one of the molecule names listed at the end of the `<topfile.top>`. `<start_index1>` is the starting _**atom index**_ of the first atom of `<molecule1>`; it can be obtained by looking at the `gro` file of the system. Multiple sets of `<molecule> <start_index>` pair can be given.

  Example:
  - `-pm topfile.top Na 1 Cl 11`: For the system composed of 10 NaCl (atoms 1 to 10 are Na, 11 to 20 are Cl)
  - `-pm topfile.top c4 1 ntf2 5401`: For the system composed of 216 [C4mim][NTf2] \(atoms 1 to 5400 are [C4mim], 5401 to 8640 are [NTf2])


- **-pm** *...work in progress...*