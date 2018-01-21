This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

5b727d4aec91c772709bef8fa0220a9d19b719c5


Albany:

73c3bf4882f5840298fe1ac0a33facf82647a3fa


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
