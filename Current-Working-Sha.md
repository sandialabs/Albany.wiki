This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

4b95749ecc6f2e1e47d15e7989ac3be4b60acaeb


Albany:

025c7f5c98830e346eb5ee8bb19b7eb616dcec83


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
