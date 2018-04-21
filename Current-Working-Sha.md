This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

9fa640cfa453163e65315d90c333066bf2486638


Albany:

4cfd5a17b26d2af6315486d7f3b2133c2960b386


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
