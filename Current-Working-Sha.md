This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

31553f2d3db4d0f0070a7b4c0658263d01778bbd


Albany:

9ae4b6bfb07a12db9d1204bd84f8eb431685f31e


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
