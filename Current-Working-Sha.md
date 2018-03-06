This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

8b9488e5ae3734b976831198ef582f5749f4399e


Albany:

a32595145fe3468cbe07baeffbd2b17f64130930


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
