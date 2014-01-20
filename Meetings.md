## 2014-01-20

Agenda:
* GitHub
* New Releases for [te2](http://cite.opengeospatial.org/te2/) 
* Issue

## 2014-01-13

Participants: Ricahrd M., Sebastian G., Luis B.

Minutes:

Issue with TE updgrade and discrepancy with old tests:
   * Most common sources of error is because previously errors they were logged and showed no evidence in the report. It can occur when x path 2 function is called with incorrect argument (input arg is a list) or matching multiple items, when it is only expecting one.
   * WMTS TE integration had some problems. Lack of unit tests.
   * Idea: Make virtual machine with reference implementations

Issue 898. Working group provided feedback. Need to roll back to TE.

Need to review deprecation policies, since some old tests are still usefull. 
    