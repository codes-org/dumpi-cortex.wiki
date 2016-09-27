# Tutorial

## Installing

### Required dependencies

dumpi-cortex requires DUMPI (which can be found [here](https://github.com/sstsimulator/sst-dumpi)) and CMake (version 2.8 or greater).

### Compiling dumpi-cortex

Download the source code:
```
git clone git@xgitlab.cels.anl.gov:mdorier/dumpi-cortex.git
```
Compile it (make sure your CC environment variable points to an MPI compiler):
```
cd dumpi-cortex
mkdir build
cd build
cmake .. -G "Unix Makefiles" -DDUMPI_ROOT:PATH=/path/to/dumpi -DCMAKE_INSTALL_PREFIX:PATH=/where/you/want/to/install
make
make install
```

[Continue the tutorial...](using-dumpi-cortex)