This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

186d49bfdcd196d33be1b9d8b4019c0a213dc1d4


Albany:

798d5d7377aee09f4c1733148bfce7d6e3add4aa


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
