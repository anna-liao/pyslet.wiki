To add GIFT support in pyslet, I plan to add a GIFT directory in pyslet under https://github.com/anna-liao/pyslet/tree/master/pyslet.  The plan is to use a similar structure to the [qtiv2](https://github.com/anna-liao/pyslet/tree/master/pyslet/qtiv2) directory, which implements QTI v2.1.

The first step is to map the GIFT features to the QTI v2.1 features.  As I go through pyslet.readthedocs.io and the pyslet source code, I notice that the QTI specifications covers many UI/UX features, such as how the user interaction influences the next question displayed, that are not specified in the GIFT format.  GIFT specifies the syntax to specify a question and text formatting.

To simplify the task, I am just going to focus on multiple choice.

Here are examples of a multiple choice question in GIFT:

// multiple choice with specified feedback for right and wrong answers
::Q2:: What's between orange and green in the spectrum? 
{ =yellow # right; good! ~red # wrong, it's yellow ~blue # wrong, it's yellow }

// multiple numeric answers with partial credit and feedback
::Q7:: When was Ulysses S. Grant born? {#
         =1822:0      # Correct! Full credit.
         =%50%1822:2  # He was born in 1822. Half credit for being close.
}

It's still not clear to me how partial credit, scoring, and displaying feedback are implemented in QTI, and whether that is implemented in pyslet.  I will look into it in more detail later.

Here is the [example](https://www.imsglobal.org/question/qtiv2p2/imsqti_v2p2_impl.html#3.2) of multiple choice in the QTI documentation.  It is specified in the choiceInteraction object: [pyslet doc for choiceInteraction](https://pyslet.readthedocs.io/en/latest/qtiv2/interactions.html#simple-interactions) and [choiceInteraction class in pyslet source code](https://github.com/swl10/pyslet/blob/master/pyslet/qtiv2/interactions.py#L140).  Ignoring the xml tags for QTI, the class for the GIFT version would be quite simple.

Would it be appropriate to implement GIFT multiple choice as follows?

pyslet/gift/questions.py

    class MultipleChoice(BaseClass):
          def __init__(self):
              self.maxChoices = 1
              self.minChoices = None

I guess I'm unsure on the best practice to implement a new class that follows the same structure for QTI, since QTI is so much more complex than GIFT.

***

unittest for QTI 2.1, [test_boolean](https://github.com/swl10/pyslet/blob/master/unittests/test_imsqtiv2p1.py#L104)

[GIFT True False question format](https://docs.moodle.org/32/en/GIFT_format#True-false)

If I write a gift.test_boolean, would I check for {T} or T?  It would depend on how the text file is parsed.

***

(Dec 19, 2016)

Examining structure of QTI multiple choice question.  [Here](https://www.imsglobal.org/question/qtiv2p2/examples/items/choice.xml) is a multiple choice question with one correct response from the QTI v2.2 spec.  In the exam, the response selection is a radio button.

[Here](https://www.imsglobal.org/question/qtiv2p2/examples/items/choice_multiple.xml) is a multiple choice question with multiple correct responses.  There is multiple cardinality, and correct value could be more than one value.  Response selection is in the form of check boxes.





