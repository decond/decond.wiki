## Note: This page is outdated and not maintained anymore. Please refer to the [Wiki homepage](https://github.com/decond/decond/wiki#installing) for updated information about how to install Decond.

Here is a step-by-step setup instruction. Assume the downloaded release file is `v0.3.0.tar.gz`, and it is downloaded to $HOME, which is also the current directory. 

1. `tar -zxvf v0.3.0.tar.gz`  
   untar the file to the current directory. You would see a new directory `decond-0.3.0/` appears.  

   ##### Compile and install the XTC library

2. `cd $HOME/decond-0.3.0/fortran/lib/xdrfile-1.1.1-d`  
   cd to the directory of the customized XTC library

3. `./configure --prefix=$HOME/local/xdrfile-1.1.1-d F77=ifort CC=icc CXX=icpc`  
   hint: `./configure --help` would show you the available options  
   for FX10: `./configure --prefix=$HOME/(destination dir) CC=fccpx CXX=FCCpx CFLAGS=-Kfast CXXFLAGS=-Kfast --host=sparc64-unknown-linux-gnu`

4. `make -j 8`  
   compile XTC library with 8 cores (`-j 8` is not necessary but it makes the process faster)

5. `make install`  
   install the library to the prefix directory assigned previously

6. `make test 2> /dev/null`  
   test the install; you should see `Testing basic xdrfile library: PASSED`

   ##### Compile and install the HDF5 library and tools

7. Source can be downloaded from [here](http://www.hdfgroup.org/HDF5/release/obtainsrc.html).

8. Please compile the parallel version, we need `h5pfc` (_more instructions working in progress..._)

   ##### Compile the decond program

9. `cd $HOME/decond-0.3.0/fortran/`

10. Modify the `Makefile` accordingly to assign which compiler to use, tell the compiler where to find the libraries, and where to find the `h5pfc` compiler.

11. `make`  
   compile the decond program.

   ##### Download and install Anaconda (Python distribution)
12. Download [Anaconda](http://continuum.io/downloads#34) and follow the instructions on that page; remember to download the version of Python 3+.


Hopefully everything is fine. A symbolic link to the decond binary `decompose_mpi` can be found in `$HOME/decond-0.3.0/bin`.