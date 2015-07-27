## Set up your build environment

		. /opt/intel/bin/compilervars.sh intel64
		export PATH=/opt/intel/impi/5.0.3.048/intel64/bin:/usr/local/trilinos/MPI_REL/bin:/opt/intel/bin:/usr/lib64/qt-3.3/bin:/usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin::$HOME/bin
		. /opt/intel/impi/5.0.3.048/mic/bin/mpivars.sh


These install directions assume that a base install directory of `/usr/local/mic` is used

## Install the required Third Party Libraries (TPLs) for Trilinos

## Build HWLOC

* HWLOC is an optional package that can be used for thread pinning by Kokkos. If you are not building
  Kokkos, or if you don't care about thread pinning, please skip.

* Version 1.10

		cd /usr/local/src
		wget http://www.open-mpi.org/software/hwloc/v1.10/downloads/hwloc-1.10.0.tar.bz2
		tar -xvf hwloc-1.10.0.tar.bz2
		cd hwloc-1.10.0
		./configure CC=mpiicc CFLAGS="-O3 -mmic -fopenmp" CXX=mpiicpc CXXFLAGS="-O3 -mmic -fopenmp" LDFLAGS=-static --host=x86_64-k1om-linux --enable-shared=no --enable-static=yes --prefix=/usr/local/mic
        make -j 8
        make install

### Building ZLib

* Version 1.2.8

		cd /usr/local/src
		wget http://zlib.net/zlib-1.2.8.tar.gz
		tar -xvf zlib-1.2.8.tar.gz
		cd zlib-1.2.8
        CC=mpiicc CXX=mpiicpc CFLAGS="-O3 -mmic -fopenmp" CXXFLAGS="-O3 -mmic -fopenmp" ./configure \
		    --static --prefix=/usr/local/mic
        make install

## Building HDF5

* Version 1.8.14

* Please carefully follow these directions, this is a bit of a hack as hdf5 doesn't really cross-compile

		cd /usr/local/src/
		wget http://www.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.8.14.tar.bz2
		tar -xvf hdf5-1.8.14.tar.gz
		cd hdf5-1.8.14

		./configure
		cd src
		make H5Tinit.c
		cp H5Tinit.c ../../
		make H5lib_settings.c
		cp H5lib_settings.c ../../
		cd ..

		make distclean

		cp ../H5Tinit.c src
		cp ../H5lib_settings.c src

		// Edit "configure", comment out the line "as_fn_exit", line 428

        ./configure CC=mpiicc FC=mpiifort CXX=mpiicpc CXXFLAGS="-O3 -mmic -fopenmp" CFLAGS="-O3 -mmic -fopenmp" \
		   FCFLAGS="-O3 -mmic -fopenmp" --host=x86_64-k1om-linux \
		   --enable-parallel --enable-shared=no --with-zlib=/usr/local/mic --prefix=/usr/local/mic
        make -j 8
        make install

* Note that I encountered an internal compiler error on "tools/h5diffgentest.c". I used "make V=1" to get the compile
  line, and then I replaced "-O3" with "-O0" to compile that file (successfully). Then resume the "make" at the top level.

## Building Netcdf

* Version of the day from the git repo. Note that hdf5-1.8.14 made some changes that are not reflected in the latest
release, so we are using the votd for now.

		cd /usr/local/src/
        git clone git@github.com:Unidata/netcdf-c.git
        cd netcdf-c

* Edit the file `include/netcdf.h`. Make the following edits near line 228:

		#define NC_MAX_DIMS    65536    /* max dimensions per file */
		#define NC_MAX_ATTRS    8192    
		#define NC_MAX_VARS   524288    /* max variables per file */
		#define NC_MAX_NAME   256 
		#define NC_MAX_VAR_DIMS      8     /* max per variable dimensions */

