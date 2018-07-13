This page documents the HEAD commits that were used in the last successful nightly
dashdoard test posted at:

https://my.cdash.org/index.php?project=Albany

for the Albany64BitClang dashboard entry shown there. Note that these commits rely on
100% of the tests passing, a single test failure will prevent these SHAs from being 
updated.

Trilinos (develop branch):

026bc7cda9da67864f06e65ce2e8e5aa5760ebaf


Albany:

354b13f9bf2e3c3fa5cac7caca7174409d2e6b69


To sync to these commits use the following command either in the Albany or Trilinos directories:

git reset --hard [commit SHA]
