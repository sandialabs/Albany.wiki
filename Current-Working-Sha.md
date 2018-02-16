This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

115e8299e2c1aae3f1d0b47b34289f3e9ea502e3


Albany:

0a34740637022518c64822469a331d92f42bfe67


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
