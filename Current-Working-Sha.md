This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

52db64a86f64cd6bb68d94c6fc1810bbe5ac65bb


Albany:

84273bf2a49d55ebfb86028538b056195922ad81


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
