This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

b7227a4b8540d76c9e4b0e0c6e2e92806f0795de


Albany:

c6b455f99c5b36150a26d76b61873051e9f82e9f


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
