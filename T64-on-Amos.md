# Obtain Third Party Libraries (TPLs) for Trilinos

* AMOS does not, in general, support file transfer from arbitrary websites.

* On a different machine (not AMOS), download the TPLs

        mkdir tpls
        cd tpls
        wget http://zlib.net/zlib-1.2.8.tar.gz
        wget http://www.hdfgroup.org/ftp/HDF5/releases/hdf5-1.8.11/src/hdf5-1.8.11.tar.gz
        wget ftp://ftp.unidata.ucar.edu/pub/netcdf/netcdf-4.3.2.tar.gz
        wget http://sourceforge.net/projects/boost/files/boost/1.55.0/boost_1_55_0.tar.gz
        wget http://glaros.dtc.umn.edu/gkhome/fetch/sw/parmetis/parmetis-4.0.3.tar.gz
        wget http://www.netlib.org/lapack/lapack-3.5.0.tgz
        wget http://crd-legacy.lbl.gov/~xiaoye/SuperLU/superlu_4.3.tar.gz

* scp the TPL tarballs to AMOS

        scp -r tpls cci:~/scratch/

# Set up your build environment

* On AMOS q,

        module load cmake/3.0.0
        module load gnu-4.7.2

# Install TPLs for Trilinos

## Building ZLib

* Version 1.2.8

        cd scratch/tpls
        tar -xzvf zlib-1.2.8.tar.gz
        cd zlib-1.2.8
        CC=mpicc CFLAGS=-O3 ./configure --64 --static \
        --prefix=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls
        make
        make install

## Building HDF5

* Version 1.8.11

        cd ~/scratch/tpls
        tar -xzvf hdf5-1.8.11.tar.gz
        cd hdf5-1.8.11
        ./configure CC=mpicc FC=mpif90 CXX=mpicxx \
        CXXFLAGS="-O3" CFLAGS="-O3" FCFLAGS="-O3" \
        --enable-parallel --enable-shared=no \
        --with-zlib=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls \
        --prefix=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls
        make -j 8
        make install

## Building Netcdf

* Version 4.3.2

        cd ~/scratch/tpls
        cd netcdf-4.3.2

* Edit the file `include/netcdf.h`. Make the following edits near line 228:

        #define NC_MAX_DIMS    65536    /* max dimensions per file */
        #define NC_MAX_ATTRS    8192    
        #define NC_MAX_VARS   524288    /* max variables per file */
        #define NC_MAX_NAME   256 
        #define NC_MAX_VAR_DIMS      8     /* max per variable dimensions */

* Configure and build

        mkdir build
        cd build
        export myprefix=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls
        cmake \
        -DCMAKE_C_COMPILER=mpicc \
        -DCMAKE_C_FLAGS="-I${myprefix}/include -O2" \
        -DCMAKE_EXE_LINKER_FLAGS="-L${myprefix}/lib -O2" \
        -DCMAKE_INSTALL_PREFIX=${myprefix} \
        -DENABLE_DAP=OFF -DBUILD_SHARED_LIBS=OFF -DENABLE_FSYNC=OFF -DENABLE_CDMREMOTE=OFF \
        -DENABLE_DOXYGEN=OFF -DENABLE_NETCDF_4=ON -DCMAKE_BUILD_TYPE=RELEASE -DENABLE_EXAMPLES=OFF \
        -DENABLE_TESTS=OFF -DCMAKE_SKIP_INSTALL_RPATH=ON \
        -DZLIB_INCLUDE_DIRS=${myprefix}/include \
        -DZLIB_LIBRARY=${myprefix}/lib/libz.a \
        -DBUILD_UTILITIES=OFF \
        ..
        make -j 8
        make install

## Building boost

* Version 1.53.0

* Build boost with the commands

        cd ~/scratch/tpls
        tar -xzvf boost_1_55_0.tar.gz
        cd boost_1_55_0
        echo "using gcc : 4.7.2 : /bgsys/drivers/ppcfloor/gnu-linux-4.7.2/bin/powerpc64-bgq-linux-g++ ;" \
        >> ./tools/build/v2/user-config.jam
        echo "using mpi : /bgsys/drivers/ppcfloor/comm/gcc/bin/mpicxx ;" \
        >> ./tools/build/v2/user-config.jam
        ./bootstrap.sh \
        --with-libraries=signals,regex,filesystem,system,mpi,serialization,thread,program_options,exception \
        --prefix=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls
        ./b2 -j 8
        ./b2 -j 8 install

## Building ParMetis

* Version 4.0.3
       
        cd ~/scratch/tpls
        tar -xzvf parmetis-4.0.3.tar.gz 
        cd parmetis-4.0.3/

* Edit 'metis.h' to use 'IDXTYPEWIDTH' of 64

        vi metis/include/metis.h 
        #define IDXTYPEWIDTH 64 

