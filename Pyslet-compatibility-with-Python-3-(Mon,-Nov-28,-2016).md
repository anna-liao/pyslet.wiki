Working on pyslet [issue 38](https://github.com/swl10/pyslet/issues/38)
It looks like swl10 has been incrementally making more progress on this issue
in the past 3 weeks.
From pyslet [homepage](https://github.com/swl10/pyslet), python 3 support is 70% complete.

`python3.5 -m pyflakes .`

Errors (as of Nov 21, 2016):
* import but unused errors
* undefined global or local variables
* local variable assigned but not used
* undefined, or defined from star import
* undefined name 'long', 'unicode', 'buffer', 'xrange', 'url', 'itertools'
* unable to detect undefined names

Could use six module to fix many of these errors?

Ran tox to run tests in different environments.

Adding unit tests?

Unit tests for GIFT in pyslet