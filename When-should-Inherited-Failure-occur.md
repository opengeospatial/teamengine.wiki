Under these conditions of a child test will the parent be marked as **Inherited Failure**:

Child Test Status| Child Type: **Mandatory** or no type | Child Type: **MandatoryIfImplemented**
--- | --- | ---
Failed | X | X 
Skipped | X | 
Inherited Failure | X | X 

The type appears in the CTL test element:

```
<ctl:test name="wmts:GetTile.Implemented.KVP.POST" type="MandatoryIfImplemented">
```


Possible values for type are:
- Mandatory (Default if not present)
- MandatoryIfImplemented


