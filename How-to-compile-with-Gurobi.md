<!---
1. `cd gurobi911/linux64/src/build`  (Note: You may have a different Gurobi version.)

2. Edit Makefile in the build directory.  Add `-std=c++11` in the second line (C++FLAGS line).
  ( Change `C++FLAGS = -m64 -fPIC -O` -> `C++FLAGS = -m64 -fPIC -O  -std=c++11` )

3. `make`

4. `cp libgurobi_c++.a ../../lib/`
-->

* Download the [Gurobi](https://www.gurobi.com/) software package 

* Set your Gurobi license

* If you have Gurobi Linux 9.1 version, run the following commands in the Boosting main directory after setting your GUROBI home directory `<gurobi_home_dir>`:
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


