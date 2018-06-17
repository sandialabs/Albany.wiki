This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

ffdc8c53f67747825753c378929ed752b4a3151a


Albany:

3bd35cfc0cc9b2409908e565221b0a9703c1a186


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
