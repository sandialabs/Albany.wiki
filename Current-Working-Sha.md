This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

c9a19bffeacb66f2fabc1cfe4aee5f4cabd734f2


Albany:

7b5ca78890967af8e15c42b0f435cfd09473baee


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
