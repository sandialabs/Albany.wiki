This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

546f3e4786f203d5950d797df4f1832aa2a00135


Albany:

d85ee00bc33531236c9a656282ff5dfe9b579a1a


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
