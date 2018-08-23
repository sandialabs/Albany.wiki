This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

47eb567e5b00e67140cea2067a1ed05f7408ea61


Albany:

ec49134eca1f73cea691c4d24e256fe29332cd56


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
