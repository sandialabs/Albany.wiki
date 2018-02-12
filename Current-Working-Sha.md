This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

65a90273205b65f378220e2b95c50fb0c9b0b254


Albany:

23d32edb17aca9b91233e7d697af846e56f4858c


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