* Now, configure using CMake and build:

		mkdir build
		cd build
		cmake \
		-DCMAKE_C_COMPILER=/opt/intel/impi/5.0.3.048/intel64/bin/mpiicc \
		-DHDF5_LIB=/usr/local/mic/lib/libhdf5.a \
		-DHDF5_HL_LIB=/usr/local/mic/lib/libhdf5_hl.a \
		-DHDF5_INCLUDE_DIR=/usr/local/mic/include \
		-DCMAKE_C_FLAGS="-I/usr/local/mic/include -O3 -mmic -fopenmp" \
		-DCMAKE_EXE_LINKER_FLAGS="-L/usr/local/mic/lib -O3 -mmic -fopenmp" \
		-DCMAKE_INSTALL_PREFIX=/usr/local/mic \
		-DENABLE_DAP=OFF -DENABLE_CDMREMOTE=OFF \
		-DENABLE_DOXYGEN=OFF -DENABLE_NETCDF_4=ON -DCMAKE_BUILD_TYPE=RELEASE -DENABLE_EXAMPLES=OFF \
		-DENABLE_TESTS=OFF -DENABLE_PARALLEL=ON -DBUILD_SHARED_LIBS=OFF \
		-DZLIB_INCLUDE_DIRS=/usr/local/mic/include \
		-DZLIB_LIBRARY=/usr/local/mic/lib/libz.a \
		-DBUILD_UTILITIES=OFF \
		..

        make -j 8 
        make install

## Building boost

* Version 1.58.0

		cd /usr/local/src/
		wget http://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.tar.gz/download
		tar -xvf boost_1_58_0.tar.gz
		cd boost_1_58_0

* Build boost with the commands

        echo "using intel : mic : : <cxxflags>\"-O3 -mmic -fopenmp\" ;" \
			> ~/user-config.jam
        echo "using mpi : /opt/intel/impi/5.0.3.048/intel64/bin/mpiicpc : <cxxflags>\"-I/opt/intel/impi/5.0.3.048/intel64/include -O3 -mmic -fopenmp\" ;" \
			>> ~/user-config.jam
        ./bootstrap.sh \
		--with-libraries=signals,regex,filesystem,system,mpi,serialization,thread,program_options,exception \
		--prefix=/usr/local/mic
        ./b2 toolset=intel-mic link=static -j 8
        ./b2 toolset=intel-mic link=static -j 8 install

## Building ParMetis

* Version 4.0.3

		cd /usr/local/src/
		wget http://glaros.dtc.umn.edu/gkhome/fetch/sw/parmetis/parmetis-4.0.3.tar.gz
		tar -xvf parmetis-4.0.3.tar.gz
		cd parmetis-4.0.3

* Edit `metis.h` to use an `IDXTYPEWIDTH` of 64

		cd metis/include
		vi metis.h
		#define IDXTYPEWIDTH 64
		#define REALTYPEWIDTH 64

* Run CMake to build `parmetis`

		cd /usr/local/src/parmetis-4.0.3
		cd build
		export metis=/usr/local/src/parmetis-4.0.3/metis

		cmake \
		-DCMAKE_INSTALL_PREFIX=/usr/local/mic \
		-DMETIS_PATH=$metis \
		-DGKLIB_PATH=$metis/GKlib \
		-DCMAKE_C_COMPILER=mpiicc \
		-DCMAKE_CXX_COMPILER=mpiicpc \
		-DCMAKE_C_FLAGS="-O3 -mmic -fopenmp" \
		-DCMAKE_CXX_FLAGS="-O3 -mmic -fopenmp" \
		..

		make -j 8
		make install

		cp libmetis/libmetis.a /usr/local/mic/lib
		cp $metis/include/metis.h /usr/local/mic/include

## Building Lame (optional)

* Version 4.24.1

* These instructions are for the modified Lame tarball (contact gahanse for info)

		cd /usr/local/src/lame-4.24.1/lame
		mkdir build-intel-mic
		cd build-intel-mic

		cmake \
			-D CMAKE_C_COMPILER:STRING="mpiicc" \
			-D CMAKE_C_FLAGS:STRING="-O3 -mmic -fopenmp" \
			-D CMAKE_CXX_COMPILER:STRING="mpiicpc" \
			-D CMAKE_CXX_FLAGS:STRING="-O3 -mmic -fopenmp" \
			-D CMAKE_Fortran_COMPILER:STRING="mpiifort" \
			-D CMAKE_Fortran_FLAGS:STRING="-O3 -mmic -fopenmp -DEIGHT_BYTE_REAL" \
			-D CMAKE_INSTALL_PREFIX=/usr/local/mic \
		..

		make -j 8
		make -j 8 install

## Build Trilinos

* Download Trilinos

		cd /usr/local/src
		git clone gahanse@software.sandia.gov:/git/Trilinos

