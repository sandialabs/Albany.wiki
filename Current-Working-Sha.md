This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

7b4962920edc6451bc7d13089af1422d07b6a510


Albany:

59c5563efc10020f376394c91c1482aa394d4d0a


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
