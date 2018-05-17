This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

d1a98e6faf63065bee9155d63ad18248d3d32ad8


Albany:

f86580f9d77e85e140b1235e46d8240f968f65c7


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
