This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

2ac807d51312a08ab0c784457fb00f5f49a2aa77


Albany:

1db3b6c1018fc618da084aaad73b3a882b656539


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
