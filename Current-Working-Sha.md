This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

0e8a8367fea47fc762e8bf6264897cd797a9ee13


Albany:

2c4ad7fcdc3b35f1c105b0ab69529d3fa0e626a3


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