* Download SCOREC

		cd /usr/local/src/Trilinos
		git clone git@github.com:SCOREC/core.git SCOREC

* Configure the Trilinos build

		mkdir build
		cd build
		./do-configure

* Example `do-configure` script executed above

		#!/bin/sh
		#
		export TRILINOS_HOME=/usr/local/src/Trilinos
		BUILD_DIR=`pwd`
		INSTALL_DIR=/usr/local/mic/trilinos/MPI_REL_MIC
		BOOST_DIR=/usr/local/mic
		LIB_DIR=$BOOST_DIR
		MPI_BASE_DIR=/opt/intel/impi/5.0.1.035/mic
		NETCDF=/usr/local/mic
		HDFDIR=/usr/local/mic
		HWLOC_PATH=/usr/local/mic
		PARMETISDIR=$BOOST_DIR
		SUPERLUDIR=$BOOST_DIR/SuperLU_4.3
		MKL_PATH=/opt/intel
		LABLAS_LIBRARIES="-L$MKL_PATH/lib/mic -Wl,--start-group $MKL_PATH/mkl/lib/mic/libmkl_intel_lp64.a $MKL_PATH/mkl/lib/mic/libmkl_core.a $MKL_PATH/mkl/lib/mic/libmkl_sequential.a -Wl,--end-group -liomp5 -lpthread"
		
		cmake \
		    -Wno-dev \
		    -D Trilinos_CONFIGURE_OPTIONS_FILE:FILEPATH=$TRILINOS_HOME/sampleScripts/AlbanySettings.cmake \
		    -D Trilinos_EXTRA_REPOSITORIES:STRING="SCOREC" \
		    -D Trilinos_ENABLE_SCOREC:BOOL=ON \
		    -D SCOREC_DISABLE_STRONG_WARNINGS:BOOL=ON \
		    -D CMAKE_BUILD_TYPE:STRING=NONE \
			-D CMAKE_CXX_COMPILER:STRING="mpiicpc" \
			-D CMAKE_C_COMPILER:STRING="mpiicc" \
			-D CMAKE_Fortran_COMPILER:STRING="mpiifort" \
			-D CMAKE_CXX_FLAGS:STRING="-O3 -mmic -DNDEBUG" \
			-D CMAKE_C_FLAGS:STRING="-O3 -mmic -DNDEBUG" \
			-D CMAKE_Fortran_FLAGS:STRING="-O3 -mmic -DNDEBUG" \
		    -D Rythmos_ENABLE_DEBUG:BOOL=ON \
			-D BUILD_SHARED_LIBS=OFF \
			-D TPL_FIND_SHARED_LIBS=OFF \
		\
		    -D TPL_ENABLE_MPI:BOOL=ON \
		    -D MPI_BASE_DIR:PATH=$MPI_BASE_DIR \
		\
			-D TPL_ENABLE_Pthread:BOOL=ON \
		\
		    -D TPL_ENABLE_Boost:BOOL=ON \
		    -D TPL_ENABLE_BoostLib:BOOL=ON \
		    -D TPL_ENABLE_BoostAlbLib:BOOL=ON \
			-D Boost_INCLUDE_DIRS:PATH=$BOOST_DIR/include \
			-D Boost_LIBRARY_DIRS:PATH=$BOOST_DIR/lib \
			-D BoostLib_INCLUDE_DIRS:PATH=$BOOST_DIR/include \
			-D BoostLib_LIBRARY_DIRS:PATH=$BOOST_DIR/lib \
			-D BoostAlbLib_INCLUDE_DIRS:PATH=$BOOST_DIR/include \
			-D BoostAlbLib_LIBRARY_DIRS:PATH=$BOOST_DIR/lib \
       \
            -D Trilinos_ENABLE_OpenMP:BOOL=ON \
            -D TPL_HWLOC_LIBRARIES:PATHNAME="${HWLOC_PATH}/lib/libhwloc.a" \
            -D TPL_HWLOC_INCLUDE_DIRS:PATHNAME="${HWLOC_PATH}/include" \
            -D TPL_ENABLE_HWLOC:STRING=ON \
            -D Trilinos_ENABLE_KokkosCore:BOOL=ON \
            -D Trilinos_ENABLE_KokkosContainers:BOOL=ON \
		\
		    -D TPL_ENABLE_Netcdf:STRING=ON \
			-D Netcdf_INCLUDE_DIRS:PATH=$NETCDF/include \
			-D Netcdf_LIBRARY_DIRS:PATH=$NETCDF/lib \
		    -D TPL_ENABLE_HDF5:STRING=ON \
		    -D HDF5_INCLUDE_DIRS:PATH="${HDFDIR}/include" \
		    -D TPL_HDF5_LIBRARIES:PATH="${HDFDIR}/lib/libhdf5_hl.a;${HDFDIR}/lib/libhdf5.a;${HDFDIR}/lib/libz.a" \
			-D Trilinos_EXTRA_LINK_FLAGS:STRING="-Wl,-rpath,$MKL_PATH/lib/mic -L$MKL_PATH/lib/mic -L${HDFDIR}/lib -lhdf5_hl -lhdf5 -lz -lm -lifcore" \
		\
		    -D TPL_ENABLE_Zlib:STRING=ON \
		    -D Zlib_INCLUDE_DIRS:PATH=$HDFDIR/include \
		    -D TPL_Zlib_LIBRARIES:PATH="$HDFDIR/lib/libz.a" \
		\
		    -D TPL_ENABLE_BLAS:STRING=ON \
		    -D TPL_ENABLE_LAPACK:STRING=ON \
		    -D TPL_BLAS_LIBRARIES:STRING="$LABLAS_LIBRARIES" \
		    -D TPL_LAPACK_LIBRARIES:STRING="$LABLAS_LIBRARIES" \
		\
		    -D TPL_ENABLE_ParMETIS:STRING=ON \
		    -D ParMETIS_INCLUDE_DIRS:PATH="${PARMETISDIR}/include" \
		    -D ParMETIS_LIBRARY_DIRS:PATH="${PARMETISDIR}/lib" \
		\
			-D CMAKE_INSTALL_PREFIX:PATH=$INSTALL_DIR \
		\
		    -D Trilinos_ENABLE_TriKota:BOOL=OFF \
            -D TPL_ENABLE_X11=OFF \
		\
		$EXTRA_ARGS \
		${TRILINOS_HOME}
		
		exit 0


