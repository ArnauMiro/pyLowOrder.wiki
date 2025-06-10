Deployment in MareNostrum 5 GPP is done using the classical steps for **pyLOM** and adapting the *options.cfg* as follows:
```Makefile
## Options
#
PLATFORM      = MN5_GPP
VECTORIZATION = ON
OPENMP_PARALL = OFF
USE_MKL       = ON
USE_FFTW      = ON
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
OPTL = 3
HOST = Host
TUNE = sapphirerapids

## Python versions
#
PYTHON = python3
PIP    = pip3

## Versions of the libraries
#
LAPACK_VERS   = 3.9.0
FFTW_VERS     = 3.3.10
NFFT_VERS     = 3.5.2
KISSFFT_VERS  = 131.1.0
OPENBLAS_VERS = 0.3.17
ONEAPI_VERS   = 2023.2.0
```
The modules necessary to run pyLOM are:
```bash
module load intel/2023.2.0 impi/2021.10.0 oneapi/2023.2.0 hdf5/1.14.1-2 python/3.12.1  mkl/2023.2.0
```
While different combinations of *intel*, *impi* and *mkl* are possible, *python* and *hdf5* are recommended to follow the versions specified here. Note that the versions of the libraries might need to be changed when loading different modules than the ones specified here.
*Note that, for now, the zip file for nfft must be downloaded on the host machine and set inside the "Deps/" folder until the machine has internet access.*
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
CC=mpicc HDF5_MPI="ON" pip install --no-binary=h5py --ignore-installed --no-deps h5py
```
