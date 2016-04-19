Decond provides a slightly customized version of [XTC Library](http://www.gromacs.org/Developer_Zone/Programming_Guide/XTC_Library) in `<Decond>/fortran/lib/xdrfile-1.1.4-d/`, which modifies the part of the library that are used in Decond so that it can read double-precision trr files.

### Installing
1. `cd <Decond>/fortran/lib/xdrfile-1.1.4-d`  
   `cd` to the directory of the customized XTC library

2. Configure
   ```
   ./configure --prefix=$HOME/local F77=ifort CC=icc CXX=icpc
   ```
   Please adjust the arguments of `prefix`, `F77`, `CC`, and `CXX` accordingly.  
   Hint: `./configure --help` would show all available options.  
   > For K Computer and FX10:
   > ```
   > ./configure --prefix=$HOME/local CC=fccpx CXX=FCCpx CFLAGS=-Kfast CXXFLAGS=-Kfast --host=sparc64-unknown-linux-gnu
   > ```

3. `make -j 8`  
   Compile XTC library with 8 cores (`-j 8` is not necessary but it makes the progress faster)

4. `make install`  
   Install the library to the prefix directory specified previously.

5. `make test 2> /dev/null`  
   Test the install; you should see `Testing basic xdrfile library: PASSED`.
   > This is an optional step. Skip this step when cross-compiling.

