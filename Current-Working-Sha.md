This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

996e8c2c2423564955e16a322b8b786121c5d2f0


Albany:

3f94224bf8b8ea97ea88cde02f74159edb1f5fab


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
