This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

69d1d2f773c8b31563fd5e0206beef66f0e5da26


Albany:

79f2183829196aaf4e0b0c45dcc22794f9b3d669


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
