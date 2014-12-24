 The tpetra_kokkos branch was created in 2014 and is branch of Albany that is based on new Phalanx/Kokkos package. The branch has the same capabilities as current master branch + performance portability across multicore architecture (Intel Phi, Nvidia GPUs, multicore CPUs etc.). 

_**This branch is till under development so please don't use it unless you are one of the branch developers.**_

In purpose to use this branch today you need to have an access to our collaboration repository of Trilinos with Phalanx/Kokkos and Intrepid/Kokkos packages (panzer_kokkos).

Instructions for getting access to panzer_kokkos repository: 

1) Please contact Roger Pawlowski (rppawlo@sandia.gov) or Irina Demeshko (ipdemes@sandia.gov) for getting access to the repositories. 

2) Then  do next in you Trilinos source directory: 

git remote add roger software-login.sandia.gov:/home/rppawlo/Trilinos

git fetch  roger

git branch -a

git checkout --track roger/panzer_kokkos


Cmake configure script for building Trilinos in this branch requires some additional cmake flags. Please use this configure script as a reference. 
    `
     TRILINOS_HOME=TrilinosDir/Trilinos
     BOOSTDIR=/path_to_boost/boost_1_55
     NETCDF=/path_to_netcdf/netcdf
     HDFDIR=/path_to_hdf5/hdf5

    `
   

