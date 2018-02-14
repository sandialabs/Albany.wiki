This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

d7a7780f6655222289a36b770fe856e6f4659944


Albany:

ec91f4332d16e62e92bcad73ef5df73c86157e8b


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
