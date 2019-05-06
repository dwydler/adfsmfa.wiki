# MFA TOTP Provider
The Provider of type "TOTP" is based on the implementation of the rfc of IETF rfc4226 and rfc6238.
><https://tools.ietf.org/html/rfc6238>
>
Google's initial project only supports some of the features that are emitted, for example the hash algorithm is limited to SHA1,\
the digit number of the code is 6, and the code renewal time is every 30 seconds.\
The key is 128 bits, of which only 80 will be used to generate the QRCode.

To remain compatible with the different Applications available in different Stores, we respect these choices.\
However, the hash level can be up to 512 bits, and the keys can range from 128 to 2048 bits (RSA cert).\
Some applications like Authy are able to handle a hash or more complex keys.\
This provider is now replaceable by your own implementation, for example to generate 8-digit code every minute. you can easily manage hardware tokens, and dongles
## Managing MFA TOTP Provider
You can view or modify your Provider configuration.

To view your configuration you must use PowerShell applets or the MMC.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAProvider –detailed** to get information.
>+ type **get-help Set-MFAProvider –detailed** to get information.
>+ Enter your command>
>```powershell
>Get-MFAProvider -ProviderType Code
>```
>```powershell
> $c = Get-MFAProvider -ProviderType Code
>...
>Set-MFAProvider -ProviderType Code -Data $c
>```

## MFA TOTP Provider Properties
Property|Value|Comments
:---|:---:|:---
**Enabled**|True|Does the provider is accessible to users
**EnrollWizard**|True/False|Does the provider supports Wizards, and Wizard is accessible to users
**ForceWizard(1)**|Disabled|Values can be **Disabled**, **Enabled**, **Strict**<br>When a user select "I do not have the code". After successfull authentication, if enabled or strict, the user MUST execute the wizard to register all the required properties<br>If **Strict** the user cannot cancel the opération
**PinRequired**|False|Does MFA require an additional code PIN
**TOTPShadows**|2|Number of "historic" codes allowed.<br>Sometimes 30 seconds are not enough for a user, in this case the first code displayed will be accepted for 1 minute and 30 seconds
**Algorithm**|SHA1|Hash algorythm used to generate the final Key (QRCode or App)<br>**SHA1**, **SHA256**, **SHA384** and **SHA512**.<br>Authy App is supporting all of these hash modes<br>If you use SHA512 for example, the component will try a "downgrade" in case your OTP Application supports only SHA1
**WizardOptions**|All|**All**, **NoMicrosoftAuthenticator**, **NoGoogleAuthenticator**, **NoAuthyAuthenticator**, **NoGooglSearch**<br> Values must be conbined with **-bxor** with PoweShell
**FullQualifiedImplementation(1)**|string|If you want to replace default provider with your own solution, you must specify the Full Qualified replacement class<br>This implementation MUST implement **IExternalProvider** or subclass **BaseExternalProvider** abstract class
**Parameters(1)**|string|Configuration parameters passed to the component

(1) Only available with PowerShell

### Example
>```powershell
>$c = Get-MFAProvider -ProviderType code
>$c.WizardOptions = ([MFA.PSOTPWizardOptions]::NoAuthyAuthenticator
>               -bxor [MFA.PSOTPWizardOptions]::NoGoogleAuthenticator)
>$c.Algorithm = [MFA.PSHashMode]::SHA512
>Set-MFAProvider -ProviderType code -Data $c
>```

## Managing MFA Keys
You can view or modify your Provider configuration.

