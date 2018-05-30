Spack is a package manager for supercomputers, Linux, and macOS. It makes installing scientific software easy. With Spack, you can build a package with multiple versions, configurations, platforms, and compilers, and all of these builds can coexist on the same machine.

### NOTE: SPACK support is a work in progress, it does not function as yet!

* SPACK web page https://spack.io
* SPACK documentation is at http://spack.readthedocs.io/en/latest/
* SPACK Google Group https://groups.google.com/forum/#!forum/spack

## Install SPACK

		git clone https://github.com/spack/spack
		. share/spack/setup-env.sh
		make install

## Building Albany using SPACK

		spack install albany

* Note: If you plan to run the Albany regression tests post-build, you should keep the build stage files. SPACK will default to removing the build files after the install. The following command will preserve the build stage files

		spack install --keep-stage albany

## Determining the installed location of Albany

		spack location -i albany

## Other notes

* Building some of the Albany dependencies might result in certificate errors. To ignore certificates, use the command

		spack --insecure install albany

  Note that ignoring ssh certificate issues can compromise your system's security.

* To build Albany your current shell environment, instead of the SPACK environment

		spack install --dirty albany

* To build Albany using 16 processors with verbose build output

		spack install -j 16 -v albany

* To run the Albany regression tests post-build, change into the build stage directory and run them with CTest

		spack cd albany
        cd spack-build
		ctest
