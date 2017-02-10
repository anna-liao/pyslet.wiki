## Issue 1: type error in Travis CI, but not manual tox
I am having issues with this [function call](https://github.com/anna-liao/pyslet/blob/gift-support/unittests/test_gift_structures.py#L410). In manual tox on my MacOS, test_base() passes.
However, in Travis CI, it complains about needing a bytes input, not str input.
When I trace that error, it comes down to this call in [pyslet.vfs](https://github.com/anna-liao/pyslet/blob/gift-support/pyslet/vfs.py#L963).

`os.sep` is a `<str>`

When I change that definition to: `sep = os.sep.encode()`

This makes `sep` a bytes type. However, then it doesn't pass my manual tox.
And also, vfs.py is from the original pyslet modules that I haven't modified
so it really should just be `sep = os.sep`, not `sep = os.sep.encode()`,
but I don't know why it triggers a type error.

_Resolution_: py2/py3 issue; jayvdb will add a fix to be merged.

## Issue 2: file input to document only results in last element in tree
I am working on reading in [readFile.txt](https://github.com/anna-liao/pyslet/blob/gift-support-hack/unittests/data_gift/readFile.txt).  See unittest [test_document()](https://github.com/anna-liao/pyslet/blob/gift-support/unittests/test_gift_parser.py#L74); ignore the assert tests for now, the first element should be "Question title".  However, when I call Document.read(), it does read the file, but ends up with only one element in the tree "Wrong answer3".

## Issue 3: validation
I am currently working on adding a [schema](https://www.mediawiki.org/wiki/User:Miriya52/week10) for validation of the input, but I haven't figure out how the validation works in the system.  I need to figure out the right schema file format and how it feeds through the system.

## Issue 4: parsing true/false
I am working on parsing true/false. See [test_true_false()](https://github.com/anna-liao/pyslet/blob/gift-support-hack/unittests/test_gift_parser.py#L158).

`::Q1:: 1+1=2 {T}`

That is a valid Moodle GIFT format.  The issue is that until the parser gets to last brackets '{T}', it's not apparent that it is a true/false vs multiple choice.  In multiple choice, = is that tag for a correct response.  So I think the parser logic needs to be modified to take in the whole question, and then identify what type of question it is.  That would be a different parser logic than the pyslet XML parser which can rely on tags.
