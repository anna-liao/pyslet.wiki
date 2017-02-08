1. What is Pyslet?
2. What is QTI?
3. What is GIFT?
4. Why add GIFT support to Pyslet?
5. Description of code

# What is Pyslet?

[Pyslet](www.pyslet.org) is a Python package for Standards in Learning Education and Training (LET). It implements a number of LET-specific standards, including IMS QTI, Content Packaging and Basic LTI. It also includes support for some general standards, including the data access standard OData (see http://www.odata.org).

To bring some context for anyone that has taken the SAT, GRE, or TOEFL in the U.S., the Educational Testing Service (ETS) has been a contributing member in the IMS global consortium and key participant in the evolution of QTI.

Pyslet was originally written to be the engine behind the QTI migration tool but it can be used independently as a support module for your own Python applications.

Full documentation is hosted at http://pyslet.readthedocs.org

Pyslet currently supports Python 2.6 and 2.7, with Python 3 support in progress.

# What is QTI?

From the Wikipedia page on [QTI](https://en.wikipedia.org/wiki/QTI):

_The IMS Question and Test Interoperability specification (QTI) defines a standard format for representation of assessment content and results, supporting the exchange of this material between authoring and delivery systems, repositories, and other learning management systems.  It is designed for interoperability between systems._ 

_The specification consists of a data model that defines the structure of questions, assessments and results from questions and assessments together with an XML data binding that essentially defines a language for interchanging questions and other assessment material._

# What is GIFT?

# Why add GIFT support to Pyslet?

QTI is much more complex than GIFT.  The specification defines how the questions are displayed, how user interaction affects following questions displayed, and other features not specified in the GIFT format.

The GIFT format is a markup language that only defines the questions.  It does not define UI/UX or how the questions are displayed.

# Description of code