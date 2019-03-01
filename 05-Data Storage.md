# Managing Data Storage
During the initial configuration of the component, there is a very important configuration parameter to take into account: UseActiveDirectory.
You can decide whether to store users' MFA metadata in ADDS attributes or to use SQLServer as a repository.
Below are a few items that can help you choose.
The default is to use ADDS as repository

## Choosing between ADDS mode and SQL Mode
Servers|ADDS|ADDS Comments|SQL|SQL Comments
:---|:---:|:---|:---:|:---
**Single<br> ADFS<br> Server**|Yes|**Pro**<br><br>Most simple configuration.<br><br>No need of external platform.<br><br>Data is replicated against All DCs<br><br>Can work with any ADDS Schema version<br><br>**Cons**<br><br>Data replication can take some time<br><br>Not a good practice to write on AD :smiley:<br><br>Default config require ADDS Schema 2012|Maybe|**Pro**<br><br>Easy to share data with other applications<br><br>No replication of data needed<br><br>Must be used with “AdfsLocalClaimsProviderTrust” and <br>“AdfsLdapServerConnection” ADFS 2016<br><br>Can use Windows Internal Database if only<br>ONE ADFS server<br><br>**Cons**<br><br>Need of additional platform (SQL-Server).<br><br>No replication of data, need backup strategy.<br><br>Management is let to DBAs, not to security admins.
**Multiple<br> ADFS<br> Servers**|Yes|**Pro**<br><br>Most simple configuration.<br><br>No need of external platform.<br><br>Data is replicated against All DCs<br><br>Can work with any ADDS Schema version<br><br>**Cons**<br><br>Data replication can take some time<br><br>Not a good practice to write on AD :smiley:<br><br>Default config require ADDS Schema 2012|Yes|**Pro**<br><br>Easy to share data with other applications<br><br>No replication of data needed<br><br>Must be used with “AdfsLocalClaimsProviderTrust” and <br>“AdfsLdapServerConnection” ADFS 2016<br><br>Can use Windows Internal Database if only<br>ONE ADFS server<br><br>**Cons**<br><br>Need of additional platform (SQL-Server).<br><br>No replication of data, need backup strategy.<br><br>Management is let to DBAs, not to security admins.<br><br>Depending of your network configuration (DMZ or other) access to SQL instance must be granted and secured.
**I want to<br> use RSA<br> security options**|Yes|It's a feature|Yes|It's a feature
**I want to<br> use CUSTOM <br>RSA security options**|Yes|**Pro**<br><br>It's a feature<br><br>**Cons**<br><br>Require additional configuration (New-MFASecretKeysDatabase)<br><br>Require a full SQLServer Server for storage|Yes|**Pro**<br><br>It's a feature<br><br>**Cons**<br><br>Require additional configuration (New-MFASecretKeysDatabase)<br><br>Require a full SQLServer Server for storage
**Can I use<br>Local Claim Providers Trust<br> to authenticate users stored<br>in LDAP server and use MFA**<br>ADFS 2016+|No|ADFS requirements by design.<br><br>We cannot store users metadata in external LDAP server.|Yes|LDAP users can be registered with MFA when using SQL Mode
## Configuring ADDS Mode
If you have choose to use ADDS, you must verify or modify your ADDS config.

To view your configuration you must use PowerShell applets or the MMC.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAConfigADDS –detailed** to get information.
>+ type **get-help Set-MFAConfigADDS –detailed** to get information.
>+ Enter your command>
>```powershell
>Get-MFAConfigADDS
>```
>```powershell
> $c = Get-MFAConfigADDS
>...
>Set-MFAConfigADDS -Config $c
>```
### Properties Description
Property|Value|Comments
:---|:---:|:---
**Account**|empty (optional)|All request to ADDS are made under ADFS Service Account.<br>If you have authentication problems, you can specific the account you want to use to access ADDS forest.<br><b>domain\account</b> is the required format or managed account <b>domain\account$</b>
**Password**|empty (optional)|Password used with account
**DomainAddress**|empty (optional)|domain address in LDAP format -> mydomain.com
**KeyAttribute**|msDS-cloudExtensionAttribute10|Attribute used to store the user key (RNG, RSA)<br><b>Can be a multivalued property</b>
**MailAttribute**|msDS-cloudExtensionAttribute11|Attribute used to store personal email address<br><b>Can be a multivalued property</b>
**PhoneAttribute**|msDS-cloudExtensionAttribute12|Attribute used to store mobile phone number<br><b>Can be a multivalued property</b>
**MethodAttribute**|msDS-cloudExtensionAttribute13|Attribute used to store user’s method for MFA (Code, Mail, SMS, Azure, Choose)
**OverrideMethodAttribute**|msDS-cloudExtensionAttribute14|Attribute used to store user’s specific method for MFA (Code, Mail, SMS, Azure, Choose)
**PinAttribute**|msDS-cloudExtensionAttribute15|Pin code for user
**EnabledAttribute**|msDS-cloudExtensionAttribute18|Boolean, specify if the user account for MFA is enabled. Access would be allowed depending of the Policy Template you choose.
**MaxRows**|10000|Maximum rows per ldap query
### Sample
>```powershell
>$c = Get-MFAConfigADDS
>$c.MailAttribute = "otherMailbox"
>Set-MFAConfigADDS -Config $c
>```
### Configuring ADDS Mode with MMC
>+ Log on the a primary ADFS server  as administrator
>+ Launch MMC snappin

