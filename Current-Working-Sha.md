This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

af8972004a212862b79c34e22d4081f61b9c0772


Albany:

e492a8a4f17461424c07b1a3665f63cef280c45a


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
