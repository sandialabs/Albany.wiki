This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

2717481d57fe03d9d5299a9773334ca7f8431211


Albany:

3e7b76ec52133417aa10dc86f7e46ac7c4599c30


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
