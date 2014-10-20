The standard output of `decompose` can be used to confirm the input and to estimate the execution time of the program.

One can estimate the necessary execution time before the program finishes, by terminating the running program and see the standard output. If enough time is given, the output should contain the following information:
```
 loop r =           1  of           48 , c =           1  of           54
 time for this loop (sec):  7.242703437805176E-002

 loop r =           2  of           48 , c =           1  of           54
 time for this loop (sec):  8.961510658264160E-002

 loop r =           3  of           48 , c =           1  of           54
 time for this loop (sec):  8.946895599365234E-002
```
It means the program will have to run 48 x 54 loops, and each loop takes about 0.09 seconds. Thus it is estimated that the program takes a total of 233 seconds to carry out the decomposition. Note that the time for reading and writing the data is not included.

