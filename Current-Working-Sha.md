This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

0d930f1c388811ce08df6d2e9d4bcf7be5b07a2f


Albany:

add5ac17cc14872f7a2ddb3990374dc555bd1c13


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
