This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

76b1b48a1bc3f24f68cadaaea01b34d2b2720a12


Albany:

cc345c44844fc674b09617bd36836d53eaccc673


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
