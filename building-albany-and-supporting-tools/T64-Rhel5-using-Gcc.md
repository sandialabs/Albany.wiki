This set of build instructions builds the `tpetra` branch of Albany in 64 bit mode,
in other words with support of a > 2.1 billion word address space to handle problems
with very large numbers of degrees of freedom.

The compilers are gcc 4.7.2, OpenMPI 1.6.5, and RHEL 5 linux.


# Build supporting packages

Trilinos requires a set of "third party libraries" (TPLs) to support Albany. The actual libraries needed
depends on the final Albany configuration desired. These instructions build a superset, all the libraries 
needed to support any Albany configuration.

Notes: In this example
* The TPLs are installed in `/usr/local` or '/opt/local'

## Building ZLib

* Version 1.2.8

* Note: We install the libraries into /opt/local rather than /usr/local to avoid conflicts with RHEL dependencies on the system-default /usr/local/libz.so.

		CC=gcc CXX=g++ CFLAGS=-O3 CXXFLAGS=-O3 ./configure --prefix=/opt/local
        make -j 4
        make install

## Building HDF5

* Version 1.8.11

		./configure CC=mpicc FC=mpif90 CXX=mpicxx CXXFLAGS="-fPIC -O3" CFLAGS="-fPIC -O3" FCFLAGS="-fPIC -O3" --enable-parallel --with-zlib=/opt/local -prefix=/usr/local/parallel
        make -j 4
        make install

## Building Netcdf

* Version 4.3.0

* Edit the file `include/netcdf.h`. Make the following edits near line 191:

		#define NC_MAX_DIMS    65536    /* max dimensions per file */
		#define NC_MAX_ATTRS    8192    
		#define NC_MAX_VARS   524288    /* max variables per file */
		#define NC_MAX_NAME      256 
		#define NC_MAX_VAR_DIMS    8    /* max per variable dimensions */

* Build Netcdf using the following

		./configure --prefix=/usr/local/parallel CC=mpicc FC=mpif90 CXX=mpicxx CFLAGS="-I/usr/local/parallel/include -O3" LDFLAGS=-L/usr/local/parallel/lib --disable-fsync --disable-cdmremote --disable-dap --disable-shared --disable-doxygen
        make -j 4 
        make install

## Building boost

* Version 1.55.0

* Build boost with the commands

		echo "using mpi : /usr/local/bin/mpicxx ;" >> ./tools/build/v2/user-config.jam
		./bootstrap.sh --with-libraries=signals,regex,filesystem,system,mpi,serialization,thread,program_options,exception --prefix=/usr/local
		./b2 -j 4
		./b2 -j 4 install

## Building ParMetis

* Version 4.0.3

* Edit `metis.h` to use an `IDXTYPEWIDTH` of 64

		cd parmetis-4.0.3/metis/include
		vi metis.h
		#define IDXTYPEWIDTH 64

* Run CMake to build `metis`

		cd /usr/local/src/parmetis-4.0.3/metis
		mkdir build
		cd build
		export metis=/usr/local/src/parmetis-4.0.3/metis
		cmake \
		-DCMAKE_INSTALL_PREFIX=/usr/local/parmetis-4.0.3 \
		-DMETIS_PATH=$metis \
		-DGKLIB_PATH=$metis/GKlib \
		-DCMAKE_C_COMPILER=mpicc \
		-DCMAKE_CXX_COMPILER=mpicxx \
		..
		make -j 4
		make install

* Run CMake to build `parmetis`

		cd /usr/local/src/parmetis-4.0.3 
		mkdir builddir
		cd builddir
		export metis=/usr/local/src/parmetis-4.0.3/metis/  
		cmake \
		-DCMAKE_INSTALL_PREFIX=/usr/local/parmetis-4.0.3 \
		-DMETIS_PATH=$metis \
		-DGKLIB_PATH=$metis/GKlib \
		-DCMAKE_C_COMPILER=mpicc \
		-DCMAKE_CXX_COMPILER=mpicxx \
		..
		make -j 4
		make install

## SuperLU

