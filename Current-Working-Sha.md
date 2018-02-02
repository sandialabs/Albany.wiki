This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

db1a1e6346fdaa8054cfb088903d28e16836b9e2


Albany:

26958caacc9362ee6de9c938bb971956c9e634bc


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
