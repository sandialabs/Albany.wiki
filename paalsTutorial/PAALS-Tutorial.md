## Exercise 1 - Parallel Mesh Generation 

## Exercise 2 - Partitioning

* Demonstrates
  * SCOREC API interfacing with Zoltan to control mesh partitioning
  * Software
    * "SCOREC":https://github.com/SCOREC/core
    * "Zoltan":http://www.cs.sandia.gov/Zoltan/
    * "ParMetis":http://glaros.dtc.umn.edu/gkhome/views/metis
  * Algorithms
    * "Multi-level graph partitioning":http://glaros.dtc.umn.edu/gkhome/node/110
    * "Recursive Inertial Bisection (RIB)":http://www.cs.sandia.gov/Zoltan/ug_html/ug_alg_rib.html
* Link to the source code
  * test/zsplit.cc
* Example data files
  * Executable: <code>/some/path/paals/bin/zsplit</code>
  * Input files: <code>/some/path/paals/ex1/someMesh.tar.gz</code>
  * Output files: <code>/some/path/paals/ex1/output/</code>
* Executing the example
  * Execution time: 1-2 mins per tool
  * Number of cores: XYZ
  * Setup UPDATE THIS <pre> 
soft delete +mpiwrapper-gcc
soft add +mpiwrapper-xl
mkdir $HOME/pumi
cd $HOME/pumi
cp -r /gpfs/vesta-fs0/projects/FASTMath/examples/pumi/ex1 .
cd ex1
tar xzf afosr_60e3tets_2p.tar.gz 
</pre>
  * Run the partitioning tools and write Parview (<code>*VTK/*vtu</code>) files.
* Expected/Sample Output 
* Examining results
  * Note the differences between the three partitioning methods in the final mesh imbalance and the execution time

## Exercise 3 - Partitioning



