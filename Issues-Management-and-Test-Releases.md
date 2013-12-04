### New Issue
1. New issue/comment is submitted to the tracker
2. Issue is reviewed by manager
 - Assigned to developer
 - Check that it has a specification tag (**spec=xx**)
3. Issue is reviewed by developer
 - Review ATS and Spec
 - Review code
 - Provide comment in the issue tracker
4. Possible decisions de developer:
 - It requires more discussion: Tag issue (**status: reviewed-discussion**) 
 - It requires a fix by the submitter: 
  - Propose fix to the submitter
  - Tag issue (**status: reviewed-discussion**)  
 - It requires fixing the test: 
  - Tag issue: (**status: reviewed-needs-fix**) 
  - Tag estimated time to fix issue (e.g. **time: 0-3**)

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
 - Approved it - tag issue: (**status: queued**) 
 - If urgent tag it as (**URGENT**)
 - If not approved - tag issue: (**status: not approved**)

### TAG: status: queued
1. Developer gets notified
2. Developer starts working on it - (**status: in Progress**)
3. Developer is done working on the fix - (**status: fixed**)
 - commit fix to trunk
 - link to the commit
 - provide additional comments
 - provide details about how the fix was verified locally (running a reference implementation, creating a units test, etc..)
 - update time tag (e.g. **time: 0-3**)

### TAG: status: fixed
1. One to many fixes exist for a test
2. Test is prepared for a new release - see next

### Release a new version of the test in the beta TE
1. Prepare the release in the code
 - check revision number in the config file
 - update web/relnotes
 - tag trunk (e.g. r13)
 - udpate config file (e.g. r+1)
2. Create an issue in the issue tracker (e.g. Release WFS 2.0 r13 beta)
 - tag issue as (**type: release**)
 - annotated in the description the tasks related to the release.([see example](https://github.com/opengeospatial/teamengine/issues/8))
3. Release test in beta - tag issue as (**release-status: released**)
4. Check the status of tasks of the release (e.g. verification with RI, etc..)
5. If release is successful prepare release for production
6. Tag release as **release-status: ok**
7. Close release.
8. For every issue in the release change status: **status: closed and verified**

### Release a new version of the test in the production TE
1. Create an issue in the issue tracker (e.g. Release WFS 2.0 r13 production)

 





  