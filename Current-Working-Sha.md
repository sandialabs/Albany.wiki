This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

a68547f3d80812559a2a5821b0fb714cbf5bc1ed


Albany:

78c8e329127c58a261ee3a9159c0f9c416238630


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
