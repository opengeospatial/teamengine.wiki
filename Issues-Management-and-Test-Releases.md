### New Issue
1. New issue/comment is submitted to the tracker
2. Issue is reviewed by manager
 - Assigned to developer
 - Check that it has a specification tag (**spec=xx**)
 - Change status to (**status: needs-review**) 

### TAG: status: needs-review

3. Issue is reviewed by developer
 - Review ATS and Spec
 - Review code
 - Provide comment in the issue tracker
4. Possible decisions de developer:
 - It requires help from the SWG: 
    - Respond to the issue saying that he/she will communicate with SWG becuase he/she is unsure about what to do
    - Tag issue (**status: reviewed-needs-help-swg**) 
 - It requires a fix of the implementation by the submitter: 
    - Propose fix to the submitter
    - Tag issue (**status: reviewed-answered**)  
 - It requires fixing the test: 
    - Tag issue: (**status: reviewed-needs-fix**) 
    - Tag estimated time to fix issue (e.g. **time: 0-3**)

### TAG: status: reviewed-need-help-swg
1. Communicate with SWG
2. Bring conclusion to CITE-Forum 
3. Tag issue (**status: reviewed-discussion**)  

### TAG: status: reviewed-discussion
1. Wait for submitter response of satisfaction
 - Continue discussion 
 - Review once per week if submitter have not responded
 - If submitter is satisfied - tag issue (**resolution: not-a-bug**) 
 - After 1 month no response - tag issue (**resolution: not-a-bug**) 
2. Close issue


### TAG: status: reviewed-needs-fix
1. Manager reviews comments and time
2. Possible decisions by Manager
 - Approved it - tag issue: (**status: approved-in-queue**) 
 - If urgent tag it as (**URGENT**)
 - If not approved - tag issue: (**status: not-approved**)

### TAG: status: approved-in-queue
1. Developer gets notified
2. Developer starts working on it - tag issue: (**status: in-progress**)

### TAG: status: in-progress
1. Developer is done working on the fix 
 - commit fix to trunk
 - provide comments in the issue tracker linking to the commit
 - provide details about how the fix was verified locally (running a reference implementation, creating a units test, etc..)
 - update time tag (e.g. **time: 0-3**)
 - tag issue (**status: committed**)

### TAG: status: committed
1. One to many committed (fixes) exist for a test
2. Test is prepared for a new release - see next

### Release a new version of the test in the beta TE
1. Prepare the release in the code
 - check revision number in the config file
 - update web/relnotes
    - annotated the fix number and summary of the fix (one sentence)
 - tag trunk (e.g. r13)
 - udpate config file in trunk (e.g. r+1)
2. Create an issue in the issue tracker (e.g. Release WFS 2.0 r13 beta)
 - tag issue as (**type: release**)
 - annotate in the description the issues that are part of the release
 - annotate in the description the tasks related to the release, ([for example](https://github.com/opengeospatial/teamengine/issues/8)).
3. Release test in beta - tag issue as (**release-status: released**)
4. Check the status of tasks of the release (e.g. verification with RI, etc..)
5. If release is successful prepare release for production
6. If release is not sucessful 
 - New issues are submitted or the status of affected issues are changed to (**status: needs-review**) 
 - Tag release as **release-status: failed**
 - STOP here
7. For every issue in the release:
 - change status: **status: verified**
 - **CLOSE** it
8. Tag release as **release-status: ok**
9. **CLOSE** release

### Release a new version of the test in the production TE
1. Create an issue in the issue tracker (e.g. Release WFS 2.0 r13 production)
 - tag issue as (**type: release**)
 - annotate in the description the issues that are part of the release
 - annotate in the description the tasks related to the release, ([for example]
(https://github.com/opengeospatial/teamengine/issues/8)). - _TODO: need to create another template_
 - Assign to milestone
2. Release Test in Production
 - Update milestone
3. **CLOSE** release


### TAG: status: verified
Means that the issue was verified by Reference implementation and submitters, while the test was deployed in TE beta.





  