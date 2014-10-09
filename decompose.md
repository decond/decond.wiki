Simply run the program `decompose_mpi` without any argument will show the help message:

```
$ ./decompose_mpi
 usage: $ decompose_mpi <infile.trr> <numFrameToRead> <-pa | -pm ...> [options]
 options:
   -pa <topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]:
    read parameters from topology file. ignored when -pm is given

   -pm <molecule1> <charge1> <number1> [<molecule2> <charge2> <number2>...]:
    manually assign parameters for single-atom-molecule system

   -o <outfile>: output filename. default = corr.h5

   -s <skip>: skip=1 means no frames are skipped, which is default.
              skip=2 means reading every 2nd frame.

   -l <maxlag>: maximum time lag. default = <numFrameToRead - 1>

   -nosd: no spatial decomposition, do only one-two decomposition

   -r <rbinwidth(nm)>:
    spatial decomposition r-bin width. default = 0.01, ignored when -nosd is given

   -d <numDomain_r> <numDomain_c>:
    manually assign the MPI decomposition pattern
```

Each option and argument is explained below.

The program takes two necessary positional arguments `<infile.trr>` and `<numFrameToRead>`, which are the input trajectory file and the number of frames to read, respectively.

The program then needs to know the topology of the system. There are two modes for this: topology automatic mode (`-pa`) and topology manual mode (`-pm`). They are mutually exclusive; only one can be given at a time. Each of them takes different set of arguments.

- **-pm** `<topfile.top> <molecule1> <start_index1> [<molecule2> <start_index2>...]`  
  In this mode, the program reads the topology file `<topfile.top>` for the number of molecules in the system and the mass and charge of each atom. `<molecule1>` is the name of the molecule of which the velocity correlation is going to be calculated.

  Example:
  - `-pm topfile.top Na 1 Cl 11`
  - `-pm topfile.top c4 1 ntf2 11`


- **-pa**