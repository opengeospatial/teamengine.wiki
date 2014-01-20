## 2014-01-20
Participants: Richard M.,Luis B.

Agenda:
* GitHub
   * Will test this week. Creating a new branch, building etc.
   * Will wait to next week to move the tests
   * Maybe good idea a good idea to create a separate repository to TE instructions 
   * Will check a plugin to build rst with Maven 
* New Releases for [te2](http://cite.opengeospatial.org/te2/) 
   * WFS 2.0 and GML 3.2.1 will be release next week
   * Ask other developers for changes
* Issue
   * none

## 2014-01-13

Participants: Richard M., Sebastian G., Luis B.

Minutes:

Issue with TE upgrade and discrepancy with old tests:
   * Most common sources of error is because previously errors they were logged and showed no evidence in the report. It can occur when x path 2 function is called with incorrect argument (input arg is a list) or matching multiple items, when it is only expecting one.
   * WMTS TE integration had some problems. Lack of unit tests.
   * Idea: Make virtual machine with reference implementations

Issue 898. Working group provided feedback. Need to roll back to TE.

Need to review deprecation policies, since some old tests are still useful. 
    