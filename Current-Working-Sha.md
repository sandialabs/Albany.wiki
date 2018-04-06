This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

fad67a80c9cb850a1acd1680e16a30fb94524b31


Albany:

ac4936cd6333ccfdfd7eeb8011dec81850ef6ccd


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
