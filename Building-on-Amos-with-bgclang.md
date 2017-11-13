# Install bgclang on the RPI BGQ

## Load the gcc 4.7.2 module (required?)

```
module load gcc/4.7.2
```

## Get the bgclang rpms

From the website
http://www.mcs.anl.gov/~hfinkel/bgclang/
locally download the following rpms:

```
bgclang-binutils-r284961-stable-1-5.ppc64.rpm
bgclang-compiler-rt-r284961-stable-1-5.ppc64.rpm
bgclang-gdb-r284961-stable-1-5.ppc64.rpm
bgclang-libcxx-r284961-stable-1-5.ppc64.rpm
bgclang-mpich3-r284961-stable-1-5.ppc64.rpm
bgclang-r284961-stable-1-5.ppc64.rpm
bgclang-stage1-3.4-1.ppc64.rpm
bgclang-stage1-libcxx-3.4-2.ppc64.rpm
bgclang-stage2-3.5.1-1.ppc64.rpm
bgclang-stage2-libcxx-3.5.1-1.ppc64.rpm
bgclang-stage3-libcxx-r266865-1.ppc64.rpm
bgclang-stage3-r266865-1.ppc64.rpm
toolchain-fixup-4.7.2-4.ppc64.rpm
vpkg-bin-sh-1-1.ppc64.rpm
```

scp the rpms to the BGQ

```
scp *.*.rpm PGESgnzw:lp01.cci.rpi.edu:~scratch/bgq/bgclang/rpm
scp the rpms to the BGQ
```

## Install the bgclang packages

First specify the directories:

```
export prefix=/gpfs/u/home/PGES/PGESgnzw/scratch/bgq/bgclang
export dbdir=/gpfs/u/home/PGES/PGESgnzw/scratch/bgq/bgclang/rpmdb
```

Install the vpkg package:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
vpkg-bin-sh-1-1.ppc64.rpm
```

Install the stage1 packages:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-stage1-libcxx-3.4-2.ppc64.rpm \
bgclang-stage1-3.4-1.ppc64.rpm
```

Install the stage2 packages:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-stage2-3.5.1-1.ppc64.rpm \
bgclang-stage2-libcxx-3.5.1-1.ppc64.rpm
```

Install the stage3 packages:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-stage3-r266865-1.ppc64.rpm \
bgclang-stage3-libcxx-r266865-1.ppc64.rpm
```

Install the toolchain fixup package:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
toolchain-fixup-4.7.2-4.ppc64.rpm
```

Install the bin utils

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-binutils-r284961-stable-1-5.ppc64.rpm
```

Install gdb:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-gdb-r284961-stable-1-5.ppc64.rpm
```

Install bgclang:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-r284961-stable-1-5.ppc64.rpm
```

Install compiler rt:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-compiler-rt-r284961-stable-1-5.ppc64.rpm
```

Install lib cxx:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-libcxx-r284961-stable-1-5.ppc64.rpm
```

Install mpich:

```
rpm -Uhv --dbpath $dbdir --prefix $prefix \
bgclang-mpich3-r284961-stable-1-5.ppc64.rpm
```

# Third party library installation for Trilinos

## Setup the environment

```
module load gcc/4.7.2
export PATH=/gpfs/u/home/PGES/PGESgnzw/scratch/bgq/bgclang/bin:$PATH
export PATH=/gpfs/u/home/PGES/PGESgnzw/scratch/bgq/bgclang/mpi/bgclang/bin:$PATH
export tpls=/gpfs/u/home/PGES/PGESgnzw/scratch/bgq/tpls/install
```

## Install zlib

Download zlib from: <br />
https://zlib.net/ <br />
scp it to the BGQ. <br />

```
scp zlib-1.2.8.tar.gz PGESgnzw@lp01.cci.rpi.edu:~/scratch/bgq/tpls
```

On the BGQ, install

```
cd ~/scratch/bgq/tpls
tar -xzvf zlib-1.2.8.tar.gz
cd zlib-1.2.8
CC=mpiclang CFLAGS="-O3 -fPIC" ./configure --64 --prefix=${tpls} --static
```

## Install boost

Download boost (v 1.65.1) from: <br />
http://www.boost.org/users/download/ <br />
scp it to the BGQ

```
scp boost_1_65_1.tar.gz PGESgnzw@lp01.cci.rpi.edu:~/scratch/bgq/tpls
```

On the BGQ, install

```
cd ~/scratch/bgq/tpls
tar -xzvf boost_1_65_1.tar.gz
cd boost_1_65_1
echo "using clang : /gpfs/u/home/PGES/PGESgnzw/scratch/bgq/bgclang/bin/bgclang ;" >> ~/user-config.jam
echo "using mpi : /gpfs/u/home/PGES/PGESgnzw/scratch/bgq/bgclang/mpi/bgclang/bin/mpiclang++11 ;" >> ~/user-config.jam
./bootstrap.sh --with-toolset=clang --with-libraries=signals,regex,filesystem,system,mpi,serialization,thread,program_options,exception
./b2 link=static
./b2 install
cd $tpls/lib
rm *.so *.so.*
```