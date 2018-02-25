This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

ca56ceeaa6895ef37c6c81cded51e0971fd1b9d9


Albany:

0b0bb5ee23ab890cd2d410d8d7f44dd405703631


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
