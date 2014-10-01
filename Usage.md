Simply run the program without any argument will show you the usage of this program.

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