* Version 4.3

* Build paths

		mkdir /usr/local/xcode/SuperLU_4.3
		mkdir /usr/local/xcode/SuperLU_4.3/include
		mkdir /usr/local/xcode/SuperLU_4.3/lib

* Edit `make.inc` for your machine and environment

		PLAT = _linux
		SuperLUroot = /usr/local/SuperLU_4.3
		SUPERLULIB      = $(SuperLUroot)/lib/libsuperlu_4.3.a
		TMGLIB          = libtmglib.a
		BLASDEF     = -DUSE_VENDOR_BLAS
		BLASLIB     = -L/opt/intel/mkl/lib -lmkl_intel_lp64 -lmkl_sequential -lmkl_core
		LIBS        = $(SUPERLULIB) $(BLASLIB)
		ARCH         = ar
		ARCHFLAGS    = cr
		RANLIB       = ranlib
		CC           = gcc
		CFLAGS       = -O3
		NOOPTS       =
		FORTRAN      = gfortran
		FFLAGS       = -O3
		LOADER       = $(CC)
		LOADOPTS     =
		CDEFS        = -DAdd_
		MATLAB       = /usr/sww/matlab

* Build SuperLU

		make -j 4
		cd SRC
		cp *.h /usr/local/SuperLU_4.3/include		

## Build HWLOC

* Version 1.8

		./configure CC=mpicc CXX=mpicxx --prefix=/usr/local
		make -j 4
		make install

# Build Trilinos

Notes: In this example
* The Trilinos source is installed in `/home/gahanse/Codes/Trilinos`, using a command like

		cd /home/gahanse/Codes
		git clone https://software.sandia.gov/trilinos/repositories/publicTrilinos

* The SCOREC tools are installed as a subdirectory of Trilinos, and are build automatically by the
Trilinos build process. The commands to do this are

		cd /home/gahanse/Codes/Trilinos
		git clone https://github.com/SCOREC/core.git SCOREC



