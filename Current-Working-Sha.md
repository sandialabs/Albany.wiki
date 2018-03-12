This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

c6b31cda829c8be9bedb22b450dc9e0416ba8665


Albany:

30e9d40d09b78967536f7a759d87c9f4277a94fc


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
