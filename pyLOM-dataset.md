The pyLowOrder `HDF5` dataset is the standard means of data exchange of this library. The snapshot matrix as well as the rest of information needed to compute and visualize the modal decompositions are saved in `HDF5` format following a hierarchical structure. This format allows cross-platform compatibility, support for various data types, parallel I/O and efficient chunking and compression capabilities. The input/ouptut of the data in the `HDF5` files is done with the python package `h5py`. Check the [deployment and prerequisites](Deployment) are of the wiki for a detailed explanation of how to proper install this package. When working on parallel, each processor reads only the chunk of data that corresponds to its partition of the snapshot matrix. 

Note that, when saving and loading in `HDF5`, the different components, i.e., dataset, mesh and partition table, can be stored on the same file. The code will raise an error if the file already exists and there is a dataset, mesh or partition table stored on it. In such cases, simply delete the existing file before generating a new one will fix the issue.

## `pyLOM.Dataset` class

The `pyLOM.Dataset` class holds two kind of data: _variables_ and _fields_. _Fields_ are considered snapshot matrices where the first dimension is always the number of points and can have any additional number of dimensions corresponding to _variables_. In case of multi-dimensional `fields`, e.g., the velocity field, the points are set in contiguous C order `[u1x,u1y,u1z,u2x,u2y,u2z,...,unx,uny,unz]`. The _fields_ are defined in a dictionary as
```python
X = {'ndim':1,'value':X_val}
```
Where `X` is the name of the variable, it has 1 dimension and the data is stored in `X_val`.

Regarding _variables_, they describe certain values associated with a dimension on the _fields_. The most common could be **time** in a transcient simulation. _Variables_ are also defined as a dictionary as
```python
vars  = {'time':{'idim':0,'value':time}}
```
In here, we define the variable `time` associated with the first dimension of the _fields_. More than one variable can be associated with a dimension.

Overall, the full definition of a `pyLOM.Dataset` is
```python
# Create dataset for pyLOM
d = pyLOM.Dataset(xyz=xyz, ptable=ptable, order=order, point=False,
	# Add the variables inside the vars dictionary
	vars  = {'time':{'idim':0,'value':time}},
	# Now add all the fields to be stored in the dataset
	# It is important to convert them as C contiguous arrays
	VELOC = {'ndim':3,'value':VELOC},
)
print(d)
```
Additionally, to define a `pyLOM.Dataset` the following is needed:
- `xyz`: positions of the points where the data is referenced;
- `ptable`: partition table class (see next section);
- `order`: numbering of the points;
- `point`: whether data is on cell center (`False`) or associated to points (`True`)

## `pyLOM.PartitionTable` class

The `pyLOM.PartitionTable` is the means in which the library can be run in parallel. At definition time, it is either inherited from the code that generated the dataset or created as
```python
# Create partition table
ptable = pyLOM.PartitionTable.new(1,ncells,npoints)
print(ptable)
```
where `ncells` are the number of cells and `npoints` are the number of points in the mesh. When working solely with the `pyLOM.Dataset`, both can be equal. The code will select either cells or points according to the aforementioned `point` attribute. When loading in parallel, the partition table will be automatically generated to accomodate the data.

## `pyLOM.Mesh` class

The `pyLOM.Mesh` class includes information on the mesh where the data was generated. It is a key point for advanced visualizations using **ParaView** or `pyVista`. At the present point, there is no need to associate a mesh with a `pyLOM.Dataset` unless for visualization. Moreover, when linking a `pyLOM.Mesh` with a `pyLOM.Dataset` their `pyLOM.PartitionTable` should be shared as
```python
m = pyLOM.Mesh.load(DATAFILE)
d = pyLOM.Dataset.load(DATAFILE,ptable=m.partition_table)
```
where `DATAFILE` is the full path to the `HDF5` file.