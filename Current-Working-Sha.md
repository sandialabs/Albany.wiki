This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

a27130bc4f5d7dba02be3cb976d1edc8653f941b


Albany:

83d3ce3651e26188b11212e0fba25264c3df04c6


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
