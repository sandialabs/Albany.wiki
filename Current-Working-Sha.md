This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

40c01359cd2318a2305f39d2bdc66a456550c20c


Albany:

4e04d5884507aa76f89767d91e49eb9d7e89546a


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
