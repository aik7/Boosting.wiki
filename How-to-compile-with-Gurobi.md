####  Option 1: Set up GUROBI_HOME in the `.bashrc` or `.cshrc` file

* Download the [Gurobi](https://www.gurobi.com/) software package 

* Set your Gurobi license

* As described in the [Gurobi Optimizer Quick Start Guide](https://www.gurobi.com/wp-content/plugins/hd_documentations/content/pdf/quickstart_linux_8.1.pdf) (Note: you may have to change the Gurobi version)

Users of the bash shell should add the following lines to their .bashrc files:
```
export GUROBI_HOME="/opt/gurobi911/linux64"
export PATH="${PATH}:${GUROBI_HOME}/bin"
export LD_LIBRARY_PATH="${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib"
```
Users of the csh shell should add the following lines to their .cshrc files:
```
setenv GUROBI_HOME /opt/gurobi911/linux64
setenv PATH ${PATH}:${GUROBI_HOME}/bin
setenv LD_LIBRARY_PATH ${LD_LIBRARY_PATH}:${GUROBI_HOME}/lib
```
If LD_LIBRARY_PATH is not already set, use the following instead:
```
export LD_LIBRARY_PATH="${GUROBI_HOME}/lib"
```
or
```
setenv LD_LIBRARY_PATH ${GUROBI_HOME}/lib
```

* Run the following command in the Boosting main directory after building Boosting along with PEBBL, RMA, and Coin-OR CLP by `sh scripts/build.sh`

```
cd build; cmake -DENABLE_GUROBI=true .. ; make
```


<!---
1. `cd gurobi911/linux64/src/build`  (Note: You may have a different Gurobi version.)

2. Edit Makefile in the build directory.  Add `-std=c++11` in the second line (C++FLAGS line).
  ( Change `C++FLAGS = -m64 -fPIC -O` -> `C++FLAGS = -m64 -fPIC -O  -std=c++11` )

3. `make`

4. `cp libgurobi_c++.a ../../lib/`

* If you have Gurobi Linux 9.1 version, run the following commands in the Boosting main directory by setting your GUROBI home directory `<gurobi_home_dir>`:
  ```
  mkdir build ; cd build; cmake -DENABLE_GUROBI=true -DGUROBI_HOME=<gurobi_home_dir> .. ; make
  ```

* If you a different Gurobi version, edit `CMakeLists.txt` in the Boosting main directory.  Set the Gurobi root directory and library names:
    
```
    set(GUROBI_ROOT  ${CMAKE_SOURCE_DIR}/external/gurobi/gurobi911)
    set(GUROBI_INCLUDES ${GUROBI_ROOT}/linux64/src/cpp
                        ${GUROBI_ROOT}/linux64/include )
    set(GUROBI_LIBRARIES ${GUROBI_ROOT}/linux64/lib/libgurobi_g++5.2.a`
                        ${GUROBI_ROOT}/linux64/lib/libgurobi91.so)
```
-->