* Build using CMake

        cd build
        export metis=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls/parmetis-4.0.3/metis
        cmake \
        -DCMAKE_INSTALL_PREFIX=/gpfs/u/home/PGES/PGESgnzw/scratch/tpls \
        -DMETIS_PATH=$metis \
        -DGKLIB_PATH=$metis/GKlib \
        -DCMAKE_C_COMPILER=mpicc \
        -DCMAKE_CXX_COMPILER=mpicxx \
        ..
        make -j 8
        make install
        cp libmetis/libmetis.a /gpfs/u/home/PGES/PGESgnzw/scratch/tpls/lib
        cp $metis/include/metis.h /gpfs/u/home/PGES/PGESgnzw/scratch/tpls/include

## Building BLAS/LAPACK

* Version 3.5.0

        cd ~/scratch/tpls
        tar -xzvf lapack-3.5.0.tgz

## Building SuperLU

* Version 4.3

        cd ${HOME}/scratch
        tar -xzvf superlu_4.3.tar.gz
        cd SuperLU_4.3/
        mkdir /usr/local/xcode/SuperLU_4.3
        mkdir /usr/local/xcode/SuperLU_4.3/include
        mkdir /usr/local/xcode/SuperLU_4.3/lib

* Edit *make.inc* for your machine and environment

        PLAT = _linux
        SuperLUroot     = ${HOME}/barn-shared/gcc/SuperLU_4.3
        SUPERLULIB      = $(SuperLUroot)/lib/libsuperlu_4.3.a
        TMGLIB          = libtmglib.a
        BLASDEF         = -DUSE_VENDOR_BLAS
        BLASLIB         = -L/bgsys/apps/CCNI/blas -lblas
        LIBS            = $(SUPERLULIB) $(BLASLIB)
        ARCH            = ar
        ARCHFLAGS       = cr
        RANLIB          = ranlib
        CC              = mpicc
        CFLAGS          = -DPRNTlevel=0 -O3
        NOOPTS          =
        FORTRAN         = mpif90
        FFLAGS          = -O3
        LOADER          = $(CC)
        LOADOPTS        =
        CDEFS           = -DNoChange
        MATLAB          =

* Build SuperLU

        make -j 4
        cd SRC
        cp *.h ${HOME}/barn-shared/gcc/include

# Build Trilinos 

