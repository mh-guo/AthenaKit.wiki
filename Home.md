Welcome to the AthenaKit wiki!

## Example

One example script is [https://github.com/mh-guo/AthenaKit/blob/main/athenakit/scripts/acc_script.py](https://github.com/mh-guo/AthenaKit/blob/main/athenakit/scripts/acc_script.py)

One can write a similar script for running analysis of AthenaK simulation and run it with:

``python -u script.py -p ../simulation -t wpv -v simu.hydro_w``

### for parallel run
``mpirun -n 2 python -u script.py -p ../simulation -t wpv -v simu.hydro_w``
