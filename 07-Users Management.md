# Users Management

User management, what is it ?\
In order to use the MFA, your users must have been registered in the system. as such they must provide you or you must provision some information for authentication 2 factors.\
Depending on the configuration of the component (UserFeatures), your users may have to enter the information by their own means (Default Template), or you can do it more administratively by creating the accounts yourself.

## Managing Users
You can view or modify All users properties.

To manage users you must use PowerShell applets or the MMC.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help <b>\*MFAU\*</b>** to get information.
>+ Enter your command>
>```powershell
>Get-MFAUsers
>```
>```powershell
> $c = Get-MFAUsers
>...
>Set-MFAUsers $c
>```
## Basic management operations (CRUD)

List o PowerShell cmds to Add, Get, Delete or Update users

### Selecting Users
To Select users users with PowerShell applets .
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAUsers -detailed** to get information.
>+ Enter your command>
>```powershell
># Get All active Users
>Get-MFAUsers
>
># Get All Users
>Get MFAUsers -IncludeDisabled
>Get MFAUsers -All
>```
>