* Build Trilinos

        make -j 8
        make install

## Build Albany

* Clone the repo

		cd /usr/local/src
		git clone git@github.com:gahansen/Albany.git
		cd Albany

* Configure the Albany build

		mkdir build
		cd build
		./do-configure

* CMake configure script `./do-configure`:

		#!/bin/sh
		
		export ALB_64BIT_INT=OFF
		export ALB_EPETRA=ON
		export ALB_SEE=OFF
		export ALB_ENABLE_SCOREC=ON
		export ALB_ENABLE_LCM=ON
		export ALB_ENABLE_LAME=ON
		export ALB_ENABLE_HYDRIDE=OFF
		export ALB_ENABLE_QCAD=OFF
		export ALB_ENABLE_MOR=OFF
		export ALB_ENABLE_ASCR=OFF
		export ALB_ENABLE_AERAS=OFF
		export ALB_ENABLE_FELIX=OFF
		export ALB_ENABLE_AlbanyCI=OFF
		export ALB_DEBUG=OFF
		export ALB_ENABLE_CHECK_FPE=OFF
		export ALB_ENABLE_SPECULATIVE=OFF
		export ALB_ENABLE_SG_MP=OFF
		export ALB_ENABLE_PERF_TESTS=ON
		export TRILINOS_INSTALL_DIR=/usr/local/mic/trilinos/MPI_REL_MIC
		export ALB_LAME_INC_DIR=/usr/local/mic/include
		export ALB_LAME_LIB_DIR=/usr/local/mic/lib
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
		      -D LAME_INCLUDE_DIR:FILEPATH="$ALB_LAME_INC_DIR" \
		      -D LAME_LIBRARY_DIR:FILEPATH="$ALB_LAME_LIB_DIR" \
		      -D ALBANY_CTEST_TIMEOUT:INTEGER=70 \
		      -D ENABLE_64BIT_INT:BOOL=${ALB_64BIT_INT} \
		      -D ENABLE_ALBANY_EPETRA_EXE:BOOL=${ALB_EPETRA} \
		      -D ENABLE_SEE:BOOL=${ALB_SEE} \
		      -D ALBANY_CXX_FLAGS:STRING=${ALB_FLAGS} \
		\
		..

* Build Albany
    
        make -j 8
        make install

