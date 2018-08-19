This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

22c79ca9434ce101fc4c4200a90c5d9e42692ca5


Albany:

95fe6deafdf6b8f64c51270bb207370a52bc2342


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
