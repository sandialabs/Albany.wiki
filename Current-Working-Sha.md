This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

f7c81d19c201397af25565cd6283590b14bb1af4


Albany:

91406276e20cf1bef092d1e860e1a62ed3abe2b1


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
