## A set of rules to a single requirement?

The need for possibly multiple rules to a “single” requirement is necessary. This can be illustrated if we for example look at the first requirement for the root METS.xml in the CSIP version 2.1.0:
 
![image](https://github.com/DILCISBoard/eark-ip-test-corpus/assets/125266829/94e24d1d-a30e-485b-8839-0ff4daea7d34)


Here we can see that there are multiple testable requirements. 
These are atomized into the following set of rules:

**Rule #1 mets/@OBJID MUST exist.**

Since the cardinality and level is 1..1 MUST this means that the @OBJID -attribute must exist once and only once in the METS.xml. Since the general METS.xsd has the @OBJID -attribute as an optional attribute an missing element will not be caught by simple xml validation if the attribute is missing. The rule is therefore set up in this test case. Notice that here is no described rule that the @OBJID -attribute cannot exist more than once since this will be caught in simple xml validation.

**Rule #2 mets/@OBJID MUST have a non-empty value.**

Since the value is a string identifier, then this rule is set up/described.

**Rule #3 If the METS document is in the root folder, mets/@OBJID SHOULD be equal to the package ID (i.e. the name of the root folder).**

Since there can be multiple METS.xmls on different levels in the information package this rule only applies for the package METS.xml.

**Rule #4 If the METS document is in a representation folder, mets/@OBJID SHOULD be equal to the representation ID (i.e. the name of the representation folder).).**

Since there can be multiple METS.xmls on different levels in the information package this rule only applies for the representation METS.xml.

Principles
----------
- Test cases should be based on a single requirement, although there may be
dependencies on other requirements.
- Metadata test cases should not generally represent invalid METS documents,
  that is issues caught by METS schema validation
- A test case incorporates a set of rules that are the fine grained tests needed to completely validate the requirement.

Atomicity
---------
Every test case should be atomic and minimal. Atomic means that it violates only a single aspect of the specification. Minimal means that it contains only the data and metadata required to ensure only a single validator error is produced.

A good starting principle is that there should be one test case per
requirement. In practise this might not always be possible.


