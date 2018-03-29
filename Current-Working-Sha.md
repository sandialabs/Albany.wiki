This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

d4aa58eccc0c4d741362dfa54f2cbc54bdcd420b


Albany:

21fb4bd9374e6716b2a2692f7fd9662f526ca0b0


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
