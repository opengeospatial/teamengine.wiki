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
 - If submitter is satisified - tag issue (**resolution: not-a-bug**) 
 - After 1 month no response - tag issue (**resolution: not-a-bug**) 
2. Close issue

### TAG: status: reviewed-needs-fix
1. Manager reviews comments and time
2. Possible decisions by Manager
 - Approved it - tag issue: (**status: queued**) 
 - If urgent tag it as (**URGENT**)
 - If not approved - tag issue: (** status: not approved**)




  