* do-configure script

		#!/bin/sh
		#
		export TRILINOS_HOME=/home/gahanse/Codes/Trilinos
		BUILD_DIR=`pwd`
		INSTALL_DIR=/usr/local/trilinos/MPI_REL_64
		BOOST_DIR=/usr/local
		MPI_BASE_DIR=/usr/local
		NETCDF=/usr/local/parallel
		HDFDIR=/usr/local/parallel
		ZDIR=/opt/local
		PARMETISDIR=/usr/local/parmetis-4.0.3
		SUPERLUDIR=/usr/local/SuperLU_4.3
		MKL_PATH=/opt/intel
		LABLAS_LIBRARY_DIRS="$MKL_PATH/mkl/lib/intel64;/usr/lib64"
		LABLAS_LIBRARY_NAMES="mkl_intel_lp64;mkl_gnu_thread;mkl_core;pthread"
		
		export BOOST_ROOT=$BOOST_DIR
		EXTRA_ARGS=$@
		cmake \
		    -D Trilinos_CONFIGURE_OPTIONS_FILE:FILEPATH=$TRILINOS_HOME/sampleScripts/AlbanySettings.cmake \
		    -D Trilinos_EXTRA_REPOSITORIES:STRING=SCOREC \
		    -D Trilinos_ENABLE_SCOREC:BOOL=ON \
		    -D SCOREC_DISABLE_STRONG_WARNINGS:BOOL=ON \
		    -D CMAKE_BUILD_TYPE:STRING=RELEASE \
		    -D Teuchos_ENABLE_COMPLEX:BOOL=OFF \
		\
		    -D Trilinos_ENABLE_ThyraTpetraAdapters:BOOL=ON \
		    -D Trilinos_ENABLE_Ifpack2:BOOL=ON \
		    -D Trilinos_ENABLE_Amesos2:BOOL=ON \
		    -D Trilinos_ENABLE_MueLu:BOOL=ON \
		\
		    -D TPL_ENABLE_MPI:BOOL=ON \
		    -D MPI_BASE_DIR:PATH=$MPI_BASE_DIR \
		\
		    -D Trilinos_ENABLE_Kokkos:BOOL=ON \
		    -D Trilinos_ENABLE_KokkosCore:BOOL=ON \
		    -D Trilinos_ENABLE_KokkosContainers:BOOL=ON \
		    -D Trilinos_ENABLE_KokkosLinAlg:BOOL=ON \
		    -D Trilinos_ENABLE_KokkosCompat:BOOL=ON \
		    -D TPL_ENABLE_Pthread:BOOL=ON \
		    -D TPL_ENABLE_Matio:BOOL=OFF \
		\
		    -D CMAKE_VERBOSE_MAKEFILE:BOOL=OFF \
		    -D Trilinos_VERBOSE_CONFIGURE:BOOL=OFF \
		\
		    -D Zoltan_ENABLE_ULLONG_IDS:BOOL=ON \
		    -D Teuchos_ENABLE_LONG_LONG_INT:BOOL=ON \
		\
		    -D Boost_INCLUDE_DIRS:PATH=$BOOST_DIR/include \
		    -D BoostAlbLib_INCLUDE_DIRS:PATH=$BOOST_DIR/include \
		    -D Boost_LIBRARY_DIRS:PATH=$BOOST_DIR/lib \
		    -D BoostAlbLib_LIBRARY_DIRS:PATH=$BOOST_DIR/lib \
		\
		    -D Trilinos_ENABLE_TriKota:BOOL=OFF \
		    -D TriKota_ENABLE_DakotaCMake:BOOL=OFF \
		    -D ENABLE_DAKOTA_TESTS:BOOL=OFF \
		\
		    -D TPL_ENABLE_Netcdf:STRING=ON \
		    -D Netcdf_INCLUDE_DIRS:PATH="${NETCDF}/include" \
		    -D Netcdf_LIBRARY_DIRS:PATH="${NETCDF}/lib" \
		    -D TPL_ENABLE_HDF5:STRING=ON \
		    -D HDF5_INCLUDE_DIRS:PATH="${HDFDIR}/include" \
		    -D TPL_HDF5_LIBRARIES:PATH="${HDFDIR}/lib/libhdf5_hl.a;${HDFDIR}/lib/libhdf5.a;${ZDIR}/lib/libz.a" \
		    -D TPL_ENABLE_Zlib:STRING=ON \
		    -D Zlib_INCLUDE_DIRS:PATH="${ZDIR}/include" \
		    -D TPL_Zlib_LIBRARIES:PATH="${ZDIR}/lib/libz.a" \
		\
		    -D TPL_ENABLE_ParMETIS:STRING=ON \
		    -D ParMETIS_INCLUDE_DIRS:PATH="${PARMETISDIR}/include" \
		    -D ParMETIS_LIBRARY_DIRS:PATH="${PARMETISDIR}/lib" \
		\
		    -D TPL_ENABLE_SuperLU:STRING=ON \
		    -D SuperLU_INCLUDE_DIRS:STRING="${SUPERLUDIR}/include" \
		    -D SuperLU_LIBRARY_DIRS:STRING="${SUPERLUDIR}/lib" \
		\
		    -D TPL_ENABLE_BLAS:STRING=ON \
		    -D TPL_ENABLE_LAPACK:STRING=ON \
		    -D BLAS_LIBRARY_DIRS:STRING=$LABLAS_LIBRARY_DIRS \
		    -D BLAS_LIBRARY_NAMES:STRING=$LABLAS_LIBRARY_NAMES \
		    -D LAPACK_LIBRARY_DIRS:STRING=$LABLAS_LIBRARY_DIRS \
		    -D LAPACK_LIBRARY_NAMES:STRING=$LABLAS_LIBRARY_NAMES \
		\
		    -D Trilinos_ASSERT_MISSING_PACKAGES=OFF \
		    -D CMAKE_INSTALL_PREFIX:PATH=${INSTALL_DIR} \
		\
		$EXTRA_ARGS \
		${TRILINOS_HOME}

