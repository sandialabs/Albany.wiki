This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

08230a326c4aa55b807b0cc8f4307439a87f0b36


Albany:

481ad99eca21b605dd1ae3de16302c9e01e9fac5


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
