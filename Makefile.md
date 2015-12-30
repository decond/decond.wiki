Currently, users have to manually modify the [Makefile](https://github.com/decond/decond/blob/master/fortran/Makefile) at `<Decond>/fortran/Makefile` for compiling `decond`. One can read the [Make manual](https://www.gnu.org/software/make/manual/) for thorough understanding of the Makefile syntax. Basically, users only have to modify the top section of the Makefile marked as "Essential modification":

```Makefile
# ===== Essential modification =====
FC = ifort
H5PFC = h5pfc
FCMPI = mpiifort   # FCMPI must be the same compiler that was used to compile h5pfc
MODFLAG = -module  # -module for Intel ifort, -J for GNU gfortran, -M for Fujitsu frt

## XTC Library
XDRFILEDIR = $(HOME)/local
XDRFILELINK = -L$(XDRFILEDIR)/lib -lxdrfile

## HDF5 Library
HDF5_INCLUDE_DIR = $(HOME)/local/include

## FFTW3 Library
FFTWDIR = $(HOME)/local
FFTWLINK = $(FFTWDIR)/lib/libfftw3.a
```

### Compiling `decond` with `make`
1. `cd <Decond>/fortran/`
2. Modify the `Makefile` accordingly:
   - Tell `make` which compiler to use, how to execute the `h5pfc` command, and set the appropriate MODFLAG.
   - Set the corresponding library paths.
3. Run `make` to compile.  
   `decond` should now be ready to use in the `<Decond>/bin` directory.
