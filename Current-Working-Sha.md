This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

fd96bc67972ef93e256c2559df981153f19b87fc


Albany:

329e54be878aa2fe2b7a714a4a5b4f516e20613f


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
