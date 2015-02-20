# A solution for improving reporting in TEAM ENGINE
Reporting will be the major change in TEAM Engine 5.0, to allow users to understand better the errors and possible fixes they are requiring to do to their implementations.


### Objectives of improved reporting:
* Friendly to users - if a test fails it should show why it fails and possible a fix. It should not show code exceptions
* show the arguments
* show when it run
* what conformance classes passed
* should be the same in testng and for ctl
* in both environments running in command line and web
* The report should show all the tests information and at the end a summary of failures

Also, the report should have the same output in XML when the test is run:
* command line
* rest API
* web user interface

### Approach:

For the purpose of creating better and generic reporting for all test suites, either it is CTL test or client test or TestNg java test, we think **all reports should be same as TestNg java test project**, since it will be easier for us to create all project test result information look like TestNg java test project. **After that the XslHtmlTransformer will take this xml (TestNg format) into an HTML5 document with the help of XSL.**


The major steps to be done in coding perspective :

1. Convert CTL test result and Client test result in TestNg format

      i. Create a Java code snippet in TECore.executeTest(TestEntry test, XdmNode params, XPathContext context) method which stores CTL test and client test result necessary information in Json format.

      ii. After completion of the test, then we use that Json result and convert it to TestNg project XML format, this thing run after the complete suite stop. This operation perform from TECore.execute_suite(String suiteName, List<String> params)

2. Then write a code snippet in service provider which take input as an XML (final result) and transform the result in form of HTML using xslt stylesheet we create an html file in user log directory.

![](https://lh5.googleusercontent.com/rgaj3cX4fDmpcmRG7onl2iDLVbZxyIL3aRfxoo2zakfuB_xI4nVMEpURyzHkrhz52S_KesrorB0=w1293-h563)

From the above diagram steps can be listed as:

1.	Get result from ctl/client test in form of json.
2.	Then convert that json result in form of xml which look same as testng result
3.	Parse this xml result with xslt sheet (which is written in Teamengine service provider).
4.	Then generate another xml result which contain all information including all html tag.
5.	And save this data into user log directory.

By this approach we get following advantage:

●	When we ran the TestNgest via REST API at that time result comes in the form of XML so if we pass that XML result to new snippet which written in service provider part it converts it into an html.


