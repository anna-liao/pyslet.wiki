    d = structures.Document(base_uri='choice.xml')
    d.read()

    >>> dir(d)
`['ChildElement', 'Create', 'DiffString', 'GenerateXML', 'GetBase', 'GetChildClass', 'GetChildren', 'GetElementByID', 'GetElementClass', 'GetLang', 'GetSpace', 'GetUniqueID', 'Read', 'ReadFromEntity', 'ReadFromStream', 'RegisterElement', 'SetBase', 'SetLang', 'UnregisterElement', 'Update', 'ValidationError', 'WriteXML', 'XMLParser', '__bytes__', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__le__' , '__lt__', '__module__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__setattr__', '__sizeof__', '__str__', '__subclasshook__', '__unicode__', '__weakref__', 'add_child', 'base_uri', 'create', 'data', 'declaration', 'diff_string', 'dtd', 'generate_xml', 'get_base', 'get_child_class', 'get_children', 'get_element_by_id', 'get_element_class', 'get_lang', 'get_space', 'get_unique_id', 'idTable', 'lang', 'parent', 'processing_instruction', 'read', 'read_from_entity', 'read_from_stream', 'register_element', 'req_manager', 'root', 'set_base', 'set_lang', 'unregister_element', 'update', 'validation_error', 'write_xml']`

    >>> d.__dict__
`{'parent': None, 'idTable': {}, 'root': <pyslet.xml.structures.Element object at 0x106095240>, 'req_manag
er': None, 'dtd': <pyslet.xml.structures.XMLDTD object at 0x103f40eb8>, 'data': [], 'declaration': None, 
'base_uri': <pyslet.rfc2396.FileURL object at 0x103b3cba8>, 'lang': None}`

    >>> d.root.get_value()
`Traceback (most recent call last):
  File "<input>", line 1, in <module>
    d.root.get_value()
  File "/Users/annaliao/repos/pyslet/pyslet/xml/structures.py", line 2335, in get_value
    return join_characters(self.generate_value(ignore_elements))
  File "/Users/annaliao/repos/pyslet/pyslet/xml/structures.py", line 2305, in generate_value
    raise XMLMixedContentError(str(self))
pyslet.xml.structures.XMLMixedContentError: 
<assessmentItem adaptive="false" identifier="choice" timeDependent="false" title="Unattended Luggage" xml
ns="http://www.imsglobal.org/xsd/imsqti_v2p2" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:s
chemaLocation="http://www.imsglobal.org/xsd/imsqti_v2p2 http://www.imsglobal.org/xsd/qti/qtiv2p2/imsqti_v
2p2.xsd"><responseDeclaration baseType="identifier" cardinality="single" identifier="RESPONSE"><correctRe
sponse><value>ChoiceA</value></correctResponse></responseDeclaration> <outcomeDeclaration baseType="float
" cardinality="single" identifier="SCORE"><defaultValue><value>0</value></defaultValue></outcomeDeclarati
on> <itemBody><p>Look at the text in the picture.</p> <p><img alt="NEVER LEAVE LUGGAGE UNATTENDED" src="i
mages/sign.png"/></p> <choiceInteraction maxChoices="1" responseIdentifier="RESPONSE" shuffle="false"><pr
ompt>What does it say?</prompt> <simpleChoice identifier="ChoiceA">You must stay with your luggage at all
 times.</simpleChoice> <simpleChoice identifier="ChoiceB">Do not let someone else look after your luggage
.</simpleChoice> <simpleChoice identifier="ChoiceC">Remember your luggage when you leave.</simpleChoice><
/choiceInteraction></itemBody> <responseProcessing template="http://www.imsglobal.org/question/qti_v2p2/r
ptemplates/match_correct"/></assessmentItem>doc`

    >>> children = list(d.get_children())
    >>> len(children)
1  
`>>> children`

`[<pyslet.xml.structures.Element object at 0x106095240>]`

`>>> children[0].xmlname`

`'assessmentItem'`

`>>> children[0].get_value()`

