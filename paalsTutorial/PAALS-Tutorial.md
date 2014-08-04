[SimModSuite]: http://www.simmetrix.com/products/SimulationModelingSuite/main.html
[SimModeler]: http://www.simmetrix.com/products/SimulationApplicationSuite/SimModeler/SimModeler.html
[ATPESCDIR]: /projects/FASTMath/ATPESC-2014/

## Exercise 1 - Parallel Mesh Generation 
* Demonstrates
  * Simmetrix Parallel Mesh Generation
  * Software
    * [SimModSuite]
    * [SimModeler]
  * Algorithms
* Link to the source code
  * <code>/projects/FASTMath/ATPESC-2014/install/scorec/src/generate.cc</code>
  * <code>/projects/FASTMath/ATPESC-2014/install/scorec/src/render.cc</code>
* Example data files
  * Executable: <code>/projects/FASTMath/ATPESC-2014/install/scorec/bin/generate</code>
  * Input files: <code>/projects/FASTMath/ATPESC-2014/examples/paals/ex1/upright.smd</code>
  * Output files: <code>/projects/FASTMath/ATPESC-2014/examples/paals/ex1/out.tar.gz</code>
* Executing the example
  * Execution time: 6 mins 
  * Number of cores: 128
  * Number of nodes: 16
  * Setup
<pre>
mkdir $HOME/paals
cd $HOME/paals
cp -r /projects/FASTMath/ATPESC-2014/examples/paals/ex1/ .
cd ex1
</pre>
  * Run the mesh generation tools and write scorec mesh files and paraview files.
<pre>
qsub -A ATPESC14 -q ATPESC -n $((128/8)) --mode c8 --proccount 128 -t 10 ./generate upright.smd 13M
</pre>
* Expected/Sample Output 
  * See <code>out.txt</code> 

