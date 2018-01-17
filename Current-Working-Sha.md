This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

0c34a2614da84eb67f3888c5d481f92af567334c


Albany:

b12b4e2bc3ca4fb59b2d24963ea78faa5c15fe90


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
