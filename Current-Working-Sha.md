This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

d2683f3d221e2220c1792c55f3f7bb547f5d8eb4


Albany:

0120e2e624dcbb403eccd8cd6cbd88dc37a09253


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
