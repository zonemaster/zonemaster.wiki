Pre-release checklist
=====================

1. Set all version numbers to that about to be released.

2. Update the Changes file.

3. Verify that MANIFEST is up to date.

4. Verify that Makefile.PL has all the correct data.

5. Create a distribution file with `make dist` and verify that it can
   be used to successfully build and test in a clean Perl
   installation.

6. Verify that the module builds and all tests pass with the latest
   point release for every supported major Perl version. This can be
   done quite easily with something like this:
   
   `perlbrew exec --with 5.14.4,5.16.3,5.18.4,5.20.1 '( git clean -dfx && perl Makefile.PL && make ) >& /dev/null && prove -bQ'`

