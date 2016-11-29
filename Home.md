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

***
# Pyslet supported standards and integrating GIFT support into Pyslet 
(Update Nov 29, 2016) .  
[https://pyslet.readthedocs.io/en/latest/](https://pyslet.readthedocs.io/en/latest/) .  

_How many formats does pyslet support?_

Standards in Learning Education and Training (LET) .  
IMS Global Learning Consortium [Specifications](https://pyslet.readthedocs.io/en/latest/ims.html) .   
* IMS Content Packaging (IMS QTI version 2.1) [pyslet.imscpv1p2, pyslet.rfc2396]
* IMS Question and Test Interoperability (IMS QTI version 1.2).  The purpose of this module is to allow documents in QTI v1 format to be parsed and then transformed into objects representing the QTI v2 data model where more sophisticated processing can be performed. Effectively, the native model of assessment items in Pyslet (and in the PyAssess package it supersedes) is QTI v2 and this module simply provides an import capability for legacy data marked up as QTI v1 items. [pyslet.qtiv1]
* IMS QTI version 2.1 This module implements version 2.1 of the specification in anticipation of the finalization of the specification by the consortium. [pyslet.qtiv2]
* IMS Basic Learning Tools Interoperability (BLTI, or just the general name LTI) [ToolProviderApp, pyslet.imsbltiv1p0]
Implementing LTI requires some data storage to persist information between HTTP requests. This module is written using Pyslet’s own data access layer, based on the concepts of OData.
* OData, a data access protocol. OData is not an essential part of supporting the Standards for Learning, Education and Training (SLET) that gives pyslet its name, though I have actively promoted its use in these communities. As technical standards move towards using REST-ful web services it makes sense to converge around some common patterns for common use cases. [pyslet.odata2]
Pyslet OData [posts](https://swl10.blogspot.ca/search/label/OData)
* Hypertext Transfer Protocol (RFC2616)
This sub-package defines functions and classes for working with HTTP as defined by (RFC2616)[http://www.ietf.org/rfc/rfc2616.txt] and (RFC2617)[http://www.ietf.org/rfc/rfc2617.txt] [pyslet.http.*]
swl10 blog post on (basic auth ssl for pyslet)[https://swl10.blogspot.ca/2014/11/basic-authentication-ssl-and-pyslets.html] .   
The purpose of this module is to expose some of the basic constructs (including the synax of protocol components) to allow them to be used normatively in other contexts. The module also contains a functional HTTP client designed to support non-blocking and persistent HTTP client operations.
* Utility modules not specific in domain of LET, for interface with Python standard libraries: WSGI, XML, HTML, URI - RFC2396, Uniform Resource Names RFC2141, Atom Syndication Format RFC4287, Atom Publishing Protocol RFC5023, ISO 8601 Dates and Times, Unicode Characters, Streams, File System Abstraction.

_Is GIFT similar to any format that pyslet supports?_

Pyslet primarily supports QTI, which is in XML.  GIFT Is in readable text format, so no tags.
This GIFT to QTI 1.2 [converter](https://github.com/csev/gift2qti) doesn't seem too complicated.  Here is a count of SLOC (source lines of code) for gift2qti:
* 33 .gitignore
* 202 LICENSE
* 30 README.md
* 39 ajax-loader.gif
* 74 convert.php
* 4 export/README.md
* 194 export/mneme_export.php
* 58 getzip.php
* 167 index.php
* 18 lti_config.php
* 246 make_qti.php
* 43 make_zip.php
* 379 makeassess.php
* 228 parse.php
* 47 util.php
* 7 viewxml.php
* 7 waiting.php
* 314 xml/assessment.xml
* 31 xml/assessment_meta.xml
* 2471 xml/ims_qtiasiv1p2p1.xsd
* 39 xml/imsmanifest.xml
4631 total

I could add this conversion in python.

__Propose adding GIFT to pyslet, or use pyslet data structures with other formats in separate package.__

I submitted [pyslet issue 59](https://github.com/swl10/pyslet/issues/59) to propose adding GIFT support to Pyslet.

***

