# General Settings
To modify some basic properties of the MFA configuration. As a general rule, the default values propose optimal operation.
Define the mail from the administrative contact, choose ADDS Mode and SQL Mode, set the security policy remain options to which we can not respond by default.

To view your configuration you must use PowerShell applets or the MMC.

## Changing configuration with PowerShell
>+ Log on the a primary ADFS server  as administrator
>+ Launch a new PowerShell session as administrator
>+ type **get-help Get-MFAConfig –detailed** to get information.
>+ type **get-help Set-MFAConfig –detailed** to get information.
>+ Enter your command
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
**UserFeatures**||Used to configure how users can register or enable their MFA account, and if users can manage their options alone. Values must be mixed with a binary OR. It’s more simple to use **Set-MFAPolicyTemplate** and use predefined models. Policies models are described later
**UiKind**|Default|ADFS UI configuration **Default**: Standard UI, **Default2019**: Centered UI (ADFS 2019 only or custom theme), it's bette to use **Set-MFAThemeMode** cmdlet to change this values
**UseUIPaginated**|False|Use of paginated UI introduced with ADFS 2019. it's bette to use **Set-MFAThemeMode** cmdlet to change this values
**AdvertisingDays**|1-31|When users are prompted to register their account for MFA.Specifies the range of days during which a callback is imposed
**ReplayLevel**|Disabled|**Disabled (0)**<br>- Replay detection is not active (default)<br>**Intermediate (1)**<br>- Replay detection is active, but allow replays from the same computer<br>**Full (2)** <br>- Replay detection is active (a code cannot be used multiple times).
**UseOfUserLanguages**|True|**False**<br>- Use language from the operating system (default .net localzation)<br>**True**<br>- Use language from the browser request at session startup (usefull with new browser versions that overrides default localization : Chrome, Edge Chromium, FireFox)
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
**Free**|**BypassDisabled**<br>**BypassUnRegistered**<br>AllowManageOptions<br> AllowChangePassword<br>AllowEnrollment|**When MFA is disabled**<br>- Access is allowed if user is disabled<br>- Access is allowed if user is not registered<br>- Administators only can activate user account<br>**When MFA is enabled**<br>- User can manage password and options<br>- User can use Wizards for enrollment<br>- User can change his default provider<br>- User can disable MFA
**Open**|**BypassDisabled**<br>**AllowUnRegistered**<br>AllowManageOptions<br> AllowChangePassword<br>AllowEnrollment|**When MFA is disabled**<br>- Access is allowed if user is disabled<br>- Access is allowed if user is not registered,<br>- User is asked to register his account (\*)<br>**When MFA is enabled**<br>- User can manage password and options<br>- User can use Wizards for enrollment<br>- User can change his default provider<br>- User can disable MFA
**Default**|**AllowDisabled**<br>**AllowUnRegistered**<br>AllowManageOptions<br>AllowChangePassword<br>AllowEnrollment|**When MFA is disabled**<br>- Access is allowed if user is disabled<br>- User is asked to activate his account (\*)<br>- Access is allowed if user is not registered<br>- User is asked to register his account (\*)<br>**When MFA is enabled**<br>- User can manage password and options<br>- User can use Wizards for enrollment<br>- User can change his default provider<br>- User can disable MFA
**Mixed**|AllowManageOptions<br>AllowChangePassword<br>AllowEnrollment|**When MFA is disabled**<br>- Access denied if user is disabled<br>- Access is denied if user is not registered<br>- User must  register and activate his account<br>**When MFA is enabled**<br>- User can manage password and options<br>- User can use Wizards for enrollment<br>- User can change his default provider
**Managed**|**BypassDisabled**<br>**AllowUnRegistered**<br>**AllowProvideInformations**<br>AllowChangePassword|**When MFA is disabled**<br>- Access is allowed if user  is disabled<br>- Access is allowed if user is not registered<br>- User is asked to send registration request to administrators<br>- Administators only can activate user account<br>**When MFA is enabled**<br>- User can manage password<br>- User can change his default provider
**Strict**|**AdministrativeMode**<br>**AllowProvideInformations**|**When MFA is disabled**<br>- Access is denied if user is disabled<br>- Access is denied if user is not registered<br>- User must send registration request to administrators<br>- Administators only can activate user account<br>**When MFA is enabled**<br>- User can change his default provider
**Administrative**|**AdministrativeMode**|**When MFA is disabled**<br>- Access is denied is user is disabled<br>- Access is denied if user is not registered<br>- Administators only can activate user account.<br>**When MFA is enabled**<br>- Nothing

*(\*) According to the values of **AdvertisingDays** property*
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
*Changing UI Themes is only available with PowerShell Cmdlet*>