![MMC ADDS](ADDSConfig.png)
  
## Configuring SQL Mode
If you have choose to use SQL, you must verify or modify your SQL config.

To view your configuration you must use PowerShell applets or the MMC.\
To Use SQL Mode, you must create a SQL Database on a full SQL Server instance (standard or Enterprise)
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAConfigSQL –detailed** to get information.
>+ type **get-help Set-MFAConfigSQL –detailed** to get information.
>+ type **get-help New-MFADatabase -detailed** to get information
>+ Enter your commands>
>```powershell
>Get-MFAConfigSQL
>```
>```powershell
>$c = Get-MFAConfigSQL
>...
>Set-MFAConfigSQL -Config $c
>```
### Properties Description
Property|Value|Comments
:---|:---:|:---
**ConnectionString**| |SQL Server connection string used to connect to the MFA Database created with New-MFADatabase<br>You can use any instance and SQL version must be 2008r2 and Up
**MaxRows**|10000|Maximum rows per SQL query
*SQL Server 2016 Always encrypted columns*
**IsAlwaysEncrypted**|False|Database columns (SecretKey, Email, Phone number, PIN) are encrypted by SQL Server
**CertificateValidity**|5|Certificate duration valididy (default 5 years)
**ThumbPrint**|specific|Certificate thumprint (Must be Deployed on all ADFS Servers)
**CertReuse**|False|Used if you reuse an existing certificate for SQL Encryption
**KeyName**|adfsmfa|Encryption KeyName (default: adfsmfa)
### Sample
>```powershell
>$c = Get-MFAConfigSQL
>$c.ConnectionString =  "Persist Security Info=False;Integrated Security=SSPI;
>                         Initial Catalog=MFADatabase;Data Source=sqlserver\instance"
>Set-MFAConfigSQL -Config $c
>```
### Configuring SQL Mode with MMC
>+ Log on the a primary ADFS server  as administrator
>+ Launch MMC snappin

![MMC SQL](SQLConfig.png)
### Creating MFA SQL Database with PowerShell
The account under witch you run **New-MFADatabase** Cmdlet must have the SQLServer dbcreator role.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help New-MFADatabase -detailed** to get information
>+ Enter your commands>
>```powershell
># Using an SQL account for connecting to the MFA Database
>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase 
>                  -UserName sqlaccount -Password pwd
>```
>```powershell
># Using a domain account for connection to the MFA Database
>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase 
>                  -UserName Domain\ADFSaccount
>```
>```powershell
># Using ADFS managed account for connecting to the new MFA Database
>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase
>                 -UserName Domain\ADFSManagedAccount$
>```
>
>Creating a MFA Database with **Always Encrypted Columns** (SQLServer 2016+)
>```powershell
># Using an SQL account for connecting to the MFA Database
>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase 
>                  -UserName sqlaccount -Password pwd -Encrypted
>```
>```powershell
># Using a domain account for connection to the MFA Database
>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase 
>                  -UserName Domain\ADFSaccount -Encrypted
>```
>```powershell
># Using ADFS managed account for connecting to the new MFA Database
>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase
>                 -UserName Domain\ADFSManagedAccount$ -Encrypted
>```
*After creating a MFA Database with encryption, you must export the new certificate with the private key (.pfx), password is blank
And you must deploy this cert on all others ADFS servers*