`Traceback (most recent call last):
  File "<input>", line 1, in <module>
    children[0].get_value()
  File "/Users/annaliao/repos/pyslet/pyslet/xml/structures.py", line 2335, in get_value
    return join_characters(self.generate_value(ignore_elements))
  File "/Users/annaliao/repos/pyslet/pyslet/xml/structures.py", line 2305, in generate_value
    raise XMLMixedContentError(str(self))
pyslet.xml.structures.XMLMixedContentError: 
<assessmentItem adaptive="false" identifier="choice" timeDependent="false" title="Unattended Luggage" xml
ns="http://www.imsglobal.org/xsd/imsqti_v2p2" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:s
chemaLocation="http://www.imsglobal.org/xsd/imsqti_v2p2 http://www.imsglobal.org/xsd/qti/qtiv2p2/imsqti_v
2p2.xsd"><responseDeclaration baseType="identifier" cardinality="single" identifier="RESPONSE"><correctRe
sponse><value>ChoiceA</value></correctResponse></responseDeclaration> <outcomeDeclaration baseType="float
" cardinality="single" identifier="SCORE"><defaultValue><value>0</value></defaultValue></outcomeDeclarati
on> <itemBody><p>Look at the text in the picture.</p> <p><img alt="NEVER LEAVE LUGGAGE UNATTENDED" src="i
mages/sign.png"/></p> <choiceInteraction maxChoices="1" responseIdentifier="RESPONSE" shuffle="false"><pr
ompt>What does it say?</prompt> <simpleChoice identifier="ChoiceA">You must stay with your luggage at all
 times.</simpleChoice> <simpleChoice identifier="ChoiceB">Do not let someone else look after your luggage
.</simpleChoice> <simpleChoice identifier="ChoiceC">Remember your luggage when you leave.</simpleChoice><
/choiceInteraction></itemBody> <responseProcessing template="http://www.imsglobal.org/question/qti_v2p2/r
ptemplates/match_correct"/></assessmentItem>`

***

    d = structures.Document(base_uri='choice.xml')
    d.read()
    with open('choice.xml', 'rb') as f:
	    flines = f.read().splitlines()
    dlines = bytes(d).split(b'\n')`

`>>> dlines`

`[b'<?xml version="1.0" encoding="UTF-8"?>', b'<assessmentItem adaptive="false" identifier="choice" timeDe
pendent="false" title="Unattended Luggage" xmlns="http://www.imsglobal.org/xsd/imsqti_v2p1" xmlns:xsi="ht
tp://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.imsglobal.org/xsd/imsqti_v2p1 htt
p://www.imsglobal.org/xsd/qti/qtiv2p1/imsqti_v2p1.xsd"><responseDeclaration baseType="identifier" cardina
lity="single" identifier="RESPONSE"><correctResponse><value>ChoiceA</value></correctResponse></responseDe
claration> <outcomeDeclaration baseType="float" cardinality="single" identifier="SCORE"><defaultValue><va
lue>0</value></defaultValue></outcomeDeclaration> <itemBody><p>Look at the text in the picture.</p> <p><i
mg alt="NEVER LEAVE LUGGAGE UNATTENDED" src="images/sign.png"/></p> <choiceInteraction maxChoices="1" res
ponseIdentifier="RESPONSE" shuffle="false"><prompt>What does it say?</prompt> <simpleChoice identifier="C
hoiceA">You must stay with your luggage at all times.</simpleChoice> <simpleChoice identifier="ChoiceB">D
o not let someone else look after your luggage.</simpleChoice> <simpleChoice identifier="ChoiceC">Remembe
r your luggage when you leave.</simpleChoice></choiceInteraction></itemBody> <responseProcessing template
="http://www.imsglobal.org/question/qti_v2p1/rptemplates/match_correct"/></assessmentItem>']`

`>>> flines`

`[b'<!--', b' Thie example adapted from the PET Handbook, copyright University of Cambridge ESOL Examinati
ons ', b'-->', b'<assessmentItem xmlns="http://www.imsglobal.org/xsd/imsqti_v2p1" xmlns:xsi="http://www.w
3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.imsglobal.org/xsd/imsqti_v2p1 http://www.im
sglobal.org/xsd/qti/qtiv2p1/imsqti_v2p1.xsd" identifier="choice" title="Unattended Luggage" adaptive="fal
se" timeDependent="false">', b'<responseDeclaration identifier="RESPONSE" cardinality="single" baseType="
identifier">', b'<correctResponse>', b'<value>ChoiceA</value>', b'</correctResponse>', b'</responseDeclar
ation>', b'<outcomeDeclaration identifier="SCORE" cardinality="single" baseType="float">', b'<defaultValu
e>', b'<value>0</value>', b'</defaultValue>', b'</outcomeDeclaration>', b'<itemBody>', b'<p>Look at the t
ext in the picture.</p>', b'<p>', b'<img src="images/sign.png" alt="NEVER LEAVE LUGGAGE UNATTENDED"/>', b
'</p>', b'<choiceInteraction responseIdentifier="RESPONSE" shuffle="false" maxChoices="1">', b'<prompt>Wh
at does it say?</prompt>', b'<simpleChoice identifier="ChoiceA">You must stay with your luggage at all ti
mes.</simpleChoice>', b'<simpleChoice identifier="ChoiceB">Do not let someone else look after your luggag
e.</simpleChoice>', b'<simpleChoice identifier="ChoiceC">Remember your luggage when you leave.</simpleCho
ice>', b'</choiceInteraction>', b'</itemBody>', b'<responseProcessing template="http://www.imsglobal.org/
question/qti_v2p1/rptemplates/match_correct"/>', b'</assessmentItem>']`






