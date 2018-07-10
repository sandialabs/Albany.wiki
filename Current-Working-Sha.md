This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

db0f96b2d23602aec403760915437d935cb530d8


Albany:

572de52e682e925998cad37fb195afb0c66db02c


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
