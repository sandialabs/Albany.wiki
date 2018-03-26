This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

c2f89be32e672a73ff95fdcd6dc8372bfbfc1481


Albany:

f84132a69e522563e3ac2cc76d35c0a5c57c8a38


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