## Exercise 2 - Mesh Visualization
<table align="right">
<caption align="bottom">190k element mesh of upright model.</caption>
<tr><td><img width=200 align="right" src="https://github.com/gahansen/Albany/wiki/images/uprightMesh190k.png"></td></tr>
</table> 
* Download ParaView
  * [Download ParaView](http://www.paraview.org/paraview/resources/software.php)
  * Transfer the <code>*VTK</code> directories to your machine 
  * Load all three meshes
    * Select the folder icon in the top left then browse to your home directory and select one of the <code>*VTK/.pvtu</code> files.  
    * Click 'Apply' to display the mesh.
  * Expected/Sample Output 
    * Each part is shaded with a different color.  Note how structured the geometric partitioning is compared to the graph based partitions.

## Exercise 3 - Partitioning

* Demonstrates
  * SCOREC API interfacing with Zoltan to control mesh partitioning
  * Software
    * [SCOREC](https://github.com/SCOREC/core)      
    * [ParMA](http://www.fastmath-scidac.org/research/parma-unstructured-mesh-partitioning-using-adjacencies.html)
    * [Zoltan](http://www.cs.sandia.gov/Zoltan/)
    * [ParMetis](http://glaros.dtc.umn.edu/gkhome/views/metis)
  * Algorithms
    * [Multi-level graph partitioning](http://glaros.dtc.umn.edu/gkhome/node/110)
    * [Recursive Inertial Bisection (RIB)](http://www.cs.sandia.gov/Zoltan/ug_html/ug_alg_rib.html)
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
  * Transfer the <code>*vtu</code> files as was done in [[Exercise 2]].  Note the differences between the three partitioning methods in the final mesh imbalance and the execution time

## Exercise 4 - J2 Plasticity

## Exercise 5 - Adaptive J2 Plasticity
* Demonstrates
  * PAALS adaptive loop using a plasticity model
  * Software
    * [PAALS](http://www.fastmath-scidac.org/research/parallel-albany-adaptive-loop-scorec.html)
      * [Albany](https://gahansen.github.io/Albany/)
        * [Trilinos](http://trilinos.sandia.gov/)
      * [SCOREC](https://github.com/SCOREC/core)
        * [MeshAdapt](http://www.fastmath-scidac.org/research/meshadapt-unstructured-high-order-mesh-adaptation-procedure.html)
        * [ParMA](http://www.fastmath-scidac.org/research/parma-unstructured-mesh-partitioning-using-adjacencies.html)
        * [Zoltan](http://www.cs.sandia.gov/Zoltan/)
        * [ParMetis](http://glaros.dtc.umn.edu/gkhome/views/metis)
  * Algorithms
    * one
    * two
* Link to the source code
  * test/foo.c
* Example data files
  * Executable: <code>/projects/FASTMath/ATPESC-2014/paals/bin/albany</code>
  * Input files: <code>/projects/FASTMath/ATPESC-2014/paals/ex4/j2Adapt.tar.gz</code>
  * Output files: <code>/projects/FASTMath/ATPESC-2014/paals/ex4/output/</code>
* Executing the example
  * Execution time: 30 mins 
  * Number of cores: 256
  * Setup UPDATE THIS <pre> 
tar xzf afosr_60e3tets_2p.tar.gz 
</pre>

| **0** | **2** | **4** | 
|:--:|:--:|:--:|
|<a href="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0000.png"><img width=200 src="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0000.png"></a> | <a href="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0002.png"><img width=200 src="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0002.png"></a> | <a href="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0004.png"><img width=200 src="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0004.png"></a> | 
|**6** | **8** | **10** |
|<a href="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0006.png"><img width=200 src="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0006.png"></a> | <a href="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0008.png"><img width=200 src="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0008.png"></a> | <a href="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0010.png"><img width=200 src="https://github.com/gahansen/Albany/wiki/images/upAdaptJ2/0010.png"></a> |

Model deformation at even numbered load steps of adaptive loop.  The partitioning of the mesh is shown in each figure with the mesh element color assignment.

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

* Albany 
  * M. Gee, C. Siefert, J. Hu, R. Tuminaro, and M. Sala. **ML 5.0 smoothed aggregation users guide**. Technical Report SAND2006-2649, Sandia National Laboratories, 2006
  * Qiushi Chen, Jakob T. Ostien, Glen Hansen. **Development of a Used Fuel Cladding Damage Model Incorporating Circumferential and Radial Hydride Responses**. Journal of Nuclear Materials, Submitted. Technical Report SAND2013-5907J
  * Glen A. Hansen, Jake T. Ostien, and Qiushi Chen. **NEAMS VLTS Project: Level 2 milestone summary**. Technical Report SAND2012-5808, Sandia National Laboratories, 2012
  * Michael A. Heroux, Roscoe A. Bartlett, Vicki E. Howle, Robert J. Hoekstra, Jonathan J. Hu, Tamara G. Kolda, Richard B. Lehoucq, Kevin R. Long, Roger P. Pawlowski, Eric T. Phipps, Andrew G. Salinger, Heidi K. Thornquist, Ray S. Tuminaro, James M. Willenbring, Alan Williams, and Kendall S. Stanley. **An overview of the Trilinos package**. ACM Trans. Math. Softw., 31(3):397–423, 2005. http://trilinos.sandia.gov
  * Roger P. Pawlowski, Eric T. Phipps, and Andrew G. Salinger. **Automating embedded analysis capabilities and managing software complexity in multiphysics simulation, Part I: Template-based generic programming**. Scientific Programming, 20(2):197–219, 01 2012. doi: 10.3233/SPR-2012-0350. URL http://dx.doi.org/10. 3233/SPR-2012-0350
  * Roger P. Pawlowski, Eric T. Phipps, Andrew G. Salinger, Steven J. Owen, Christopher M. Siefert, and Matthew L. Staten. **Automating embedded analysis ca- pabilities and managing software complexity in multiphysics simulation, Part II: Application to partial differential equations**. Scientific Programming, 20(3):327– 345,	01	2012.	doi:	10.3233/SPR-2012-0351.	URL http://dx.doi.org/10.3233/SPR-2012-0351
  * Eric Phipps. **A path forward to embedded sensitivity analysis, uncertainty quantification and optimization**.	https://cfwebprod.sandia.gov/cfdocs/CCIM/docs/Phipps_Embedded_SA_UQ_Opt_web.pdf
  * Eric Phipps and Roger Pawlowski. **Efficient expression templates for operator overloading-based automatic differentiation**. Preprint, 2012. http://arxiv.org/abs/1205.3506v1
  * Eric Phipps, H. Carter Edwards, Jonathan Hu, and Jakob T. Ostien. **Exploring emerging manycore architectures for uncertainty quantification through embedded stochastic Galerkin methods**. International Journal of Computer Mathematics, 0:1–24, 2012. Submitted. Technical Report SAND2013-0608J.
  * A. Salinger et al. **Albany website**. https://software.sandia.gov/albany.