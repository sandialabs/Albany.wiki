Spack is a package manager for supercomputers, Linux, and macOS. It makes installing scientific software easy. With Spack, you can build a package with multiple versions, configurations, platforms, and compilers, and all of these builds can coexist on the same machine.

* SPACK web page https://spack.io
* SPACK documentation is at http://spack.readthedocs.io/en/latest/
* SPACK Google Group https://groups.google.com/forum/#!forum/spack
* Specific examples of ~/.spack/linux/compilers.yaml files are highlighted below

A working Albany build is supported in the E3SM fork of the spack repo: [https://github.com/E3SM-Project/spack](https://github.com/E3SM-Project/spack).

## Clone and setup SPACK fron E3SM-Project repo

		git clone git@github.com:E3SM-Project/spack.git
            cd spack
            git checkout albany 
		. share/spack/setup-env.sh

This approach requires uploading the ssh-keys for your machine to github (under Settings).  An alternative to the first line above is: ``https://github.com/E3SM-Project/spack.git`` if you prefer cloning using HTTPS instead of SSH, which does not require uploading ssh-keys.  
Note that spack will try to download and install packages from the web.  If your machine is behind a proxy, you will  need to set proxies (export http_proxy=..., export https_proxy=...) prior to running ```. share/spack/setup-env.sh''' above.

## Building Albany using SPACK

		spack install albany

* Note: If you plan to run the Albany regression tests post-build, you should keep the build stage files. SPACK will default to removing the build files after the install. The following command will preserve the build stage files

		spack install --keep-stage albany

## Determining the installed location of Albany

		spack location -i albany

## Misc SPACK installation notes

* Building some of the Albany dependencies might result in certificate errors. To ignore certificates, use the command

		spack --insecure install albany

  Note that ignoring ssh certificate issues can compromise your system's security.  Note that ``spack --insecure install albany`` is equivalent to ``spack -k install albany``. 

* To build Albany your current shell environment, instead of the SPACK environment

		spack install --dirty albany

* To build Albany using 16 processors with verbose build output

		spack install -j 16 -v albany

* To build Albany using spack on machines with proxies, care needs to be taken to set the proxies prior to attempting the build.  The following steps have worked in the past: 

                git clone git@github.com:SNLComputation/spack.git
                cd spack
                git checkout albany
                export http_proxy=http://wwwproxy.sandia.gov:80 [or other proxy]
                export https_proxy=http://wwwproxy.sandia.gov:80 [or other proxy]
                . share/spack/setup-env.sh
                spack --insecure install --dirty --keep-stage albany
The ``--insecure`` flag in particular is important, as it tells spack to ignore the SSL certificates on the machine where you are attempting to build.  

* To run the Albany regression tests post-build, change into the build stage directory and run them with CTest

		spack cd albany
        cd ../spack-build
		ctest

## Compilers.yaml Examples

### CEE-COMPUTE Machines at Sandia

		compilers:
		- compiler:
		    environment: {}
		    extra_rpaths: []
		    flags: {}
		    modules: []
		    operating_system: rhel6
		    paths:
		      cc: /sierra/sntools/SDK/compilers/clang/6.00-RHEL6/bin/clang
		      cxx: /sierra/sntools/SDK/compilers/clang/6.00-RHEL6/bin/clang++
		      f77: null
		      fc: null
		    spec: clang@6.0.0
		    target: x86_64
		- compiler:
		    environment:
		      set:
		        LD_LIBRARY_PATH : /sierra/sntools/SDK/compilers/gcc/5.4.0-RHEL6/lib:/sierra/sntools/SDK/compilers/gcc/5.4.0-RHEL6/lib64
		    extra_rpaths: []
		    flags: {}
		    modules: []
		    operating_system: rhel6
		    paths:
		      cc: /sierra/sntools/SDK/compilers/gcc/5.4.0-RHEL6/bin/gcc
		      cxx: /sierra/sntools/SDK/compilers/gcc/5.4.0-RHEL6/bin/g++
		      f77: /sierra/sntools/SDK/compilers/gcc/5.4.0-RHEL6/bin/gfortran
		      fc: /sierra/sntools/SDK/compilers/gcc/5.4.0-RHEL6/bin/gfortran
		    spec: gcc@5.4.0
		    target: x86_64
