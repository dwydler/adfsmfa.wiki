# General Settings
To modify some basic properties of the MFA configuration. As a general rule, the default values propose optimal operation.
Define the mail from the administrative contact, choose ADDS Mode and SQL Mode, set the security policy remain options to which we can not respond by default.

To view your configuration you must use PowerShell applets or the MMC.

## Changing configuration with PowerShell
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAConfig –detailed** to get information.
>+ type **get-help Set-MFAConfig –detailed** to get information.
>+ Enter your command>
>```powershell
>Get-MFAConfig
>```
>```powershell
> $c = Get-MFAConfig
>...
>Set-MFAConfig -Config $c
>```
## Properties Description

List of all prperties you can access using **Get-MFAConfig** and update with **Set-MFAConfig**

Properties|Values |Comments
:--------|:------:|:--------
**DeliveryWindow**|300|An OTP code change every 30 seconds, no network transmission occurs, it’s computed. but for external systems we rely on the transmission of the data like email providers or SMS gateways, the time to distribute the access code to the user is not guaranteed. DeliveryWindow is the maximun time allowed for submitting the OTP Code. this value is in seconds 300 (5 minutes)
**MaxRetries**|3|Maximum number of code errors befor rejecting the connection
**PinLength**|4|PIN length wehen using pin (activation on each provider)
**DefaultPin**|1234|Default PIN value
**Issuer**|specific|String representing your company (eg : contoso), you must change it. this property is used in email and SMS for example. default is : MFA
**UseActiveDirectory**|True|This property allows you to set the operating mode for storing user credentials. The default is to use Active Directory (requires an AD 2012 schema, and uses the msDS-cloudExtensionAttribute10 attributes to msDS-cloudExtensionAttribute18), or to store this information on SQLServer in a specific database (see New-MFADatabase ). See later “Choose between ADDS or SQL mode”
**CustomUpdatePassword**|True|Use of our custom “Change password form”, after identification when managing user properties. if No, use of standard ADFS form if your ADFS administrators have enabled required endpoint : /adfs/portal/updatepassword/
**KeepMySelectedOptionOn**|True|Allow users to select their default provider (otp, mail sms, etc...)
**ChangeNotificationsOn**|True|Send Email notifications after each profile modification
**DefaultCountryCode**|specific|Country code, usefull when sending SMS
**DefaultProviderMethod**|Choose|Default  Provider for each new activated user (Choose, Code, Email, External, Azure) V2.4.4720.0002
**AdminContact**|valid email|Default administrative email (admin@contoso.com or noreply@contoso.com)
**UserFeatures**||Used to configure how users can register or enable their MFA account, and if users can manage their options alone. Values must be mixed with a binary OR.It’s more simple to use **Set-MFAPolicyTemplate** and use predefined models. Models are described later
**UiKind**|Default|ADFS UI configuration **Default**: Standard UI, **Default2019**: Centered UI (ADFS 2019 only or custom theme), it's bette to use **Set-MFAThemeMode** cmdlet to change this values
**UseUIPaginated**|False|Use of paginated UI introduced with ADFS 2019. it's bette to use **Set-MFAThemeMode** cmdlet to change this values
**AdvertisingDays**|1-31|When users are prompted to register their account for MFA.Specifies the range of days during which a callback is imposed
**ReplayLevel**|Disabled|Against the replay of totp code : **Disabled (0)** Replay detection is not active. **Intermediate (1)** Replay detection is active, but allow replays from the same computer (usefull for developers with multi browsers) **Full (2)** Replay detection is active (a TOTP code cannot be used multiple times)

### Some Samples
>```powershell
>$c = Get-MFAConfig
>$c.UseActiveDirectory = $false    # Switching to SQL Mode
>$c.AdvertisingDays.FirstDay = 5
>$c.AdvertisingDays.LastDay = 10
> $c.UserFeatures = ([MFA.PSUserFeaturesOptions]::AdministrativeMode -bxor 
>                    [MFA.PSUserFeaturesOptions]::AllowEnrollment)
>$c.ReplayLevel = 2
>Set-MFAConfig -Config $c
>```

## Changing configuration with MMC Console
>+ Log on the a primary ADFS server  as administrator
>+ Launch MMC snappin

![MMC General](GeneralSettings.png)
  
## User Features Policies Templates

Description of the different policies for User Activation.

Policy|Values |Comments
:--------|:------|:--------
**Free**|**BypassDisabled**<br>**BypassUnRegistered**<br>AllowManageOptions<br> AllowChangePassword<br>AllowEnrollment|- Access is allowed if MFA account is disabled<br>- Access is allowed if user is not registered<br>- User can manage password and options (after successful MFA process)<br>- User can use Wizards for enrollment<br>- The user must ask administators to activate his MFA account
**Open**|**BypassDisabled**<br>**AllowUnRegistered**<br>AllowManageOptions<br> AllowChangePassword<br>AllowEnrollment|- Access is allowed if MFA is disabled<br>- Access is allowed if user account is not registered, user is prompted to set his metadata (email, phone,QRCode, ...)<br>- User can manage password and options (after successful MFA process)<br>- User can use Wizards for enrollment
**Default**|**AllowDisabled**<br>**AllowUnRegistered**<br>AllowManageOptions<br>AllowChangePassword<br>AllowEnrollment|- Access is allowed if MFA is disabled but user is prompted to set his metadata (email, phone,…)<br>- Access is allowed if user account is not registered, but user is prompted to set his metadata (email, phone,…)<br>- User can manage password and options (after successful MFA process)<br>- User can use Wizards for enrollment
**Mixed**|**AllowManageOptions**<br>**AllowChangePassword**<br>**AllowEnrollment**|- Access not allowed, the user must register when prompted.<br>- User can manage password and options (after successful MFA process)<br>- User can use Wizards for enrollment
**Managed**|**BypassDisabled**<br>AllowChangePassword<br>**AllowProvideInformations**<br>**AdministrativeMode**|- Access is allowed if MFA is disabled<br>- Access is allowed if user account is not registered, but user is prompted for sending activation request to administrators by email, metadata validation is made by admins<br>- User can manage his password (after successful MFA process)
**Strict**|**AllowProvideInformations**<br>**AdministrativeMode**|- Access not allowed, if MFA account is not registered or not enabled. the user is prompted for sending activation request to administrators by email
**Administrative**|**AdministrativeMode**|- Access not allowed, if MFA account is not registered or not enabled. the user must contact administrators to gain access.

## Changing Web UI Themes
ADFS 2019 introduced the management of several types of user interfaces, aka: Modern Logon UI.\
A centered interface and a centered / paginated interface.\
adfsmfa supports these new visual types.
Paginated mode is required in ADFS 2019 to position MFA prodivers as first authentication factor (passwordless)\
To switch from the classic interface (2012r2/2016/2019) to the new interface (2019) please respect the following.

>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Set-MFAThemeMode –detailed** to get information.
>+ Enter your command>
>```powershell
># Set UI to Default (2012r2/2016/2019)
>Set-MFAThemeMode -UIKind Default -Theme MyTheme
>```
>```powershell
># Set UI to Default219 Centred UI (2019)
>Set-MFAThemeMode -UIKind Default2019 -Theme MyTheme2019
>```
>```powershell
># Set UI to Paginated 2019 (2019)
>Set-MFAThemeMode -UIKind Default2019 -Theme MyTheme2019 -Paginated
>```
*Changing UI Themes is only available with PowerShell Cmdlet*