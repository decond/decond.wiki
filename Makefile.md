Currently, users have to manually modify the [Makefile](https://github.com/decond/decond/blob/master/fortran/Makefile) at `<Decond>/fortran/Makefile` for compiling `decond`. One can read the [Make manual](https://www.gnu.org/software/make/manual/) for thorough understanding of the Makefile syntax. Basically, users only have to modify the top section of the Makefile marked as "Basic modification":

```Makefile
# ===== Basic modification =====
# Hopefully it will be enough by just modifying this block

# MPI Fortran compiler, use h5pfc if available
FC = h5pfc

# -module for Intel ifort, -J for GNU gfortran, -M for Fujitsu frt
MODFLAG = -module

# XTC Library directory (where lib/ and include/ are located inside)
XDRFILE_DIR = $(HOME)/local

# HDF5 Library directory (where lib/ and include/ are located inside)
HDF5_DIR = $(HOME)/local

# FFTW3 Library directory (where lib/ and include/ are located inside)
FFTW_DIR = $(HOME)/local
```

### Compiling `decond` with `make`
1. `cd <Decond>/fortran/`
2. Modify the `Makefile` accordingly:
   - Tell `make` which compiler to use, how to execute the `h5pfc` command, and set the appropriate MODFLAG.
   - Set the corresponding library paths.
3. Run `make` to compile.  
   `decond` should now be ready to use in the `<Decond>/bin` directory.
