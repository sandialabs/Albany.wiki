This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

c163e28cf9c2a1163c971da749f44d6d53a7dc84


Albany:

011e07f01040e3510b0c0a7cbc2995ca88ff829c


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
