The Fortran binary `decond` utilizes FFTW3 library to speed up the calculation when only ionic species decomposition is involved (*i.e.* no decomposition of space, energy, ... etc.). FFTW3 is widely available in many supercomputers, users do not need to install it by themselves most of the time. In case one wants to install it manually, below shows the procedure.

### Installing
1. Download the [FFTW3 library](http://www.fftw.org/download.html).

2. Extract and `cd` to the directory.

3. Actually, there is nothing special in the installing process of FFTW3.  
   Simply configure it with
   ```
   ./configure --prefix=$HOME/local CC=icc F77=ifort
   ```
   would be sufficient. Please refer to the [official document](http://www.fftw.org/doc/Installation-on-Unix.html) for more details.

4. Finally, `make` and `make install`


