This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

272f5109f5e2f7f45ed4773c382ea2d84932e979


Albany:

628d9b4880948a38fac86406119a7201e106ae79


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