* do-configure script

        #!/bin/sh
        export PREFIX_DIR=/gpfs/u/home/PGES/PGESgnzw/barn-shared/gcc
        export TRILINOS_HOME=/gpfs/u/home/PGES/PGESgnzw/scratch/publicTrilinos
        cmake \
        -D CMAKE_BUILD_TYPE:STRING=NONE \
        -D CMAKE_CXX_FLAGS:STRING="-O3 -w" \
        -D CMAKE_C_FLAGS:STRING="-O3 -w" \
        -D CMAKE_Fortran_FLAGS:STRING="-O3 -w" \
        -D CMAKE_VERBOSE_MAKEFILE:BOOL=OFF \
        -D CMAKE_INSTALL_PREFIX:PATH="${HOME}/barn-shared/Trilinos" \
        \
        -D Trilinos_CONFIGURE_OPTIONS_FILE:FILEPATH="${TRILINOS_HOME}/sampleScripts/AlbanySettings.cmake" \
        -D Trilinos_VERBOSE_CONFIGURE:BOOL=OFF \
        -D Trilinos_ENABLE_EXPLICIT_INSTANTIATION:BOOL=ON \
        -D Trilinos_ASSERT_MISSING_PACKAGES:BOOL=OFF \
        \
        -D TPL_ENABLE_MPI:BOOL=ON \
        -D MPI_BASE_DIR:PATH="/bgsys/drivers/ppcfloor/comm/gcc" \
        \
        -D CMAKE_CXX_COMPILER:FILEPATH="/bgsys/drivers/ppcfloor/comm/gcc/bin/mpicxx" \
        -D CMAKE_C_COMPILER:FILEPATH="/bgsys/drivers/ppcfloor/comm/gcc/bin/mpicc" \
        -D CMAKE_Fortran_COMPILER:FILEPATH="/bgsys/drivers/ppcfloor/comm/gcc/bin/mpif77" \
        \
        -D TPL_ENABLE_Matio:BOOL=OFF \
        -D SEACAS_ENABLE_SEACASSVDI:BOOL=OFF \
        -D Trilinos_ENABLE_SEACASFastq:BOOL=OFF \
        -D Trilinos_ENABLE_SEACASBlot:BOOL=OFF \
        -D Trilinos_ENABLE_SEACASPLT:BOOL=OFF \
        -D TPL_ENABLE_X11:BOOL=OFF \
        -D TPL_ENABLE_Matio:BOOL=OFF \
        -D TPL_FIND_SHARED_LIBS:BOOL=OFF \
        \
        -D Boost_INCLUDE_DIRS:PATH="${PREFIX_DIR}/include" \
        -D BoostAlbLib_INCLUDE_DIRS:PATH="${PREFIX_DIR}/include" \
        -D Boost_LIBRARY_DIRS:PATH="${PREFIX_DIR}/lib" \
        -D BoostAlbLib_LIBRARY_DIRS:PATH="${PREFIX_DIR}/lib" \
        \
        -D TPL_ENABLE_Netcdf:STRING=ON \
        -D Netcdf_INCLUDE_DIRS:PATH="${PREFIX_DIR}/parallel/include" \
        -D Netcdf_LIBRARY_DIRS:PATH="${PREFIX_DIR}/parallel/lib" \
        -D TPL_Netcdf_LIBRARIES:STRING="${HOME}/barn-shared/parallel/lib/libnetcdf.a;${HOME}/barn-shared/parallel/lib/libhdf5_hl.a;${HOME}/barn-shared/parallel/lib/libhdf5.a" \
        \
        -D TPL_ENABLE_HDF5:STRING=ON \
        -D HDF5_INCLUDE_DIRS:PATH="${PREFIX_DIR}/parallel/include" \
        -D HDF5_LIBRARY_DIRS:PATH="${PREFIX_DIR}/parallel/lib" \
        \
        -D TPL_ENABLE_Zlib:STRING=ON \
        -D Zlib_INCLUDE_DIRS:PATH="${PREFIX_DIR}/include" \
        -D Zlib_LIBRARY_DIRS:PATH="${PREFIX_DIR}/lib" \
        \
        -D TPL_ENABLE_BLAS:STRING=ON \
        -D BLAS_LIBRARY_DIRS:FILEPATH="${PREFIX_DIR}/lib" \
        -D TPL_ENABLE_LAPACK:STRING=ON \
        -D LAPACK_LIBRARY_DIRS:FILEPATH="${PREFIX_DIR}/lib" \
        \
        -D TPL_ENABLE_ParMETIS:STRING=ON \
        -D ParMETIS_INCLUDE_DIRS:PATH="${PREFIX_DIR}/include" \
        -D ParMETIS_LIBRARY_DIRS:PATH="${PREFIX_DIR}/lib" \
        -D Trilinos_EXTRA_REPOSITORIES:STRING=SCOREC \
        \
        -D Zoltan_ENABLE_ULONG_IDS:BOOL=ON \
        \
        -D Trilinos_ENABLE_SCOREC:BOOL=ON \
        -D SCOREC_DISABLE_STRONG_WARNINGS:BOOL=ON \
        \ 
        -D TPL_ENABLE_SuperLU:STRING=ON \
        -D SuperLU_INCLUDE_DIRS:PATH="${PREFIX_DIR}/SuperLU_4.3/include" \
        -D SuperLU_LIBRARY_DIRS:PATH="${PREFIX_DIR}/SuperLU_4.3/lib" \
        \
        -D Trilinos_ENABLE_ThyraTpetraAdapters:BOOL=ON \
        -D Trilinos_ENABLE_Ifpack2:BOOL=ON \
        -D Trilinos_ENABLE_Amesos2:BOOL=ON \
        -D Trilinos_ENABLE_MueLu:BOOL=ON \
        -D Teuchos_ENABLE_COMPLEX:BOOL=OFF \
        \
        ${TRILINOS_HOME}

* Build Trilinos

        make -j 4
        make install

## Build Albany

* CMake configure script:

        #!/bin/sh
        #
        export ALB_ENABLE_SCOREC=ON
        export ALB_ENABLE_LCM=ON
        export ALB_ENABLE_MOR=OFF
        export ALB_ENABLE_SPECULATIVE=OFF
        export ALB_ENABLE_LAME=OFF
        export ALB_ENABLE_SG_MP=OFF
        export ALB_ENABLE_INSTALL=ON
        export TRILINOS_INSTALL_DIR=${HOME}/barn-shared/Trilinos
        export ALBANY_INSTALL_DIR=${HOME}/barn-shared/Albany

        cmake28 \
        -D ALBANY_TRILINOS_DIR:FILEPATH="$TRILINOS_INSTALL_DIR" \
        -D ENABLE_LCM:BOOL=${ALB_ENABLE_LCM} \
        -D ENABLE_LCM_SPECULATIVE:BOOL=${ALB_ENABLE_SPECULATIVE} \
        -D ENABLE_SCOREC:BOOL=${ALB_ENABLE_SCOREC} \
        -D ENABLE_MOR:BOOL=${ALB_ENABLE_MOR} \
        -D ENABLE_SG_MP:BOOL=${ALB_ENABLE_SG_MP} \
        -D ENABLE_INSTALL:BOOL=${ALB_ENABLE_INSTALL} \
        -D CMAKE_INSTALL_PREFIX:FILEPATH=${ALBANY_INSTALL_DIR} \
        -D ALBANY_MPI_OPTIONS:BOOL=ON \
        -D ALBANY_MPI_EXEC:STRING="srun" \
        -D ALBANY_MPI_EXEC_NUMPROCS_FLAG:STRING="-n" \
        -D ALBANY_MPI_EXEC_MAX_NUMPROCS:STRING="4" \
        -D ALBANY_MPI_LEADING_OPTIONS:STRING="--output=test_output.out;--time=10" \
        \
        ../

* Build Albany
    
        make -j 4
        make install