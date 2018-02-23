This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

e79722a6f03e0ff6c4f5da9d64f29a09ebd7e5f4


Albany:

5b541d2a7c36f4fc9f370cc4909c6173e83e4a5f


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
