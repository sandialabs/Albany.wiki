This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

a6d7e30db203700dcdb23f9edc77fabb2984bdd3


Albany:

2c2611b508b1bfc381de1bb4e978c7fef897c9f6


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
