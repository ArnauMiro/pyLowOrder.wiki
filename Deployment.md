A _Makefile_ is provided within the tool to automate the installation for easiness of use for the user. To install the tool simply create a virtual environment as stated below or use the system Python. Once this is done simply type:
```bash
make
```
This will install all the requirements and install the package to your active python. To uninstall simply use
```bash
make uninstall
```

The previous operations can be done one step at a time using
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

For development or github integration purposes it is recommended to install under development mode using
```bash
make install_dev
```

#### GPU support
NOTE: this is only available in the `devel_gpu` branch for the moment.

GPU support is achieved through [cupy](https://cupy.dev) on the non-compiled version. To access the GPU simply change the _options.cfg_ file to:
```bash
USE_COMPILED  = OFF
```
then deploy normally as instructed above, only ensuring that the requirements are met
```bash
make requirements
```

### Prerequisites

Compilation in a Linux machine (Ubuntu 18.04 or Ubuntu 20.04) is recommended. The packages needed to compile and run the code are (run them in your terminal):
```bash
sudo apt install make cmake
sudo apt install python3 python3-pip
sudo apt install openmpi-bin libopenmpi-dev
```

#### h5py
The *h5py* package is needed in order to have most of the functionality of pyLOM, however, it is not included in the requirements of pyLOM since it is not an essential package. The following instructions are intended for users to compile and obtain the parallel *h5py* package for pyLOM. In order to obtain the serial *h5py* simply do:
```bash
pip install h5py
```
The serial h5py will work with pyLOM but will fail to open when doing operations in parallel.

##### Parallel h5py
The package *h5py* can be manually installed with parallel support provided the right libraries are in the system. To get them use:
```bash
sudo apt install libhdf5-mpi-dev
```
or make sure that the environment variable **HDF5_DIR** is pointing to your *hdf5* installation. Then install *h5py* from pip (or the [github package](https://github.com/h5py/h5py)) using:
```bash
CC=mpicc HDF5_MPI="ON" pip install --no-binary=h5py h5py
```

#### Cupy
NOTE: this is only available in the `devel_gpu` branch for the moment.

The *cupy* package is needed in order to access the GPU. The standard distribution of cupy is included in the requirements. Thus, you may need a specific build tailored to your system. Please check the [cupy documentation](https://docs.cupy.dev/en/stable/install.html) for precompiled binaries for your system. We link with the standard *cupy* as we have no way to ensure at which system it will be deployed. If the *cupy* requirement gives any issues, it is recommended to be installed prior to pyLOM.