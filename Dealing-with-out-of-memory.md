Getting out of memory is possible when using pyLOM’s functions for a big case, which has been run with GPUs. The examples shown in the wiki are thought to be for the cylinder, which is a small case to test. It must be known that there is no need to run every function in the same script, so we are going to show how to do it. 

Typically, we could get out of memory running the POD with the same number of processors (NTASKS) as we have run the case. The POD can be run with a higher number of processors, and then save the dataset separately, so it can be reconstructed with the original number of processors, without ghost nodes (generated when a flow is reconstructed with a different number of processors).

So, the following example with the cylinder database can be submitted with: `mpirun -np 4 POD.py` (instead of `mpirun -np 1`):
```python
import mpi4py
mpi4py.rc.recv_mprobe = False
import numpy as np
import pyLOM


## Parameters
DATAFILE = './CYLINDER.h5'
VARIABLE = 'VELOC'


## Data loading
m = pyLOM.Mesh.load(DATAFILE)
d = pyLOM.Dataset.load(DATAFILE,ptable=m.partition_table)
X = d[VARIABLE]
t = d.get_variable('time')


## Run POD
PSI,S,V = pyLOM.POD.run(X,remove_mean=False) # PSI are POD modes
if pyLOM.utils.is_rank_or_serial(root=0): pyLOM.POD.plotResidual(S)
# Truncate according to a residual
PSI,S,V = pyLOM.POD.truncate(PSI,S,V,r=5e-6)
#pyLOM.POD.save('results.h5',PSI,S,V,d.partition_table,nvars=2,pointData=d.point)

# Reconstruct the flow
X_POD = pyLOM.POD.reconstruct(PSI,S,V)

# Compute RMSE
rmse = pyLOM.math.RMSE(X_POD,X)
pyLOM.pprint(0,'RMSE = %e'%rmse)
d.add_field('VELOR',2,X_POD)      #d.add_field(new_name, dimensions, variable added)
d.add_field('spatial_modes_U',6,pyLOM.POD.extract_modes(PSI,1,len(d),modes=[1,4,6,2,5,3]))
d.add_field('spatial_modes_V',6,pyLOM.POD.extract_modes(PSI,2,len(d),modes=[1,4,6,2,5,3]))
# d.delete(f'{VARIABLE}')    #in case we wanted to delete the first variable
d.save('./DATASET.h5')
```

Once we have this new dataset, we can reconstruct it `mpirun -np 1 reconstruct.py`:
```python
from __future__ import print_function, division
import mpi4py
mpi4py.rc.recv_mprobe = False
import numpy as np
import pyLOM
DATAMESH = './CYLINDER.h5'
DATAFILE = './DATASET.h5'


## Data loading
m = pyLOM.Mesh.load(DATAMESH)
d = pyLOM.Dataset.load(DATAFILE,ptable=m.partition_table) # Send to GPU if available
t = d.get_variable('time')


## Modes
pyLOM.io.pv_writer(m,d,'modes',basedir='out/modes',instants=[0],times=[0.],vars=['spatial_modes_U','spatial_modes_V'],fmt='vtkh5')


## Time evolution
pyLOM.io.pv_writer(m,d,f'flow',basedir='out/flow',idim=0,instants=np.arange(t.shape[0],dtype=np.int32),times=t,vars=['VELOC','VELOR'],fmt='vtkh5')                                                                                                                  
```
Notice that using this method, more datasets are generated, so one must be careful with the storage.

