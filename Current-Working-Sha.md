This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

37d51e5becafd932c2f86e40a9bbdc58378cfa81


Albany:

9979e78dae5da0a55d93eda99f04246ae9af4c04


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
