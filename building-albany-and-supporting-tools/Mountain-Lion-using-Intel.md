## Building ZLib

* Version 1.2.8

		CC=icc CXX=icpc CFLAGS=-O3 CXXFLAGS=-O3 ./configure --archs=-arch x86_64 --prefix=/usr/local/intel
        make -j 4
        make install

## Building HDF5

* Version 1.8.11

		./configure CC=mpicc FC=mpif90 CXX=mpicxx CXXFLAGS="-fPIC -O3" CFLAGS="-fPIC -O3" FCFLAGS="-fPIC -O3" --enable-parallel --with-zlib=/usr/local/intel -prefix=/usr/local/intel/parallel
        make -j 4
        make install
