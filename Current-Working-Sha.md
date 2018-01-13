This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

c99ad27e698b2816ee47a7f65f957158f9dd1d1f


Albany:

1db3b6c1018fc618da084aaad73b3a882b656539


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
