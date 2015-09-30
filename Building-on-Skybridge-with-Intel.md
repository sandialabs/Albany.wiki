Building Trilinos/Albany on Skybridge with Intel requires third-party libraries Boost, HDF5, and NetCDF.  To begin, we set up the modules:

    module purge
    module load intel/14.0
    module load openmpi-intel/1.8

### Building Boost
Boost versions >= 1.55 don't mix with Intel 14.0, so we use Boost v1.54.
    mkdir $HOME/boost-1.54-intel
    tar xzvf $HOME/boost_1_54_0.tar.gz
    cd $HOME/boost_1_54_0
    ./bootstrap.sh --prefix=$HOME/boost-1.54-intel --with-toolset=intel-linux
Edit the `project-config.jam` text file to add the MPI line below:
    if ! intel-linux in [ feature.values <toolset> ]
    {
        using intel-linux ;
        using mli : /opt/openmpi-1.8-intel/bin/mpicxx ;
    }
Back in terminal, build and install with `b2`.
    ./b2 -j 8
    ./b2 install

### Building HDF5 
    mkdir $HOME/hdf5-1.8.12-intel
    tar xzvf $HOME/hdf5-1.8.12.tar.gz
    cd $HOME/hdf5-1.8.12
    ./configure --prefix=$HOME/hdf5-1.8.12-intel --enable-parallel CC=mpicc CFLAGS=-fpic CXX=mpicxx CXXFLAGS=-fpic FC=mpifort FCFLAGS=-fpic
    make -j 8
    make install

If you find linking problems while building HDF5, try using the CMake GUI.
    mkdir build
    cd build
    ccmake ..
Edit the individual lines to show the correct paths and options.

### Building NetCDF
    mkdir $HOME/netcdf-4.3.2-intel
    tar xzvf $HOME/netcdf-4.3.2.tar.gz
    cd $HOME/netcdf-4.3.2.tar.gz
    ./configure --prefix=$HOME/netcdf-4.3.2-intel --enable-netcdf-4 --disable-dap CC=mpicc CXX=mpicxx FC=mpifort CPPFLAGS="-I$HOME/hdf5-1.8.12-intel/include" CFLAGS=-fpic LDFLAGS="-L$HOME/hdf5-1.8.12-intel/lib" CXXFLAGS=-fpic FCFLAGS=-fpic
    make -j 8
    make install

### Building Trilinos
Use the configure script provided by [Albany:Building Trilinos](https://github.com/gahansen/Albany/wiki/Albany:-Building-Trilinos).