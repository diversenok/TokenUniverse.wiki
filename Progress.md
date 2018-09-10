### Settable info classes on Windows 7

Otherwise `NtSetInformationToken` returns `STATUS_INVALID_INFO_CLASS`.

TokenInformationClass      | Value | Documented | Implemented | Privilege              | Comment | 
-------------------------- |:-----:|:----------:|:-----------:|:----------------------:| ------- |
TokenOwner                 | 4     |     +      |             | No?                    | 
TokenPrimaryGroup          | 5     |     +      |             | No?                    | 
TokenDefaultDacl           | 6     |     +      |             | No                     | 
TokenSessionId             | 12    |     +      |      ✓      | SeTcbPrivilege         | 
TokenSessionReference      | 14    |            |             | SeTcbPrivilege         | Is not gettable?                                          
TokenAuditPolicy           | 16    |            |             | SeTcbPrivilege         | 
TokenOrigin                | 17    |     +      |             | SeTcbPrivilege         | 
TokenLinkedToken           | 19    |            |             | SeCreateTokenPrivilege | Links logon sessions                     
TokenVirtualizationAllowed | 23    |            |             | SeCreateTokenPrivilege | 
TokenVirtualizationEnabled | 24    |            |             | No?                    | 
TokenIntegrityLevel        | 25    |     ±      |      ✓      | No ↓, SeTcbPrivilege ↑ | 
TokenUIAccess              | 26    |            |      ✓      | SeTcbPrivilege         | 
TokenMandatoryPolicy       | 27    |            |      ✓      | SeTcbPrivilege         | 
