Deployment in Dardel is done using the classical steps for **pyLOM** and adapting the *options.cfg* as follows:
```Makefile
## Options
#
PLATFORM      = DARDEL
VECTORIZATION = OFF
OPENMP_PARALL = OFF
USE_MKL       = OFF
USE_FFTW      = OFF
USE_GCC       = OFF
USE_NVHPC     = OFF
DEBUGGING     = OFF
USE_GESVD     = OFF
USE_COMPILED  = ON
# Comma separated list of the modules to be compiled
# if USE_COMPILED = ON
MODULES_COMPILED = MATH.MATHS,MATH.AVERAGING,MATH.SVD,MATH.FFT,MATH.GEOMETRIC,MATH.TRUNCATION,MATH.STATS,MATH.REGRESSION,ROM.POD,ROM.DMD,ROM.SPOD

## Optimization, host and CPU type
#
OPTL = 
HOST =
TUNE =

## Versions of the libraries
#
LAPACK_VERS   = 3.9.0
FFTW_VERS     = 3.3.10
NFFT_VERS     = 3.5.2
OPENBLAS_VERS = 0.3.28-cpeGNU-23.12
ONEAPI_VERS   = 2023.2.0
```
The modules necessary to run pyLOM are:
```bash

```
Then, use
```bash
make deps requirements
```
to install all the requirements;
```bash
make python
```
to compile and;
```bash
make install
```
to install the tool.

### h5py with parallel support

The *h5py* package is needed in order to have most of the functionality of pyLOM, however, it is not included in the requirements of pyLOM since it is not an essential package. The following instructions are intended for users to compile and obtain the parallel *h5py* package for pyLOM. Note that the serial *h5py* will also work, however, its parallel capabilities will be deactivated.

The package *h5py* can be manually installed with parallel support provided the right libraries are loaded. This was already handled with the previous module setup. Then install *h5py* from pip (or the [github package](https://github.com/h5py/h5py)) using:
```bash
CC=mpicc HDF5_MPI="ON" pip install --no-binary=h5py h5py
```
