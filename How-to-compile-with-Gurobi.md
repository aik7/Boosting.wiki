1. `cd gurobi911/linux64/src/build`  (Note: You may have a different Gurobi version.)

2. Edit Makefile in the build directory.  Add `-std=c++11` in the second line (C++FLAGS line).
  ( Change `C++FLAGS = -m64 -fPIC -O` -> `C++FLAGS = -m64 -fPIC -O  -std=c++11` )

3. `make`

4. `cp libgurobi_c++.a ../../lib/`

5. `cd <path>/Boosting`  (Go to the Boosting main directory)

6. Edit CMakeLists.txt.  Set the Gurobi root directory.  You may have to change the directory and/or library names:
    
```
    set(GUROBI_ROOT  ${CMAKE_SOURCE_DIR}/../gurobi911)
    set(GUROBI_INCLUDES ${GUROBI_ROOT}/linux64/src/cpp
                        ${GUROBI_ROOT}/linux64/include )
    set(GUROBI_LIBRARIES ${GUROBI_ROOT}/linux64/lib/libgurobi_c++.a`
                        ${GUROBI_ROOT}/linux64/lib/libgurobi91.so
                        ${GUROBI_ROOT}/linux64/lib/libGurobiJni91.so
                        ${GUROBI_ROOT}/linux64/lib/libgurobi91_light.so)
```
7. `mkdir build ; cd build; cmake -DENABLE_GUROBI=true .. ; make`.
