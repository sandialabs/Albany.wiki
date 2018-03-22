This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

fa597ef450d1df5c22061c888457c88cf24a2dc0


Albany:

a3069ce025d1a2fef573315e6eee4822653a94b6


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
