This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

7fa1543ad9fafba9c24f02aa54e71624ce2765ef


Albany:

da91191fd365df5bae0ba9a0fdd4e8aed2c52b81


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
