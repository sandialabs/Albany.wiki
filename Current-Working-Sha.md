This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

f5753969053681ce7ec8d79f8aa0d159de59f35e


Albany:

2cab67faba127d0ef113cd8b02aefba9c830f09f


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