NOTE: Please make sure you use the 32 bit Intel library `mkl_intel_lp64`, NOT the 64 bit version `mkl_intel_ilp64`. Both
Lapack and Blas functions are called within Albany's local (on rank) address space, which is the local ordinal (LO) size,
typically `int`.

To build Trilinos, use an out-of-source build. I usually make a build directory that matches the configuration of
Trilinos that I am building in the Trilinos root directory:

		cd /home/gahanse/Codes/Trilinos
        mkdir build
		cd build
		mkdir MPI_REL_64

* Place the above do-configure file into the MPI_REL_64 directory, change directories into MPI_REL_64, and perform
the configure, build, and install:

		cd MPI_REL_64
		./do-configure
		make -j 4
		make -j 4 install


## Build Albany

* CMake configure script:

		#!/bin/sh
		
		export ALB_64BIT_INT=ON
		export ALB_ENABLE_SCOREC=ON
		export ALB_ENABLE_LCM=ON
		export ALB_ENABLE_LAME=ON
		export ALB_ENABLE_HYDRIDE=ON
		export ALB_ENABLE_QCAD=ON
		export ALB_ENABLE_MOR=ON
		export ALB_ENABLE_ASCR=ON
		export ALB_ENABLE_AERAS=ON
		export ALB_ENABLE_FELIX=ON
		export ALB_ENABLE_AlbanyCI=OFF
		export ALB_DEBUG=OFF
		export ALB_ENABLE_CHECK_FPE=OFF
		export ALB_ENABLE_SPECULATIVE=OFF
		export ALB_ENABLE_SG_MP=ON
		export ALB_ENABLE_PERF_TESTS=ON
		export TRILINOS_INSTALL_DIR=/usr/local/trilinos/MPI_REL_64
		
		export ALB_VERBOSE=OFF
		
		cmake \
		      -D ALBANY_TRILINOS_DIR:FILEPATH="$TRILINOS_INSTALL_DIR" \
		      -D ENABLE_LCM:BOOL=${ALB_ENABLE_LCM} \
		      -D ENABLE_AERAS:BOOL=${ALB_ENABLE_AERAS} \
		      -D ENABLE_QCAD:BOOL=${ALB_ENABLE_QCAD} \
		      -D ENABLE_HYDRIDE:BOOL=${ALB_ENABLE_HYDRIDE} \
		      -D ENABLE_LCM_SPECULATIVE:BOOL=${ALB_ENABLE_SPECULATIVE} \
		      -D ENABLE_LAME:BOOL=${ALB_ENABLE_LAME} \
		      -D CMAKE_VERBOSE_MAKEFILE:BOOL=${ALB_VERBOSE} \
		      -D ENABLE_DEBUGGING:BOOL=${ALB_DEBUG} \
		      -D ENABLE_CHECK_FPE:BOOL=${ALB_ENABLE_CHECK_FPE} \
		      -D ENABLE_SCOREC:BOOL=${ALB_ENABLE_SCOREC} \
		      -D ENABLE_FELIX:BOOL=${ALB_ENABLE_FELIX} \
		      -D ENABLE_MOR:BOOL=${ALB_ENABLE_MOR} \
		      -D ENABLE_ALBANY_CI:BOOL=${ALB_ENABLE_AlbanyCI} \
		      -D ENABLE_ASCR:BOOL=${ALB_ENABLE_ASCR} \
		      -D ENABLE_SG_MP:BOOL=${ALB_ENABLE_SG_MP} \
		      -D ENABLE_PERFORMANCE_TESTS:BOOL=${ALB_ENABLE_PERF_TESTS} \
		      -D ENABLE_64BIT_INT:BOOL=${ALB_64BIT_INT} \
		      -D ALBANY_CTEST_TIMEOUT:INTEGER=70 \
		\
		..

Clone the Albany repo in a suitable place:

		cd /home/ghansen/Codes
		git clone https://github.com/gahansen/Albany.git

* Create an out-of-source build directory

		cd Albany
		mkdir build

* Place the above configure script into the build directory, then configure, build, and test

		cd build
		./buildAlbany
		make -j 4
		ctest
