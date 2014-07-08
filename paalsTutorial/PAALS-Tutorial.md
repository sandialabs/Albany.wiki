<!---
Markdown reference 
http://nestacms.com/docs/creating-content/markdown-cheat-sheet
Also see the ? icon above 
-->
## Exercise 1 - Parallel Mesh Generation 

* Demonstrates
  * Simmetrix Parallel Mesh Generation
  * Software
    * "Simmetrix":http://simmetrix.com/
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

## Exercise 3 - J2 Plasticity

## Exercise 4 - Adaptive J2 Plasticity

## Additional References

* PUMI tools
  * M. Zhou, O. Sahni, T. Xie, M.S. Shephard and K.E. Jansen, **Unstructured Mesh Partition Improvement for Implicit Finite Element at Extreme Scale**, Journal of Supercomputing, 59(3): 1218-1228, 2012. DOI 10.1007s11227-010-0521-0
  * M. Zhou, T. Xie, S. Seol, M.S. Shephard, O. Sahni and K.E. Jansen, **Tools to Support Mesh Adaptation on Massively Parallel Computers**, Engineering with Computers, 28(3):287-301, 2012. DOI: 10.1007s00366-011-0218-x
  * M. Zhou, O. Sahni, M.S. Shephard, K.D. Devine and K.E. Jansen, **Controlling unstructured mesh partitions for massively parallel simulations**, SIAM J. Sci. Comp., 32(6):3201-3227, 2010. DOI: 10.1137090777323
  * M. Zhou, O. Sahni, H.J. Kim, C.A. Figueroa, C.A. Taylor, M.S. Shephard, and K.E. Jansen, **Cardiovascular Flow Simulation at Extreme Scale**, Computational Mechanics, 46:71-82, 2010. DOI: 10.1007s00466-009-0450-z

* Mesh data and geometry interactions
  * Seol, E.S. and Shephard, M.S., **Efficient distributed mesh data structure for parallel automated adaptive analysis**, Engineering with Computers, 22(3-4):197-213, 2006, DOI: 10.1007s00366-006-0048-4
  * Beall, M.W., Walsh, J. and Shephard, M.S, **A comparison of techniques for geometry access related to mesh generation**, Engineering with Computers, 20(3):210-221, 2004, DOI: 10.1007s00366-004-0289-z. 
  * Beall, M.W. and Shephard, M.S., **A general topology-based mesh data structure**, Int. J. Numer. Meth. Engng., 40(9):1573-1596, 1997, DOI: 10.1002(SICI)1097-0207(19970515)40:9<1573::AID-NME128>3.0.CO;2-9.

* Adaptivity
  * "Aleksandr Ovcharenko, **Parallel Anisotropic Mesh Adaptation with Boundary Layers**, Ph.D. Dissertation, RPI, 2012":http://www.scorec.rpi.edu/REPORTS/2012-20.pdf 
  * Q. Lu, M.S. Shephard, S. Tendulkar and M.W. Beall, **Parallel Curved Mesh Adaptation for Large Scale High-Order Finite Element Simulations**, Proc. 21 Roundtable, Springer, NY, pp. 419-436, 2012, DOI 10.1007978-3-642-33573-0.
  * A. Ovcharenko, K. Chitale, O. Sahni, K.E. Jansen and M.S. Shephard, S. Tendulkar and M.W. Beall, **Parallel Adaptive Boundary Layer Meshing for CFD Analysis**, Proc. 21st International Meshing Roundtable, Springer, NY, pp. 437-455, 2012, DOI 10.1007978-3-642-33573-0
  * X.-J. Luo, M.S. Shephard, L.-Q. Lee and C. Ng, **Moving Curved Mesh Adaption for Higher Order Finite Element Simulations**, Engineering with Computers, 27(1):41-50, 2011. DOI: 10.1007/s00366-010-0179-5
  * O. Sahni, X.J. Luo, K.E. Jansen, M.S. Shephard, **Curved Boundary Layer Meshing for Adaptive Viscous Flow Simulations**, Finite Elements in Analysis and Design, 46:132-139, 2010. DOI: 10.1007/s00366-008-0095-0
  * Alauzet, F., Li, X., Seol, E.S. and Shephard, M.S., **Parallel Anisotropic 3D Mesh Adaptation by Mesh Modification**, Engineering with Computers, 21(3):247-258, 2006, DOI: 10.1007s00366-005-0009-3
  * Li, X., Shephard, M.S. and Beall, M.W., **3-D Anisotropic Mesh Adaptation by Mesh Modifications**, Comp. Meth. Appl. Mech. Engng., 194(48-49):4915-4950, 2005, doi:10.1016/j.cma.2004.11.019
  * Li, X., Shephard, M.S. and Beall, M.W., **Accounting for curved domains in mesh adaptation**, International Journal for Numerical Methods in Engineering, 58:246-276, 2003, DOI: 10.1002/nme.772