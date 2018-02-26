This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

ca56ceeaa6895ef37c6c81cded51e0971fd1b9d9


Albany:

31b1ac1c6500de4169b839b63ecfc577f0b70efd


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
