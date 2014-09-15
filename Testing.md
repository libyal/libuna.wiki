# Automated tests
The libuna package comes with automated tests. These tests are stored in the tests sub directory.

To run the automated tests:
```
make check
```

The automated tests are currently only intended to run on Linux.

## Detecting memory leakage
The tests can also be run with valgrind to detect memory leakage.

**Running the automated tests with valgrind will significantly impact the speed at which they are run.**

To run the automated tests with valgrind:
```
export CHECK_WITH_VALGRIND=1; make check; export CHECK_WITH_VALGRIND=;
```

If the automated test process detects memory leaks it will end the specific test and indicate it failed.