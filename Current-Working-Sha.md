This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

4ad98a888be5650785b15e2bfd1547c77758fde1


Albany:

c4de920d7d123313758ba23296e871b056d8ee41


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
