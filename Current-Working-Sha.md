This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

3315c261b4f2da0f86183ac9d6e4ce8eeb0ca6b7


Albany:

813e5edeb5c2d93890e9f614d15e67c00fd9e40a


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
