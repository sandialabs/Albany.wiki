This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

5e55acbcdda6a29d2e335a1bdce5083b01d07c9d


Albany:

977ad54a08048aa9ce43c3a4c40fdf1004616b21


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
