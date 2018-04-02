This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

8b80ad7a2c82cb93de2b2892f856717ff3df6aef


Albany:

69e35ca249749b1bdfc20604b90e95bb172529d9


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
