This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

cbd85d1fafd1fed7719acaedf87ee8f9c60ef0a2


Albany:

ad19c18cf8ab5a04f63ef8c751f29aeb7058aea5


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
