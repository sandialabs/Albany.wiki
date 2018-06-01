This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

a69fdc33160496a7bc5f687c90c8d058cb6e7250


Albany:

64f219767a4fa6d636635daf33003c72b6d592ef


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
