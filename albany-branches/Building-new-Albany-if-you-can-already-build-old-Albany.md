If you can already build the old Albany, add these lines to your Trilinos configuration file to build the new Albany:
```
    -D Trilinos_ENABLE_Tpetra:BOOL=ON \
    -D Trilinos_ENABLE_Kokkos:BOOL=ON \
    -D Trilinos_ENABLE_Ifpack2:BOOL=ON \
    -D Trilinos_ENABLE_Amesos2:BOOL=ON \
    -D Trilinos_ENABLE_Zoltan2:BOOL=ON \
```

Optionally, you can enable MueLu by adding either of these:
```     
    -D Trilinos_ENABLE_MueLu:BOOL=ON \
    -D TPL_ENABLE_SuperLU:STRING=ON \
    -D SuperLU_INCLUDE_DIRS:STRING="${SUPERLUDIR}/include" \
    -D SuperLU_LIBRARY_DIRS:STRING="${SUPERLUDIR}/lib" \
```
or
```
    -D Trilinos_ENABLE_MueLu:BOOL=ON \
    -D Amesos2_ENABLE_KLU2:BOOL=ON \
```
The second of these may not work yet, but it should soon. The first requires [building SuperLU](https://github.com/gahansen/Albany/wiki/T64-Rhel5-using-Gcc#superlu).

A full instructional Trilinos configuration script is available at
```
    Albany/doc/do-cmake-trilinos-instructional
```