To view your configuration you must use PowerShell applets or the MMC.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAConfigKeys –detailed** to get information.
>+ type **get-help Set-MFAConfigKeys –detailed** to get information.
>+ Enter your command>
>```powershell
>Get-MFAConfigKeys
>```
>```powershell
>$c = Get-MFAConfigKeys
>...
>Set-MFAConfigKeys $c
>```
## Managing MFA Keys Properties
Property|Value|Comments
:---|:---:|:---
**KeysFormat**|RNG|Keys generator mode<br>**RNG**<br>**RSA** you must run **Install-MFACertificate**<br>**CUSTOM** you must run **New-MFASecretKeysDatabase**
**LibVersion (1)**|V1 or V2|Encryption library version<br>**V1** : All versions before 2.4<br>**V2** : version 2.4 and upper<br>V1 is deprecated, See Encryption
**XORSecret (1)**|ABC...789|Your secret key for XOR operations, empty=default key<br>See encryption
**KeyGenerator**|ClientSecret512|Key length for **RNG** generator<br>**Guid**<br>**ClientSecret128**<br>**ClientSecret256**<br>**ClientSecret384**<br>**ClientSecret512**
**KeySize**|KeySize128|Display Key Size, Key is truncated at the display Key size. usefull for smaller QRCodes<br>**KeySizeDefault**<br>**KeySize512**<br>**KeySize1024**<br>**KeySize2048**<br>**KeySize128**<br>**KeySize256**<br>**KeySize384**
**CertificateThumbprint**|FFFFF...0123|ThumbPrint of the MFA certificate in **RSA** mode<br>you must run **Install-MFACertificate**<br>The certificate must be deployed on each ADFS Server. passord is blank (by default), we use the public and private key for RSA encryption
**CertificateValidity**|5|Certificate duration in years used in **RSA** and **CUSTOM** modes
**ExternalKeyManager**|object|Properties for CUSTOM mode object using an SQL Database

(1) Only available with powerShell

## Using RNG Mode
**RNG** is the default key generation mode, you can choose the size of your keys (128 to 512 bytes).\
RNG (Random Number Generator) is a reliable algorithm for generating truly random numbers.\
The generated keys can ultimately be shared among multiple users because no additional information is added.\
This mode is sufficient for the majority of usecases, and allow the generation of a reliable keys.\
You can view or modify your Provider configuration.

