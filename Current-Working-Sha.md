This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

c0e3d2a63be52e74875ac666ac7eefb6ff2f0ff6


Albany:

fa2bbd889b010fca34ec30a9cf78a6c38c1f5a1a


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
