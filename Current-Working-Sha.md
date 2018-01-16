This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

92da795247f88f116b97a48441c018053abe0eca


Albany:

bb003ef8a7f57cfd3d80074ffb4c5a2b40c0cab1


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
