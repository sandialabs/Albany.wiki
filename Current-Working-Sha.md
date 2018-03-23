This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

85f88b258e54b97f71bea56d2c7c2cd7bd3cce79


Albany:

e83812971cb538964e1553c7012a882628479f70


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
