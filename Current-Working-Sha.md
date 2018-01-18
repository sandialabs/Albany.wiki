This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

04fd0d2690e24a731d251b9ceec449db5d99fa47


Albany:

b90ce956c9a6b53547585bc63f9a63e66e3fadb9


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
