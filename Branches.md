
Currently there are **three branches** of Albany.  As of Thursday, November 6, 2014, following a restructuring of Albany, they are: 

1. **The epetra branch** (a.k.a "**old Albany**", formerly the "master" branch): original Albany branch based on the [Epetra](http://trilinos.org/packages/epetra/) package of Trilinos for distributed matrix/vector operations, the [Ifpack](http://trilinos.org/packages/ifpack/) and [ML](http://trilinos.org/packages/ml/) packages of Trilinos for preconditioners, the [Zoltan](http://trilinos.org/packages/zoltan/) package of Trilinos for graph partitioning, the [Amesos](http://trilinos.org/packages/amesos/) package of Trilinos for direct linear solvers, and the STK package of Trilinos for discretizations. 

2. **The tpetra branch** (a.k.a. the "**old tpetra**" branch): a branch of Albany, started in 2012, that allows the use of the "next-generation"  templated linear algebra capabilities in Trilinos based on the [Kokkos](http://trilinos.org/packages/kokkos/) performance-portable shared-memory parallel programming model and data containers.  These include the [Tpetra](http://trilinos.org/packages/tpetra/) package of Trilinos for distributed matrix/vector operations, the [Ifpack2](http://trilinos.org/packages/ifpack2/) and [MueLu](http://trilinos.org/packages/muelu/) packages of Trilinos for preconditioners, the [Zoltan2](http://trilinos.org/packages/zoltan2/) package of Trilinos for graph partitioning, and the [Amesos2](http://trilinos.org/packages/amesos2/) package of Trilinos for direct linear solvers.  This branch uses the STKClassic package of Trilinos for discretizations.  All Epetra-based packages available in the master branch of Albany exist in this branch in addition to their Tpetra counterparts.   

3. [**The master branch**](New-Albany-Master-Branch) (a.k.a. "**new Albany**", formerly the "temporary \_tpetra \_newSTK" branch): a branch of Albany with the same capabilities as the tpetra branch, but based on the STK package of Trilinos for discretizations. 

4. [**The tpetra_kokkos branch**](https://github.com/gahansen/Albany/wiki/tpetra_kokkos): a branch of Albany based on new Phalanx/Kokkos package, where Shards array's have been replaced with Kokkos:View's. More information can be find [here](https://github.com/gahansen/Albany/wiki/tpetra_kokkos). 


**_We ask that Albany developers NOT commit to the tpetra or epetra branchs of Albany, which are deprecated as of Thursday, November 6, 2014.  All development should be done in the master branch ("new Albany")._**  

####*Information on the "new" Albany (master branch)*  

On Thursday, November 6, 2014, the following restructuring of Albany was done: 

* The old (original) master branch of Albany was renamed "epetra".  We refer to this branch also as "old Albany". 

* The temporary\_tpetra\_newSTK branch of Albany was be renamed "master".   We refer to this branch also as "new Albany".

**_A change to your Trilinos configuration scripts is required for you to build the "new" (current) master branch of Albany!_**  

* More information  on the "new Albany" can be found [here](New-Albany-Master-Branch).   

* Instructions on how to modify your current Albany script to be able to build the new Albany can be found [here](Building-new-Albany-if-you-can-already-build-old-Albany).

All capabilities available in the "old" master branch of Albany should work as expected in the new master branch.  If you encounter any problems, or have any questions/comments regarding the new "master" branch of Albany, please contact **Andrew Bradley** (ambradl@sandia.gov), who has graciously volunteered to be the first point of contact (POC).  Additional POCs are: **Irina Kalashnikova** (ikalash@sandia.gov) and **Glen Hansen** (gahanse@sandia.gov).   

