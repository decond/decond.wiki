The Fortran binary `decond` and the Python script `dec` writes out and reads in the correlation data in HDF5 format, respectively. Since `decond` utilizes MPI technique, [PHDF5](https://www.hdfgroup.org/HDF5/PHDF5/) library (Parallel HDF5) is needed. Many supercomputers have built-in PHDF5 support, users do not need to install it by themselves. For Python, [Anaconda](https://www.continuum.io/downloads) is recommended in which the [h5py](http://www.h5py.org/) library is already included.

If the server does not have PHDF5 installed already, users have to install it. One can test if PHDF5 is available by typing `h5pfc --version`. If it says `h5pfc: command not found`, it is likely that PHDF5 is not installed in the current environment.

### Installing
1. Download the [HDF5 source](http://www.hdfgroup.org/HDF5/release/obtainsrc.html).

2. Extract the downloaded file and `cd` to the directory.

3. Configure
   ```
   ./configure --prefix=$HOME/local --enable-fortran --enable-hl --enable-parallel CC=mpiicc FC=mpiifort
   ```
   Please adjust the arguments of `prefix`, `CC`, and `FC` accordingly. Note that `CC` and `FC` must be MPI compilers.

4. `make -j 8`  
   Compile PHDF5 library with 8 cores (`-j 8` is not necessary but it makes the progress faster)

5. `make install`  
   Install the library to the prefix directory specified previously.

6. One should now see `h5pfc` in the directory `<prefix>/bin/`, where `<prefix>` is the prefix directory.