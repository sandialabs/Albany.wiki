This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

6892e170c74fb349b6d55f84b5cb3cd6e4ee03b7


Albany:

f886f4896639a380b69975db18b7f68ee71db209


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
