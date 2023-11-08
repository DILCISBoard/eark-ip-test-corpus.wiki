Welcome to the eark-ip-test-corpus wiki!

This wiki describes the E-ARK information package validation test corpus (hereafter called the test corpus).

In general the test corpus comprises a set of human readable and machine readable test cases which also includes E-ARK information packages that contain valid and invalid samples related to each of the requirements within the following specifications: 
o	the Common Specification for Information Packages (hereafter called [CSIP](https://earkcsip.dilcis.eu/))
o	the E-ARK Specification for Submission Information Packages (hereafter called [SIP](https://earksip.dilcis.eu/))
o	the E-ARK Specification for Dissemination Information Packages (hereafter called [DIP](https://earkdip.dilcis.eu/)) 

What is a test case? 
A test case is an xml file which is named testCase.xml. It follows a certain structure due to a general xml schema. Its main purpose is to:
-	describe a set of rules that are the fine grained tests needed to completely validate a requirement in one of the E-ARK specifications. 
-	describe packages that either conform to or violate the set of rules laid out in the test case.
-	link to the name and location of the described packages.

For a detailed description of the elements and the structure of the testCase.xml see wiki


Why do we have a test corpus?
The test corpus has served and continues to serve these main purposes:
1)	Every test case represents simple and implemented samples of E-ARK information packages that are either valid or invalid according to a requirement in a E-ARK specification. This way users of the E-ARK specifications can easily get hands and eyes on examples when trying to understand the specifications.
2)	The test corpus provides a set of test cases and information packages that can be used to test software validators for the E-ARK specifications.
3)	The development of the test corpus is an exploration of the testability of requirements – the development of the test corpus therefore produces a lot of feedback to the authors and owners of the E-ARK specifications.