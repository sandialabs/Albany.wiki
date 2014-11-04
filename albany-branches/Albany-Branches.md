###Albany Branches

Currently there are three branches of Albany: 

1. [master](https://github.com/gahansen/Albany/wiki/albany-branches/Albany-Epetra-Branch-(old-master)): standard Albany branch based on the [Epetra](http://trilinos.org/packages/epetra/) package of Trilinos for distributed matrix/vector operations, the [Ifpack](http://trilinos.org/packages/ifpack/) and [ML](http://trilinos.org/packages/ml/) packages of Trilinos for preconditioners, the [Zoltan](http://trilinos.org/packages/zoltan/) package of Trilinos for graph partitioning, the [Amesos](http://trilinos.org/packages/amesos/) package of Trilinos for direct linear solvers, and the STK package of Trilinos for discretizations. 

2. [tpetra](https://github.com/gahansen/Albany/wiki/albany-branches/Albany-Tpetra-STKClassic-Branch): a branch of Albany, started in 2012, that allows the use of the "next-generation"  templated linear algebra capabilities in Trilinos based on the [Kokkos](http://trilinos.org/packages/kokkos/) performance-portable shared-memory parallel programming model and data containers.  These include the [Tpetra](http://trilinos.org/packages/tpetra/) package of Trilinos for distributed matrix/vector operations, the [Ifpack2](http://trilinos.org/packages/ifpack2/) and [MueLu](http://trilinos.org/packages/muelu/) packages of Trilinos for preconditioners, the [Zoltan2](http://trilinos.org/packages/zoltan2/) package of Trilinos for graph partitioning, and the [Amesos2](http://trilinos.org/packages/amesos2/) package of Trilinos for direct linear solvers.  This branch uses the STKClassic package of Trilinos for discretizations.  All Epetra-based packages available in the master branch of Albany exist in this branch in addition to their Tpetra counterparts.   

3. [temporary \_tpetra \_newSTK](https://github.com/gahansen/Albany/wiki/albany-branches/Albany-Tpetra-STK-Branch-(new-master)): a branch of Albany with the same capabilities as the tpetra branch, but based on the STK package of Trilinos for discretizations.  



####*Important News Regarding Impending Changes to the Albany Branches*  

On Friday, November 7, 2014, there will be some restructuring of these branches.  In particular, 

* The current master branch will be renamed "epetra". 

* The temporary\_tpetra\_newSTK branch will be renamed "master". 

A change to your Trilinos build scripts is required once this restructuring occurs.  More information can be found [here](Albany-tpetra-branch-stk).   

All capabilities currently available in Albany should work as expected following the transition.  If you encounter any problems, or have any questions/comments regarding the new "master" branch of Albany, please contact Andrew Bradley (ambradl@sandia.gov), who has graciously volunteered to be the first point of contact (POC).  Additional POCs are: Irina Kalashnikova (ikalash@sandia.gov) and Glen Hansen (gahanse@sandia.gov).   

