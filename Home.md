Welcome to the AthenaKit wiki!

## Example

One example script is [https://github.com/mh-guo/AthenaKit/blob/main/athenakit/scripts/acc_script.py](https://github.com/mh-guo/AthenaKit/blob/main/athenakit/scripts/acc_script.py)

One can write a similar script for running analysis of AthenaK simulation and run it with:

``python -u script.py -p ../simulation -t wpv -v simu.hydro_w``

### for parallel run
``mpirun -n 2 python -u script.py -p ../simulation -t wpv -v simu.hydro_w``


## Framework

The key class is `AthenaData`, one can load the `AthenaK` output binary file or hdf5 file using 

```
import athenakit.athenakit as ak
ad=ak.load(filename)
```
where `ad` is an `AthenaData` object which has various properties.

### History file

One can read the `AthenaK` history file using

```
ah=ak.hst(filename)
```
where `ah` is a `dict` containing the history of various variables
