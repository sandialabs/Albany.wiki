This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

a60ff45d9f0180d8782904546eb10165d15031af


Albany:

9607e61d9a9da54e544a5ac62438789ab8381f17


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
