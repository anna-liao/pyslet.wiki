1. [What is Pyslet?](https://github.com/anna-liao/pyslet/wiki#what-is-pyslet)
2. [What is QTI?](https://github.com/anna-liao/pyslet/wiki#what-is-qti)
3. [What is GIFT?](https://github.com/anna-liao/pyslet/wiki#what-is-gift)
4. [Why add GIFT support to Pyslet?](https://github.com/anna-liao/pyslet/wiki#why-add-gift-support-to-pyslet)
5. [Description of code](https://github.com/anna-liao/pyslet/wiki#description-of-code)
6. [Current status](https://github.com/anna-liao/pyslet/wiki#current-status)

# What is Pyslet?

[Pyslet](http://www.pyslet.org)  is a Python package for Standards in Learning Education and Training (LET). It implements a number of LET-specific standards, including IMS QTI, Content Packaging and Basic LTI. It also includes support for some general standards, including the data access standard OData (see http://www.odata.org).

To bring some context for anyone that has taken the SAT, GRE, or TOEFL in the U.S., the Educational Testing Service (ETS) has been a contributing member in the IMS global consortium and key participant in the evolution of QTI.

Pyslet was originally written to be the engine behind the QTI migration tool but it can be used independently as a support module for your own Python applications.

Full documentation is hosted at http://pyslet.readthedocs.org

Pyslet currently supports Python 2.6 and 2.7, with Python 3 support in progress.

# What is QTI?

From the Wikipedia page about [QTI](https://en.wikipedia.org/wiki/QTI):

_The IMS Question and Test Interoperability specification (QTI) defines a standard format for representation of assessment content and results, supporting the exchange of this material between authoring and delivery systems, repositories, and other learning management systems.  It is designed for interoperability between systems._ 

_The specification consists of a data model that defines the structure of questions, assessments and results from questions and assessments together with an XML data binding that essentially defines a language for interchanging questions and other assessment material._

# What is GIFT?
The [GIFT format](https://docs.moodle.org/32/en/GIFT_format) is a markup language for tests in the Moodle open source learning platform.

# Why add GIFT support to Pyslet?
The overall goal of developing conversion between different quiz formats is to make it easier for an educator to move, copy, or backup their course materials amongst multiple learning platforms.  Parsing a GIFT format to conform to the Pyslet structures will facilitate porting of course materials between LMS QTI supported platforms and Moodle.  

A challenge is that QTI is much more complex than GIFT.  The specification defines how the questions are displayed, how user interaction affects following questions displayed, and other features not specified in the GIFT format.  It took some time to read through the pyslet structures to determine which aspects are relevant for the GIFT format and which aspects can be ignored.

# Description of code
GIFT support for Pyslet is written in Python 3.5, with backwards compatibility for Python 2.6 and 2.7.

The two main directories to which I have been adding code are [pyslet.gift](https://github.com/anna-liao/pyslet/tree/gift-support/pyslet/gift) and [unittests](https://github.com/anna-liao/pyslet/tree/gift-support/unittests).  Here are the files to look at:
* [pyslet.gift.structures](https://github.com/anna-liao/pyslet/blob/gift-support/pyslet/gift/structures.py) defines the structures to store parsed data.  It follows the XML data object model, since QTI is an XML format.  This module is adapted from [pyslet.xml.structures](https://github.com/anna-liao/pyslet/blob/gift-support/pyslet/xml/structures.py), and is very similar because the concept is to parse a GIFT format to pyslet structures.
* [pyslet.gift.parser](https://github.com/anna-liao/pyslet/blob/gift-support/pyslet/gift/parser.py) are the parsing functions that insert data to the structures.  This module is adapted from [pyslet.xml.parser](https://github.com/anna-liao/pyslet/blob/gift-support/pyslet/xml/parser.py), and varies significantly in the parsing logic, because GIFT is not an XML format.
* Under unittests, [test_gift_parser](https://github.com/anna-liao/pyslet/blob/gift-support/unittests/test_gift_parser.py) and [test_gift_structures](https://github.com/anna-liao/pyslet/blob/gift-support/unittests/test_gift_structures.py) are the primary files for development.  I generally adhere to a test-driven development approach, in which I write a unittest and work on parser and structures to pass the test.
* The branch [gift-support](https://github.com/anna-liao/pyslet/tree/gift-support) is always "presentable" and passing [Travis CI](https://travis-ci.org/anna-liao/pyslet).  The branch [gift-support-hack](https://github.com/anna-liao/pyslet/tree/gift-support-hack) is where I develop the latest functions.  When gift-support-hack is in a good state, I merge it back to gift-support.

# Current status
_(Updated Feb 23, 2017)_ Bi-directional support for well-formed and valid GIFT format types.  Note the following unittests that are now passing:
* [test_gift_parser.test_generate_gift()](https://github.com/anna-liao/pyslet/blob/gift-support-hack/unittests/test_gift_parser.py#L191) that generates GIFT format text from pyslet structures.
* [test_gift_parser.test_document()](https://github.com/anna-liao/pyslet/blob/gift-support-hack/unittests/test_gift_parser.py#L98), and [test_gift_structures.DocumentTests](https://github.com/anna-liao/pyslet/blob/gift-support-hack/unittests/test_gift_structures.py#L387) for passing unittests for reading in a GIFT format file, parsing to Pyslet structures, then generating GIFT format text.
* This is passing on manual tox; pending py2/py3 patch for [type error](https://github.com/anna-liao/pyslet/wiki/Code-issues-(2017Feb10)#issue-1-type-error-in-travis-ci-but-not-manual-tox) to pass Travis CI.

_(Updated Feb 15, 2017)_ GIFT parser can handle well-formed and valid GIFT format types: multiple choice, true-false, matching, fill-in-the-blank, numeric ranges.  See [examples](https://docs.moodle.org/32/en/GIFT_format#Format_symbols) as test input.