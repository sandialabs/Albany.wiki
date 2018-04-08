This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

ef00b09e946db5a4d1bf8e88fdbbac8c1d539959


Albany:

c75f84b1829b3d5b6042b157e82fc4dd927b266d


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
