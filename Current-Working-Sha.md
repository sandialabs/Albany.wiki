This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

2dad46b740d38f1676068af76690560dd884d4b6


Albany:

caf10aa3adf91197844be4704f8dc1d1d2b71c31


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
