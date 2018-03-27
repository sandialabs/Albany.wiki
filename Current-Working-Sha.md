This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

9f4257bbb5d582cc9478d2598612a101ba28daaf


Albany:

b9f492571a782efc37920b9f75fb318022c0b415


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
