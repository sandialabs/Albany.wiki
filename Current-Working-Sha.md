This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

33326f263606227b49c1c09165e3305b19a56c8b


Albany:

bf8606bf11710a4c57c808b13b67ea82c91b62e3


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
