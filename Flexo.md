Deployment in flexo is done using the classical steps for **pyLOM** and adapting the *options.cfg* as follows:
```Makefile
## Options
#
PLATFORM      = flexo
VECTORIZATION = ON
OPENMP_PARALL = OFF
USE_MKL       = ON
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
OPTL = 3
HOST = Host
TUNE = skylake

## Python versions
#
PYTHON = python3
PIP    = pip3

## Versions of the libraries
#
ONEAPI_VERS   = 2021.4.0
OPENBLAS_VERS = 0.3.17
LAPACK_VERS   = 3.9.0
KISSFFT_VERS  = 131.1.0
FFTW_VERS     = 3.3.8
NFFT_VERS     = 3.5.2

```
The modules necessary to run pyLOM are:
```bash
module load gcc/11.2.0 openmpi/gcc11.2/4.1.6 mkl/2021.4.0 python/3.10.1/3.10.1-optimized_ssl hdf5/parallel/gcc11.2_ompi4.1.6/1.12.0 cmake/3.28.3
```
While different combinations of *intel*, *impi* and *mkl* are possible, *python* and *hdf5* are recommended to follow the versions specified here. Note that the versions of the libraries might need to be changed when loading different modules than the ones specified here.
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

## GPU support
The GPUs available are AMD, so the setup to use them is a bit different.

### pyLOM.NN usage (torch)
A specific version of torch needs to be installed. Go to torch site [here](https://pytorch.org/get-started/locally/) and select the rocm version. Then copy the command and run it on the active environment.  

### cupy suport (POD with GPUs)
cupy needs a specific version too that supports rocm. Since the version of rocm installed on Flexo y the 6 and cupy at the moment of writing this only has official versions for rocm 4 and 5, you need to compile cupy from source. Following their [documentation](https://docs.cupy.dev/en/stable/install.html#building-cupy-for-rocm-from-source) the steps required are:

First clone the repo with  
`git clone --recursive https://github.com/cupy/cupy.git`
and once inside it, run:
```bash
export CUPY_INSTALL_USE_HIP=1
export ROCM_HOME=/opt/rocm
export HCC_AMDGPU_TARGET=gfx90a
pip install cupy
```

