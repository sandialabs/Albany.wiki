This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

858a666245ac109a232838f0137da39bcd443c68


Albany:

61116e5224fc505151ee612c4c2df8a216b80c41


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
