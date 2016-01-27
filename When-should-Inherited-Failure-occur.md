CTL tests allow to tag tests using the attribute "type". For example:

```
<ctl:test name="wmts:GetTile.Implemented.KVP.POST" type="MandatoryIfImplemented">
```

Possible values for type are:
- Mandatory (Default if not present)
- MandatoryIfImplemented

The result of a test that have sub-tests depends on the results of its sub-tests and their types. The table bellows presents the conditions of a child test that will trigger the parent test to be marked as **Inherited Failure**:

Child Test Status| Child Type: Mandatory or no type | Child Type: MandatoryIfImplemented
--- | --- | ---
Failed | X | X 
Skipped | X | 
Inherited Failure | X | X 


