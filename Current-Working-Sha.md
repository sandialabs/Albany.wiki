This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

f2b6ef2f503b4c33c4366557ec8e78b20eaf9343


Albany:

c6a58bc266a9e76bdc01da847ed045d8ee228439


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
