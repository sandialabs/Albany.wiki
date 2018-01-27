This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

25357db31cbc111d3e1d1b49d19f3f1a9739db69


Albany:

da8eb96014bea81c35e3a7647a28f5d31e596f21


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
