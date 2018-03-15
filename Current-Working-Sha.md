This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

8f5639ba72d2f98aea97543f4f66ffd898badb92


Albany:

d2a690de099b50275af9808edd6989eea04cc4ce


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
