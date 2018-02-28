This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

6085ea2ed6ad07d639a90545c3c76f278a2ec36c


Albany:

cca6b0ada3ef8df545a5912f21116ff332eb763f


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