>```powershell
>$c = Get-MFAConfigKeys
>$c.KeysFormat = [MFA.PSSecretKeyFormat]::RNG
>Set-MFAConfigKeys $c
>```
## Using RSA Certificate mode
When choosing **RSA** mode, we use a certiificate to encrypt the random key, and we include inside the name of the user.\
A verification is made when the user logon. the key can not be shared between multiple users.\
Encryption is done with RSA 2048 bits and CNG padding is used if available.\
All user keys must be nenewed when the certificate expires or simply if you change it.\
To view your configuration you must use PowerShell applets or the MMC.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Install-MFACertificate –detailed** to get information.
>+ Enter your command>
>```powershell
>$c = Get-MFAConfigKeys
>$c.KeysFormat = [MFA.PSSecretKeyFormat]::RSA
>Set-MFAConfigKeys $c
>```
>```powershell
>Install-MFACertificate
>```
>```powershell
>Install-MFACertificate -RSACertificateDuration 10 -RestartFarm
>```
Remember : You must deploy this certificate on all others ADFS Servers (not Proxies) at **machine/personal** level in certstore
## Using CUSTOM mode (RSA cert per user)
When choosing **CUSTOM** mode, we use a certificate par user to encrypt the random key, and we include inside the name of the user\
A verification is made when the user logon. the key can not be shared between multiple users.\
Encryption is done with RSA 2048 bits and CNG padding is used if available.\
User key must be nenewed when the certificate expires or simply if you change it.\
Because users keys and certificates are store in SQL Server database, you must create a database on a full instance of SQL Server with **New-MFASecretKeysDatabase** PowerShell cmdlet or use MMC snapin.\
If you are using an SQL Server 2016 instance or up, you can use encrypted columns to be compliant with **RGPD** (GDPR).\
In this case, only ADFS Servers can read database informations, not your DBA's... otherwise you need to deploy the certificate on your database server.
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAConfigKeys –detailed** to get information.
>+ type **get-help Set-MFAConfigKeys –detailed** to get information.
>+ Enter your command>
>```powershell
>$c = Get-MFAConfigKeys
>$c.KeysFormat = [MFA.PSSecretKeyFormat]::CUSTOM
>Set-MFAConfigKeys $c
>```
>```powershell
>(Get-MFAConfigKeys).ExternalKeyManager
>```
## Managing MFA External Keys Manager Properties
Property|Value|Comments
:---|:---:|:---
**ConnectionString**|string|Database connection string
**FullQualifiedImplementation**|string|If you want to replace default Key manager with your own solution, you must specify the Full Qualified replacement Class<br>This implementation MUST implement **ISecretKeyManager** interface
**Parameters**|string|Configuration parameters passed to the component
**IsAlwaysEncrypted**|False|If True, using SQL Server 2016 encrypted columns
If using Encrypted Columns
**ThumbPrint**|89C4...CB28|Encrypted columns certificate ThumbPrint<br>This certificate must be deployed on each ADFS Server, password is blank, at **machine/personal** level in certstore
**CertificateValidity**|5|Validity of the certificate (in years)
**CertReuse**|False|if True, do not generate a new certificate for columns encryption
**KeyName**|adfsmfa|Name of the encryption columns SQLServer Key, you can change it if you want
## Creating MFA Custom Keys Database
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help New-MFASecretKeysDatabase –detailed** to get information.
>+ Enter your command>
>```powershell
># Using an SQL account for connecting to the MFA Keys Database
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>        -UserName sqlaccount -Password pass
>
># Using a domain account for connection to the MFA Keys Database
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>        -UserName Domain\ADFSaccount
>
># Using ADFS managed account for connecting to the new MFA Keys Database
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>         -UserName Domain\ADFSManagedAccount$
>```
>Creating a MFA Database with **Always Encrypted Columns** (SQLServer 2016+)
>```powershell
># Using an SQL account for connecting to the MFA Keys Database
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>        -UserName Domain\ADFSaccount -Encrypted
>
># Using a domain account for connection to the MFA Keys Database
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>        -UserName Domain\ADFSaccount -Encrypted -EncryptedKeyName mykey
>
># Using ADFS managed account for connecting to the new MFA Keys Database
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>        -UserName Domain\ADFSManagedAccount$ -Encrypted -ReuseCertificate
>        -ThumPrint  0123456789ABCDEF...
>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDB
>         -UserName Domain\ADFSManagedAccount$ -Encrypted -ReuseCertificate
>         -ThumPrint  0123456789ABCDEF... -EncryptedKeyName mykey

## Encryption
## Security enhancements

*Before all things, do not put this version into production until you have carefully read the following*

We implemented a more secure version for managing key users. this new version is the default (V2). this implies for the users of a previous version to regenerate all the keys of the users, or to revert to the previous version (V1).

* from version 1 to version 2.3 -> LibVersion = 1
* from version 2.4 and greater -> LibVersion = 2 or 1

You can only change the version of the encryption library by using PowerShell

##### Set encryption librairy to be compatbile for adfsmfa 2.3 config and lower : 
```powershell
$c = Get-MFAConfigKeys
$c.LibVersion = 1
Set-MFAConfigKeys $c
```
##### Set encryption librairy to be compatbile for adfsmfa 2.4 config and greater : 
```powershell
$c = Get-MFAConfigKeys
$c.LibVersion = 2
Set-MFAConfigKeys $c
```
```powershell
$c = Get-MFAConfigKeys
$c.LibVersion = 2
$c.XORSecret = "your secret string"
Set-MFAConfigKeys $c
```

>**You must remember that if you change the LibVersion ALL the users keys will became invalid**

### Security Issue
*In version V1, there is a security issue. 
If the keys are well encrypted, the keys are not decrypted before using it. this problem could allow an attacker with access to your repositories (ADDS, SQL) to read the keys and use them.
This is especially true for the RNG and RSA stored in ADDS. Unless you use a confidential tagged attribute (**searchFlags** Property set to **0x80**, bit 7 set), otherwise with a simple LDAP query, you can read the values.
If you use SQL storage, the attacker must have the ADFS or SQL DBA account. if you are using "Always Encrypted Columns", there's no issue.*
**An external attacker (from the internet) can not access this vulnerability.**

*Version 2 of the library resolves this vulnerability*

#### to be more precise, look at the synthesis tables below.
### Library V1 (adfsmfa 1.0 -> 2.3)
Type|Description|Risks|Score|Comments
:--------|:------|:------|:------:|:--------
**RNG/ADDS**|Random generated number (size 128 to 1024 bits)<br>base64 encoded|Anyone on the corporate network<br>can read the keys of users with<br>an LDAP query.<br>The attribute that stores the key must be flagged<br>with searchFlags = 0x80. <br>This requires a modification of the ADDS scheme |20|Upgrade as soon as possible to LibVersion V2
**RNG / SQL**|Random generated number (size 128 to 1024 bits)<br>base64 encoded|An attacker with access to the SQL instance and<br>rights on the MFA database can retrieve the user keys and use them.<br>If you use "Always Encrypted Columns" the risk is reduced<br>because requires the specific SQL encryption certificate|50|Upgrade as soon as possible to LibVersion V2
**RSA/ADDS**|A random key from 128 to 1024 bits and the user name<br>is encrypted with a certificate (RSA 2048 bits)<br>base64 encoded|Anyone on the corporate network<br>can read the keys of users with<br>an LDAP query.<br>The attribute that stores the key must be flagged<br>with searchFlags = 0x80. <br>This requires a modification of the ADDS scheme |40|Upgrade as soon as possible to LibVersion V2
**RSA/SQL**|A random key from 128 to 1024 bits and the user name<br>is encrypted with a certificate (RSA 2048 bits)<br>base64 encoded|An attacker with access to the SQL instance and<br>rights on the MFA database can retrieve the user keys and use them.<br>If you use "Always Encrypted Columns" the risk is reduced<br>because requires the specific SQL encryption certificate|80|Consider switching to LibVersion V2
**RSA/CUSTOM**|A random key from 128 to 1024 bits and the user name<br>is encrypted with a certificate (RSA 2048 bits) per user<br>base64 encoded|An attacker with access to the SQL instance and<br>rights on the MFA database can retrieve the user keys and use them.<br>If you use "Always Encrypted Columns" the risk is reduced<br>because requires the specific SQL encryption certificate|80|Consider switching to LibVersion V2.
 
To generate the TOTP key, the user key is then encoded in Base32. then finally hashed with SHA1-SHA256 and the current time to produce the TOTP code

### Library V2 (adfsmfa 2.4 -> up)
Type|Description|Risks|Score|Comments
:--------|:------|:------|:------:|:--------
**RNG/ADDS**|Random generated number (size 128 to 1024 bits)<br>with username checksum<br>A XOR function is applied<br>base64 encoded|Anyone on the corporate network<br>can read the keys of users with<br>an LDAP query.<br>The attribute that stores the key must be flagged<br>with searchFlags = 0x80. <br>The attacker must apply the **good XOR function**|60|Consider switching to RSA or RSA CUSTOM
**RNG/SQL**|Random generated number (size 128 to 1024 bits)<br>with username checksum<br>A XOR function is applied<br>base64 encoded|An attacker with access to the SQL instance and<br>rights on the MFA database can retrieve the user keys and use them.<br>If you use "Always Encrypted Columns" the risk is reduced<br>because requires the specific SQL encryption certificate<br>The attacker must apply the **good XOR function**|70|Consider switching to RSA or RSA CUSTOM
**RSA/ADDS**|A random 1024 bits key and the username checksum<br>is encrypted with a certificate (RSA 2048 bits)<br>A XOR function is applied<br>base64 encoded|Anyone on the corporate network<br>can read the keys of users with<br>an LDAP query.<br>The attacker must **decrypt the key with the RSA certificate** and apply the **good XOR** function |80|You must secure your certificate, mark it as not exportable and just allow the ADFS account to access the private key
**RSA/SQL**|A random 1024 bits key and the username checksum<br>is encrypted with a certificate (RSA 2048 bits)<br>A XOR function is applied<br>base64 encoded|An attacker with access to the SQL instance and<br>rights on the MFA database can retrieve the user keys and use them.<br>If you use "Always Encrypted Columns" the risk is reduced<br>because requires the specific SQL encryption certificate<br>The attacker must **decrypt the key with the RSA certificate** and apply the **good XOR** function |90-100|You must secure your certificate, mark it as not exportable and just allow the ADFS account to access the private key
**RSA/CUSTOM**|A random 1024 bits key and the username checksum<br>is encrypted with a certificate (RSA 2048 bits) per user<br>A XOR function is applied<br>base64 encoded<br>Each certificate has his own password|An attacker with access to the SQL instance and<br>rights on the MFA database can retrieve the user keys and use them.<br>If you use "Always Encrypted Columns" the risk is reduced<br>because requires the specific SQL encryption certificate<br>The attacker must **decrypt the key with the RSA certificate** and apply the **good XOR** function|100|

To generate the TOTP key, the user key is then encoded in Base32. then finally hashed with SHA1-SHA256 and the current time to produce the TOTP code
## Managing MFA OTP Provider with MMC
>+ Log on the a primary ADFS server  as administrator
>+ Launch MMC snappin

![MMC OTPPROV](otpproviderconfig.png)
  
