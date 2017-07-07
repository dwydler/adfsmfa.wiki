<div class="wikidoc">
<h1><font style="font-weight:bold">MFA IdentityServer 2.0</font></h1>
<blockquote>
<h2><span tabindex="-1" lang="en" id="result_box"><span><font style="font-weight:bold">New Features Included in version 2.0</font></span></span></h2>
</blockquote>
<ul>
<li>
<h3><font style="font-weight:bold">Security</font></h3>
<ul>
<li>
<p>Removed all sensitive information from pages (Security context and hidden fields).
<span tabindex="-1" lang="en" id="result_box"><span>The TOTP key is never transmitted or inserted into a page.</span></span></p>
</li><li><span tabindex="-1" lang="en"><span><span tabindex="-1" lang="en" id="result_box"><span>Multiple algorithms available for generating the user key</span></span></span></span>
<ul>
<ul>
</ul>
<li>
<p>RNG - a strong number generator (it was the default in versions 1.x)</p>
</li><li>
<p>RSA - The user keys are encrypted with RSA (certificate, verification information is included to be validated when checking the TOTP code)</p>
</li><li>
<p>Custom – Each user RSA key is encrypted with a distinct certificate, and validation is done when checking the TOTP code. this require a new database for storing certs (demo)</p>
</li><li>
<p>Possibility to manage your own keys, an API is provided: <font color="#008000">
ISecretKeyManager</font></p>
</li></ul>
</li></ul>
</li><li>
<h3><font style="font-weight:bold">Deployment</font></h3>
</li></ul>
<blockquote>
<p>Following the various questions regarding the deployment of assemblies in the GAC, we provide an MSI installation file. The deployment of binaries is now fully automated.</p>
<p>The MSI file must be deployed on each ADFS server of your farm (never on proxy servers</p>
</blockquote>
<ul>
</ul>
<ul>
<li>
<h3><font style="font-weight:bold">Configuration</font></h3>
</li></ul>
<blockquote>
<p>All configuration actions can be performed using PowerShell CmdLets (see later)</p>
<p><span tabindex="-1" lang="en" id="result_box"><span>All configuration actions can be performed with an MMC extension (not yet operational in this beta version)</span></span></p>
</blockquote>
<ul>
<li>
<h3><span tabindex="-1" lang="en"><span><font style="font-weight:bold">Administration</font></span></span></h3>
</li></ul>
<blockquote>
<p><span tabindex="-1" lang="en"><span><u>Policies for integrating users with MFA</u></span></span></p>
</blockquote>
<ul>
<ul>
<li><font size="2" face="Consolas"><font size="2" face="Consolas"><font size="3" face="Calibri"><strong>Free
</strong>:<font color="#000000">&nbsp;</font></font></font></font><font color="#000000" size="3">(BypassDisabled, BypassUnRegistered, AllowManageOptions, AllowChangePassword)</font>
<ul>
<li>Access is allowed if MFA account is disabled </li><li>Access is allowed if user is not registered </li><li>User can manage password and options (after successful MFA process)<font size="3"></li></ul>
</li><li><font size="3"><strong>Open </strong><font color="#000000"><strong>: </strong>
(BypassDisabled, AllowUnRegistered, AllowManageOptions, AllowChangePassword)</font></font>
<ul>
<li></font><em>Access is allowed if MFA is disabled </em></li><li><em>Access is allowed if user account is not registered, user is prompted to set his metadata (email, phone, …)
</em></li><li><em>User can manage password and options (after successful MFA process)</em></li></ul>
<font size="3"><font color="#000000"></li><li><font size="3"><font color="#000000"><strong>Default : </strong>(AllowDisabled, AllowUnRegistered, AllowManageOptions, AllowChangePassword) (similar to the default mode of prior versions (1.x)</font></font>
<ul>
<li></font></font><em><font size="3"><font size="3">Access is allowed if MFA is disabled, but user is prompted to set his metadata (email, phone,…)</font></font>
</em></li><li><font size="3"><font size="3"><em>Access is allowed if user account is not registered, but user is prompted to set his metadata (email, phone,…)
</em></font></font></li><li><font size="3"><font size="3"><em>User can manage password and options (after successful MFA process)</em></font></font></li></ul>
</li><li><font size="3"><strong>Managed </strong>: (BypassDisabled, AllowUnRegistered, AllowProvideInformations, AllowChangePassword)</font>
<ul>
<li><em><font size="3"><font size="3">Access is allowed if MFA is disabled</font></font>
</em></li><li><font size="3"><font size="3"><em>Access is allowed if user account is not registered, but user is prompted for sending activation request to administrators by email, metadata validation is made by admins
</em></font></font></li><li><font size="3"><em>User can manage his password (after successful MFA process)</em></font></li></ul>
</li><li><font size="3"><font color="#000000"><strong>Strict</strong> : (AllowProvideInformations)</font></font>
<ul>
<li><font size="3"><font size="3"><em>Access not allowed, if MFA account is not registered or not enabled. the user is prompted for sending activation request to administrators by email</em></font></font></li></ul>
</li><li><font size="3"><font size="3"><font color="#000000"><font size="3"><font color="#000000"><strong>Administrative</strong> (AdministrativeMode)</font></font></font></font></font>
<ul>
<li><font size="3"><em>Access not allowed, if MFA account is not registered or not enabled. the user must contact administrators to gain access.</em></li></ul>
</li></ul>
</ul>
<blockquote></font>
<p><u>Custom templates for emails</u></p>
<p><u>Users management</u></p>
<ol>
<li>Adding, Deleting, Updating, Enabling users (PS, MMC) </li><li>Import Users (PS, MMC) – not available in this beta</li></ol>
<p><u>Configuration management</u></p>
<ol>
<li>Management of all config properties (ADDS, SQL, Mail, Keys, SMS, Common) via PS and MMC, no need to edit xml file.
</li><li>Soft update between server farm (no need to restart instances) </li><li>Upgrade from previous versions of adfsmfa.</li></ol>
<p>&nbsp;</p>
</blockquote>
<h1><font style="font-weight:bold">Installation and Configuration</font></h1>
<ol>
<li><font style="font-weight:bold">Install binaries</font> </li><li><strong>Uninstall binaries</strong> </li><li><strong>Register component</strong>
<ol>
<li><strong>New configuration</strong> </li><li><strong>Upgrade from previous versions (1.x)</strong> </li><li><strong>Add new ADFS server</strong></li></ol>
</li><li><strong>Unregister component</strong>
<ol>
<li><strong>Remove ADFS Server </strong></li><li><strong>Remove configuration</strong> </li><li><strong>Revert to previous version (1.x)</strong></li></ol>
</li><li><strong>Post Configuration steps</strong>
<ol>
<li><strong>Change global configuration properties</strong> </li><li><strong>Choose between ADDS or SQL mode</strong> </li><li><strong>Configure ADDS mode</strong> </li><li><strong>Configure SQL mode</strong> </li><li><strong>Configure SMTP properties</strong> </li><li><strong>Configure SMS provider</strong> </li><li><strong>Configure Security (users Keys management)</strong></li></ol>
</li></ol>
<p><strong></strong>&nbsp;</p>
<h1></h1>
<h1><u>Install Binaries</u></h1>
<ol>
<li>Download <strong>adfsmfa.msi </strong>from codeplex or github </li><li>Log on each adfs server (2012r2 or 2016) as administrator </li><li>Launch installation of the <strong>adfsmfa.msi </strong>file on each server. </li></ol>
<blockquote>
<p><span tabindex="-1" lang="en" id="result_box"><span><em>msi installation does not configure adfsmfa,
</em></span></span></p>
<p><span tabindex="-1" lang="en"><span><em>it is responsible for deploying the components on the system, in the GAC and in Program Files, correctly register services and MMC snapin, create a shortcut on the desktop.</em></span></span></p>
<p><span tabindex="-1" lang="en"><span><em>this step don’t require that you unconfigure adfsmfa. For example when patching or deploying a new version. You can patch each server at time (disabling the node in NLB). in this case no more actions are required,
 the system must be “operational”.</em></span></span></p>
</blockquote>
<p><span tabindex="-1" lang="en"><span></span></span>&nbsp;</p>
<h1><span tabindex="-1" lang="en"><span></span></span></h1>
<h1><span tabindex="-1" lang="en"><span><u>UnInstall Binaries</u></span></span></h1>
<ol>
<span tabindex="-1" lang="en"><span>
<li>Log on each adfs server (2012r2 or 2016) as administrator </li><li>Open Control Panel, uninstall the program.</li></ol>
<blockquote>
<p><em>uninstallation does not unconfigure or disable MFA, so you need to install a new version quickly. If you don’t want to use MFA you must run
<strong>Disable-MFASystem</strong> or <strong>UnRegister-MFASystem</strong> PS Cmdlet before unintalling binaries.</em></p>
<p>&nbsp;</p>
</blockquote>
<h1><u>Register component</u></h1>
<blockquote>
<p><em>Component registration can only be done with a PS Cmdlet <strong>Register-MFASystem</strong>.</em></p>
<p><em>The registration process create component Registration with ADFS Farm, and optionally activate the component as an active MFA provider in your ADFS Farm.
</em></p>
<p>You can also decide to set the security configuration (default RNG or RSA or RSA per user).</p>
</blockquote>
<h2></h2>
<ul>
<li>
<h2>New Configuration</h2>
</li></ul>
<blockquote>
<p><em>This is the configuration you are using, whether it is a first installation or a new ADFS farm.</em></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Register-MFASystem –detailed</strong> to get information.
</li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p>- Create a new default configuration that is using ADDS and RNG 512 bytes for users keys generation.</p>
</blockquote>
<blockquote>
<p><strong>Register-MFASystem –Activate –RestartFarm –Verbose</strong></p>
</blockquote>
<blockquote>
<p>- Create a new default configuration using ADDS and RSA 2048 bytes for users keys generation. duration of certificate is set to 10 years (default is 5)</p>
</blockquote>
<blockquote>
<p><strong>Register-MFASystem –Activate –RestartFarm –KeyFormat RSA –RSACertificatDuration 10 –Verbose
</strong></p>
</blockquote>
<blockquote>
<p>- Create a new default configuration using ADDS and RSA 2048 bytes for users keys generation, one key for each user. duration of certificate is set to 2 years (default is 5)</p>
</blockquote>
<blockquote>
<p><strong>Register-MFASystem –Activate –RestartFarm –KeyFormat CUSTOM –RSACertificatDuration 2 –Verbose
</strong></p>
<p><em>This configuration (CUSTOM) require additional configuration, a custom database for storing al users keys and certificates (see
<strong>New-MFASecretKeysDatabase</strong>)</em></p>
</blockquote>
<ul>
<li>
<h2>Upgrade from previous versions (1.x)</h2>
</li></ul>
<blockquote>
<p><em>This is the configuration you are using, when you want to upgrade from adfsmfa&nbsp; 1.x</em></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Register-MFASystem –detailed</strong> to get information.
</li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Register-MFASystem –Activate –RestartFarm –AllowUpgrade –BackupFilePath “.\myconfig 1.2.xml”</strong></p>
</blockquote>
<blockquote><em>When upgrading,&nbsp; It is not recommended to change KeyFormat, in this case all user keys would become invalid</em></blockquote>
<h2></h2>
<ul>
<li>
<h2>Add new ADFS Server</h2>
</li></ul>
<h2></h2>
<h1></h1>
<ol>
</span></span></ol>
<blockquote>
<ol>
<li>Log on the ADFS server you want to add to your farm for MFA as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Register-MFAComputer –detailed</strong> to get information.
</li><li>Enter your command</li></ol>
<p><strong>Register-MFAComputer</strong></p>
<p>When you add an ADFS Server to your farm, you must execute <strong>Register-MFACompter</strong> to add this computer to the MFA servers list (used by notification system).</p>
<p><u>This operation is also needed if your ADFS farm servers are 2012 R2</u>, for 2016 Register-MFASystem can do the job without need to register the computer with Register-MFAComputer.</p>
</blockquote>
<p>&nbsp;</p>
<h1><u>UnRegister component</u></h1>
<ul>
<li>
<h2>Remove ADFS Server</h2>
</li></ul>
<ol>
<ol>
<li>Log on the ADFS server as administrator to remove from MFA farm&nbsp; </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>UnRegister-MFAComputer –detailed</strong> to get information.
</li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>UnRegister-MFAComputer</strong></p>
</blockquote>
<blockquote>
<p>Removing an ADFS Server from the MFA farm doesn’t remove the server from ADFS farm
<img alt="Sourire" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=adfsmfa&DownloadId=1669406" style="border-top-style:none; border-bottom-style:none; border-right-style:none; border-left-style:none">. Server is removed from MFA servers list.
 So, no notification can occur, and some commands will not operate.</p>
<p>Notifications are used to sync configuration changes without restarting ADFS instances. for example, if you change the password in SMTP configuration, this modification is “live” updated on all servers in the MFA list.</p>
</blockquote>
<ul>
<li>
<h2>Remove configuration</h2>
</li></ul>
<blockquote></blockquote>
<blockquote>
<p><em><strong>UnRegister-MFASystem </strong>completely removes adfsmfa for the ADFS configuration. adfsmfa is removed from ADFS’s MFA providers list and configuration is deleted.</em></p>
<p><em>You can backup your adfsmfa configuration in a file.</em></p>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>UnRegister-MFASystem –detailed</strong> to get information.
</li><li>Enter your command</li></ol>
<p><strong>UnRegister-MFASystem</strong> </p>
<p>or </p>
<p><strong>UnRegister-MFASystem –BackupFilepath .\myconfig.xml –RestartFarm –Verbose
</strong>&nbsp;</p>
</blockquote>
<blockquote></blockquote>
<ul>
<li>
<h2>Revert to prior version</h2>
</li></ul>
<blockquote>
<p>No need to uninstall this beta version, you can run the following as follow : </p>
</blockquote>
<blockquote>
<p><strong>UnRegister-AdfsAuthenticationProvider -Name &quot;MultifactorAuthenticationProvider&quot; -Confirm:$false</strong></p>
<p><strong>$typeName = &quot;Neos.IdentityServer.MultiFactor.AuthenticationProvider, Neos.IdentityServer.MultiFactor, Version=1.2.0.0, Culture=neutral, PublicKeyToken=175aa5ee756d2aa2&quot;</strong></p>
<p><strong>Register-AdfsAuthenticationProvider -TypeName $typeName -Name &quot;MultiFactorAuthenticationProvider&quot; -Verbose -ConfigurationFilePath &quot;.\myconfig 1.2.xml&quot;
</strong></p>
<p><strong>net stop adfssrv</strong></p>
<p><strong>net start adfssrv</strong></p>
</blockquote>
<p>&nbsp;</p>
<h1><font style="font-weight:bold">Post Configuration Steps</font></h1>
<p>&nbsp;</p>
<h1><u>Global Configuration Properties</u></h1>
<blockquote>
<p>As in versions 1.x, it is necessary to modify some basic properties of the MFA configuration. As a general rule, the default values propose optimal operation.<br>
Define the mail from the administrative contact, choose ADDS Mode and SQL Mode, set the security policy remain options to which we can not respond by default.
</p>
<p><span tabindex="-1" lang="en" id="result_box"><span>To view your configuration you must use PowerShell applets or the MMC (not operational now).</span></span></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Get-MFAConfig </strong>to get information. </li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Get-MFA Config</strong></p>
<p>or</p>
<p><strong>$config = Get-MFAConfig</strong></p>
<p><strong>$config</strong></p>
</blockquote>
<table cellspacing="0" cellpadding="2" width="989" border="1">
<tbody>
<tr>
<td valign="top" width="159">
<p align="center"><strong><font color="#000000" style="background-color:#ffffff">Properties</font></strong></p>
</td>
<td valign="top" width="68">
<p align="center"><strong><font style="background-color:#ffffff">Values</font></strong></p>
</td>
<td valign="top" width="760">
<p align="center"><strong><font style="background-color:#ffffff">Comments</font></strong></p>
</td>
</tr>
<tr>
<td valign="top" width="165">
<p align="left"><font style="background-color:#ffffff"><strong>RefreshScan</strong></font></p>
</td>
<td valign="top" width="72">
<p align="center"><font style="background-color:#ffffff">3000</font></p>
</td>
<td valign="top" width="751">
<p align="left"><font style="background-color:#ffffff">When running async operations like sending email or SMS, time between to check for the external call (default 3 seconds)</font></p>
</td>
</tr>
<tr>
<td valign="top" width="170">
<p align="left"><font style="background-color:#ffffff"><strong>DeliveryWindow</strong></font></p>
</td>
<td valign="top" width="76">
<p align="center"><font style="background-color:#ffffff">300</font></p>
</td>
<td valign="top" width="744">
<p align="left"><font style="background-color:#ffffff">An OTP code change every 30 seconds, no network transmission occurs, it’s computed. but for external systems we rely on the transmission of the data like email providers or SMS gateways, the time to distribute
 the access code to the user is not guaranteed. DeliveryWindow is the maximun time allowed for submitting the OTP Code. this value is in seconds 300 (5 minutes)
</font></p>
</td>
</tr>
<tr>
<td valign="top" width="174">
<p align="left"><font style="background-color:#ffffff"><strong>TOTPShadows</strong></font></p>
</td>
<td valign="top" width="79">
<p align="center"><font style="background-color:#ffffff">2</font></p>
</td>
<td valign="top" width="738">
<p align="left"><font style="background-color:#ffffff">An TOTP code change every 30 seconds, so the user have to quickly submit the code to ADFS, for better user experience this property allow to “remember” and accept the current generated code and the x previous.
 in this case the user has 1,30 minute max to enter a generated TOTP.</font></p>
</td>
</tr>
<tr>
<td valign="top" width="178">
<p align="left"><font style="background-color:#ffffff"><strong>MailEnabled</strong></font></p>
</td>
<td valign="top" width="81">
<p align="center"><font style="background-color:#ffffff">true</font></p>
</td>
<td valign="top" width="733">
<p align="left"><font style="background-color:#ffffff">Enable the use of emails for sending access code. default is true.</font></p>
</td>
</tr>
<tr>
<td valign="top" width="181">
<p align="left"><font style="background-color:#ffffff"><strong>SMSEnabled</strong></font></p>
</td>
<td valign="top" width="83">
<p align="center"><font style="background-color:#ffffff">true</font></p>
</td>
<td valign="top" width="729">
<p align="left"><font style="background-color:#ffffff">Enable the use of “ExternalOTPProvider”</font> aka SMS for sending access code. default is true. A sample working with Azure MFA is provided and must be configured according your Azure subscription.
</p>
<p align="left">An API is provided if you want to implement custom Provider to work for example with your Phone provider or manage high security options. see implementing
<font color="#8fb08c">IExternalOTPProvider</font>&nbsp;</p>
</td>
</tr>
<tr>
<td valign="top" width="183">
<p align="left"><font style="background-color:#ffffff"><strong>AppsEnabled</strong></font></p>
</td>
<td valign="top" width="84">
<p align="center"><font style="background-color:#ffffff">true</font></p>
</td>
<td valign="top" width="727">
<p align="left"><font style="background-color:#ffffff">Enable the use of TOTP client applications like Microsoft Authenticator or Google Authentication.</font></p>
<p align="left">TOPT algorithm RFC 6238. this the default mode and it’s true by default.</p>
<p align="left">Remember ! this protocol is considered more secure by security experts, because in first, no data is sent on the wire.</p>
</td>
</tr>
<tr>
<td valign="top" width="185">
<p align="left"><font style="background-color:#ffffff"><strong>Algorithm</strong></font></p>
</td>
<td valign="top" width="85">
<p align="center"><font style="background-color:#ffffff">SHA1</font></p>
</td>
<td valign="top" width="725">
<p align="left"><font style="background-color:#ffffff">Hash used when computing the TOTP code, RFS 6238 allow other HASH functions, but Google never implement it, so SHA1 is the only one HASH function for TOTP codes.
</font></p>
<p align="left">TOTP code is generated with the user secret Key, the utc time, SHA1 hashing and Base 32 encoding</p>
<p align="left"><font style="background-color:#ffffff">SHA1 is compatible with the internet providers applications (MS, Google), but it’s possible to create a new client app with custom security
</font></p>
</td>
</tr>
<tr>
<td valign="top" width="186">
<p align="left"><font style="background-color:#ffffff"><strong>Issuer</strong></font></p>
</td>
<td valign="top" width="86">
<p align="center"><font color="#0000ff" style="background-color:#ffffff"><strong>specific</strong></font></p>
</td>
<td valign="top" width="723">
<p align="left"><font style="background-color:#ffffff">String representing your company (eg : contoso), you must change it. this property is used in email and SMS for example.</font></p>
<p align="left">default value is : MFA</p>
</td>
</tr>
<tr>
<td valign="top" width="187">
<p align="left"><font style="background-color:#ffffff"><strong>UseActiveDirectory</strong></font></p>
</td>
<td valign="top" width="86">
<p align="center"><font color="#0000ff" style="background-color:#ffffff"><strong>true</strong></font></p>
</td>
<td valign="top" width="723">
<p align="left">This property allows you to set the operating mode for storing user credentials. The default is to use Active Directory (requires an AD 2012 schema, and uses the msDS-cloudExtensionAttribute10 attributes to msDS-cloudExtensionAttribute18), or
 to store this information on SQLServer in a specific database (see New-MFADatabase ). See later “Choose between ADDS or SQL mode”</p>
</td>
</tr>
<tr>
<td valign="top" width="188">
<p align="left"><font style="background-color:#ffffff"><strong>CustomUpdatePassword</strong></font></p>
</td>
<td valign="top" width="86">
<p align="center"><font style="background-color:#ffffff">true</font></p>
</td>
<td valign="top" width="722">
<p align="left"><font style="background-color:#ffffff">Use of our custom “Change password form”, after identification when managing user properties. if No, use of standard ADFS form if your ADFS administrators have enabled required endpoint : /adfs/portal/updatepassword/</font></p>
</td>
</tr>
<tr>
<td valign="top" width="189">
<p align="left"><strong>DefaultCountryCode</strong></p>
</td>
<td valign="top" width="86">
<p align="center"><font color="#0000ff" style="background-color:#ffffff"><strong>FR</strong></font></p>
</td>
<td valign="top" width="721">
<p align="left"><font style="background-color:#ffffff">Default country code, used with phone numbers when trying to validate. US, ES and more</font></p>
</td>
</tr>
<tr>
<td valign="top" width="190">
<p align="left"><strong>AdminContact</strong></p>
</td>
<td valign="top" width="86">
<p align="center"><font color="#0000ff" style="background-color:#ffffff"><strong>valid email</strong></font></p>
</td>
<td valign="top" width="720">
<p align="left"><font style="background-color:#ffffff">A valid email used by users to send request to your administrators</font></p>
</td>
</tr>
<tr>
<td valign="top" width="190">
<p align="left"><strong>UserFeatures<font style="background-color:#ffffff"></font></strong></p>
</td>
<td valign="top" width="86"><font style="background-color:#ffffff"></font></td>
<td valign="top" width="720">
<p align="left"><font style="background-color:#ffffff">Used to configure how users can register or enable their MFA account, and if users can manage their options alone. Values must be mixed with a binary OR.</font></p>
<p align="left">It’s more simple to use <strong>Set-MFAPolicyTemplate</strong> and use predefined models</p>
</td>
</tr>
<tr>
<td valign="top" width="190">
<p align="left"><font style="background-color:#ffffff"><strong>AdvertisingDays</strong></font></p>
</td>
<td valign="top" width="86">
<p align="center"><font style="background-color:#ffffff">1-31</font></p>
</td>
<td valign="top" width="720">
<p align="left"><font style="background-color:#ffffff">When users are prompted to register their account for MFA.</font></p>
<p align="left">Specifies the range of days during which a callback is imposed</p>
</td>
</tr>
</tbody>
</table>
<blockquote>
<p>to change configuration values you must use <strong>Set-MFAConfig</strong> Cmdlet</p>
<p><strong>$config = Get-MFAConfig</strong></p>
<p><strong>$Config.UseActiveDirectory = $false</strong></p>
<p><strong>Set-MFAConfig $config</strong></p>
</blockquote>
<h2><font style="font-weight:bold"></font>&nbsp;</h2>
<h1><u>Choosing between ADDS or SQL Mode</u></h1>
<blockquote>
<p>During the initial configuration of the component, there is a very important configuration parameter to take into account:
<strong>UseActiveDirectory</strong>.<br>
You can decide whether to store users' MFA metadata in ADDS attributes or to use SQLServer as a repository.<br>
Below are a few items that can help you choose.<br>
The default is to use ADDS as repository</p>
</blockquote>
<table cellspacing="0" cellpadding="2" width="1000" border="1">
<tbody>
<tr>
<td valign="top" width="191">&nbsp;</td>
<td valign="top" width="78">
<p align="center">ADDS</p>
</td>
<td valign="top" width="309">
<p align="center">ADDS Comments</p>
</td>
<td valign="top" width="86">
<p align="center">SQL</p>
</td>
<td valign="top" width="334">
<p align="center">SQL Comments</p>
</td>
</tr>
<tr>
<td valign="top" width="191">
<p align="left">Single ADFS Server</p>
</td>
<td valign="top" width="78">
<p align="center">Yes</p>
</td>
<td valign="top" width="309">
<p align="left"><strong>Pro </strong></p>
<p align="left">Most simple configuration.</p>
<p align="left">No need of external platform. </p>
<p align="left">Data is replicated against All DCs</p>
<p align="left">Can work with any ADDS Schema version</p>
<p align="left"><strong>Cons</strong></p>
<p align="left">Data replication can take some time</p>
<p align="left">Not a good practice to write on AD <img alt="Sourire" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=adfsmfa&DownloadId=1669406" style="border-top-style:none; border-bottom-style:none; border-right-style:none; border-left-style:none"></p>
<p align="left">Default config require ADDS Schema 2012 version</p>
</td>
<td valign="top" width="86">
<p align="center">Maybe</p>
</td>
<td valign="top" width="334">
<p align="left"><strong>Pro</strong></p>
<p align="left">Easy to share data with other applications</p>
<p align="left">No replication of data needed</p>
<p align="left">Must be used with “AdfsLocalClaimsProviderTrust” and “AdfsLdapServerConnection” ADFS 2016</p>
<p align="left">Can use Windows Internal Database if only ONE ADFS server</p>
<p align="left"><strong>Cons</strong></p>
<p align="left">Need of additional platform (SQL-Server).</p>
<p align="left">No replication of data, need backup strategy.</p>
<p align="left">Management is let to DBAs, not to security admins.</p>
</td>
</tr>
<tr>
<td valign="top" width="191">
<p align="left">Multiple ADFS Servers</p>
</td>
<td valign="top" width="78">
<p align="center">Yes</p>
</td>
<td valign="top" width="309">
<p align="left"><strong>Pro </strong></p>
<p align="left">Simple configuration.</p>
<p align="left">No need of external platform. </p>
<p align="left">Data is replicated against All DCs</p>
<p align="left">Can work with any ADDS Schema version</p>
<p align="left"><strong>Cons</strong></p>
<p align="left">Data replication can take some time</p>
<p align="left">Not a good practice to write on AD</p>
<p align="left">Default config require ADDS Schema 2012 version</p>
</td>
<td valign="top" width="86">
<p align="center">Yes</p>
</td>
<td valign="top" width="334">
<p align="left"><strong>Pro</strong></p>
<p align="left">Easy to share data with other applications</p>
<p align="left">No replication of data needed</p>
<p align="left">Must be used with “AdfsLocalClaimsProviderTrust” and “AdfsLdapServerConnection” ADFS 2016</p>
<p align="left"><strong>Cons</strong></p>
<p align="left">Need of additional platform (SQL-Server).</p>
<p align="left">No replication of data, need backup strategy.</p>
<p align="left">Management is let to DBAs, not to security admins.</p>
<p align="left">Depending of your network configuration (DMZ or other) access to SQL instance must be granted and secured.</p>
</td>
</tr>
<tr>
<td valign="top" width="191">
<p align="left">I want to use RSA security options</p>
</td>
<td valign="top" width="78">
<p align="center">Yes</p>
</td>
<td valign="top" width="309">
<p align="left">it’s a feature</p>
</td>
<td valign="top" width="86">
<p align="center">Yes</p>
</td>
<td valign="top" width="334">
<p align="left">It’s a feature</p>
</td>
</tr>
<tr>
<td valign="top" width="191">
<p align="left">I want to use CUSTOM RSA security options</p>
</td>
<td valign="top" width="78">
<p align="center">Yes</p>
</td>
<td valign="top" width="309">
<p align="left"><strong>Pro</strong></p>
<p align="left">it’s a feature</p>
<p align="left"><strong>Cons</strong></p>
<p align="left">Require additional configuration (New-MFASecretKeysDatabase)</p>
<p align="left">Require a SQLServer Server for storage</p>
</td>
<td valign="top" width="86">
<p align="center">Yes</p>
</td>
<td valign="top" width="334">
<p align="left"><strong>Pro</strong></p>
<p align="left">it’s a feature</p>
<p align="left"><strong>Cons</strong></p>
<p align="left">Require additional configuration (New-MFASecretKeysDatabase)</p>
<p align="left">Require a SQLServer Server for storage</p>
</td>
</tr>
<tr>
<td valign="top" width="191">can I use <strong>AdfsLocalClaimsProviderTrust</strong> to authenticate users stored in LDAP server and use MFA</td>
<td valign="top" width="78">
<p align="center">No</p>
</td>
<td valign="top" width="309">
<p align="left">ADFS requirements by design.</p>
<p align="left">We cannot store users metadata in external LDAP server.</p>
</td>
<td valign="top" width="86">
<p align="center">Yes</p>
</td>
<td valign="top" width="334">
<p align="left">LDAP users can be registered with MFA when using SQL Mode</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h1><u>Configure ADDS mode</u></h1>
<blockquote>
<p>If you have choose to use ADDS, you must verify or modify your ADDS config. </p>
</blockquote>
<blockquote>
<p><span tabindex="-1" lang="en" id="result_box"><span>To view your configuration you must use PowerShell applets or the MMC (not operational now).</span></span></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Get-MFAConfigADDS </strong>to get information. </li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Get-MFAConfigADDS</strong></p>
<p>or</p>
<p><strong>$config = Get-MFAConfigADDS</strong></p>
<p><strong>$config</strong></p>
</blockquote>
<table cellspacing="0" cellpadding="2" width="999" border="1">
<tbody>
<tr>
<td valign="top" width="254">
<p align="center"><strong>Properties</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>Values</strong></p>
</td>
<td valign="top" width="475">
<p align="center"><strong>Comments</strong></p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>Account</strong></p>
</td>
<td valign="top" width="270">
<p align="center">empty (optional)</p>
</td>
<td valign="top" width="475">
<p align="left">All request to ADDS are made under ADFS Service Account. If you have authentication problems, you can specific the account you want to use to access ADDS forest. domain\account is the required format or managed account domain\account$&nbsp;
</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>Password</strong></p>
</td>
<td valign="top" width="270">
<p align="center">Empty (optional)</p>
</td>
<td valign="top" width="475">
<p align="left">Password used with custom account</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>DomainAddress</strong></p>
</td>
<td valign="top" width="270">
<p align="center">Empty (optional)</p>
</td>
<td valign="top" width="475">
<p align="left">domain address in LDAP format : mydomain.com</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>KeyAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute10</strong></p>
</td>
<td valign="top" width="475">
<p align="left">Attribute used to store the user key (RNG, RSA)</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>MailAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute11</strong></p>
</td>
<td valign="top" width="475">
<p align="left">Attribute used to store personal email address </p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>PhoneAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute12</strong></p>
</td>
<td valign="top" width="475">
<p align="left">Attribute used to store mobile phone number</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>MethodAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute13</strong></p>
</td>
<td valign="top" width="475">
<p align="left">Attribute used to store user’s preferred method for MFA (Code, Mail, SMS, Choose)</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>NotifCreateDateAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute14</strong></p>
</td>
<td valign="top" width="475">
<p align="left">DateTime when OTP is requested </p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>NotifValidityAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute15</strong></p>
</td>
<td valign="top" width="475">
<p align="left">DateTime for OTP validity</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>NotifCheckDateAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute16</strong></p>
</td>
<td valign="top" width="475">
<p align="left">DateTime of OTP validation</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>TOTPAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute17</strong></p>
</td>
<td valign="top" width="475">
<p align="left">OTP code value</p>
</td>
</tr>
<tr>
<td valign="top" width="254">
<p align="left"><strong>TOTPEnabledAttribute</strong></p>
</td>
<td valign="top" width="270">
<p align="center"><strong>msDS-cloudExtensionAttribute18</strong></p>
</td>
<td valign="top" width="475">
<p align="left">Boolean, specify if the user account for MFA is enabled. Access would be allowed depending of the Policy Template you choose.</p>
</td>
</tr>
</tbody>
</table>
<blockquote>
<p>to change configuration values you must use <strong>Set-MFAConfigADDS</strong> Cmdlet</p>
</blockquote>
<blockquote>
<p><strong>$config = Get-MFAConfigADDS</strong></p>
<p><strong>$Config.</strong><strong>MailAttribute = “emailaddress”</strong></p>
<p><strong>Set-MFAConfigADDS $config</strong></p>
<p><strong></strong>&nbsp;</p>
</blockquote>
<h1><u>Configure SQL Mode</u></h1>
<blockquote>
<p>If you have choose to use SQL mode, you must verify or modify your SQL config.
</p>
</blockquote>
<blockquote>
<p><span tabindex="-1" lang="en" id="result_box"><span>To view your configuration you must use PowerShell applets or the MMC (not operational now).</span></span></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Get-MFAConfigSQL </strong>to get information. </li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Get-MFAConfigSQL</strong></p>
<p>or</p>
<p><strong>$config = Get-MFAConfigSQL</strong></p>
<p><strong>$config</strong></p>
</blockquote>
<blockquote>
<p>to initialize an MFA Database you have to run <strong>New-MFADatabase </strong>
Cmdlet applet or the MMC snapin.</p>
<p>The account under witch you run <strong>New-MFADatabase</strong> Cmdlet must have the SQLServer
<strong>dbcreator</strong> role.</p>
</blockquote>
<blockquote>
<p><u>Using<strong>&nbsp;</strong>an SQL account for connecting to the MFA Database</u></p>
<p><strong>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase -UserName sqlaccount -Password pass</strong></p>
</blockquote>
<blockquote>
<p><u>Using a domain account for connection to the MFA Database</u><br>
<strong>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase -UserName Domain\ADFSaccount</strong></p>
<p><u>Using ADFS managed account for connecting to the new MFA Database</u><br>
<strong>New-MFADatabase -ServerName SQLServer\Instance -DatabaseName MFADatabase -UserName Domain\ADFSManagedAccount$</strong></p>
<p>The <strong>ConnectionString</strong> property is set after executing this command.</p>
<p>Grant of SQL rights are made for the specified account.</p>
<p>&nbsp;</p>
<p>To change manually the ConnectionString</p>
<p><strong>$config = Get-MFAConfigSQL</strong></p>
<p><strong>$config.ConnectionString = “Persist Security Info=False;Integrated Security=SSPI;Initial Catalog=MFADatabase;Data Source=sqlserver\instance”&nbsp;
</strong>// Using ADFS Service Account Identity</p>
<p><strong>Set-MFAConfigSQL $config</strong></p>
<p><strong></strong>&nbsp;</p>
</blockquote>
<h1><u>Configure SMTP properties </u></h1>
<blockquote>
<p>You must configure all the properties related for sending emails</p>
</blockquote>
<blockquote>
<p><span tabindex="-1" lang="en" id="result_box"><span>To view your configuration you must use PowerShell applets or the MMC (not operational now).</span></span></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Get-MFAConfigMails </strong>to get information. </li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Get-MFAConfigMails</strong></p>
<p>or</p>
<p><strong>$config = Get-MFAConfigMails</strong></p>
<p><strong>$config</strong></p>
</blockquote>
<table cellspacing="0" cellpadding="2" width="999" border="1">
<tbody>
<tr>
<td valign="top" width="243">
<p align="center"><strong>Properties</strong></p>
</td>
<td valign="top" width="266">
<p align="center"><strong>Values</strong></p>
</td>
<td valign="top" width="490">
<p align="center"><strong>Comments</strong></p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>UserName</strong></p>
</td>
<td valign="top" width="266">
<p align="center">&nbsp;</p>
</td>
<td valign="top" width="490">
<p align="left">Valid UserName to connect to your SMTP platform</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>Password</strong></p>
</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">
<p align="left">Valid Password to connect to your SMTP platform</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>From</strong></p>
</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">
<p align="left">Valid sender email present in your SMTP platform</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>Host</strong></p>
</td>
<td valign="top" width="266">
<p align="center">smtp.office365.com (sample)</p>
</td>
<td valign="top" width="490">
<p align="left">Valid HostName to connect to your SMTP platform</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>Port</strong></p>
</td>
<td valign="top" width="266">
<p align="center">587</p>
</td>
<td valign="top" width="490">
<p align="left">Valid port to connect to your SMTP platform</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>UseSSL</strong></p>
</td>
<td valign="top" width="266">
<p align="center">true</p>
</td>
<td valign="top" width="490">
<p align="left">&nbsp;</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>Company</strong></p>
</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">
<p align="left">the name of your organization (used in emails sent by MFA)</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>MailOTP</strong></p>
</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">
<p align="left">If you want to use your own e-mail templates for sending TOTP codes by mails</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>MailInscription</strong></p>
</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">
<p align="left">If you want to use your own e-mail templates for sending inscription requests by mails</p>
</td>
</tr>
<tr>
<td valign="top" width="243">
<p align="left"><strong>MailSecureKey</strong></p>
</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">
<p align="left">If you want to use your own e-mail templates for sending users keys by mails</p>
</td>
</tr>
<tr>
<td valign="top" width="243">&nbsp;</td>
<td valign="top" width="266">&nbsp;</td>
<td valign="top" width="490">For mail templates you must provide 3 properties<br>
- LCID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; for localization<br>
- FileName&nbsp;&nbsp;&nbsp; path to html file<br>
- Enabled&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Is the template active<br>
<br>
Your html files must contains placeholders <br>
- {0} Company<br>
- {1} User Name<br>
- {2} Mail address<br>
- {3} Phone number<br>
- {4} Preferred MFA method (code, mail sms) </td>
</tr>
</tbody>
</table>
<blockquote>
<p>to change configuration values you must use <strong>Set-MFAConfigMails</strong> Cmdlet</p>
</blockquote>
<blockquote>
<p><strong>$config = Get-MFAConfigMails</strong></p>
<p><strong>$Config.Password</strong><strong> = “mypass”</strong></p>
<p><strong>Set-MFAConfigMails $config</strong></p>
</blockquote>
<p>&nbsp;</p>
<h1><u>Configure SMS provider </u></h1>
<p>&nbsp;</p>
<blockquote>
<p><strong><font size="5">Implementing an External OTP Provider </font></strong></p>
<p>Why use this API?<br>
- You need to get an access code for single use from an external source, an SMS provider, RSA appliance, Azure, Google or just a pin code stored in your information system.<br>
In this case ADFS take the provided code to validate the two-factor authentication.<br>
At this point, I remind you the original objectives of this project: </p>
<ul>
<li>
<p>Provide you a basis for implementing your own solution.</p>
</li><li>
<p>To compensate for the different demands of customers not wishing to rely on a third party service, concerned with issues of confidentiality or security.</p>
</li></ul>
<p>I remind you that there are a large number of solutions provided by third-party publishers and validated by Microsoft (Gemalto, EMC, Login People, Azure MFA (PhoneFactors), and many others)
</p>
<p><a href="https://technet.microsoft.com/en-us/library/dn758113(v=WS.11).aspx">https://TechNet.Microsoft.com/en-us/library/dn758113(v=WS.11).aspx</a>
</p>
<p>How to code your own solution? </p>
<ul>
<li>You must create a new project with Visual Studio (2012, 2013, 2015) of type assembly .net (Framework 4.6.2 and up)
</li><li>Reference <a href="https://ssl.microsofttranslator.com/bv.aspx?from=&to=en&a=Neos.IdentityServer.MultiFactor.Common.dll">
Neos.IdentityServer.MultiFactor.Common.dll</a> and implement the interface &quot;<strong>IExternalOTPProvider</strong>&quot;
</li></ul>
<p>There is only one method to encode with the provided parameters you must return a valid code or even zero to indicate an error.
</p>
<ul>
<li>int GetUserCodeWithExternalSystem (string upn, string phonenumber, string email, ExternalOTPProvider externalsys, CultureInfo culture);
</li><li>Parameters
<ul>
<li>upn : user id; </li><li>phonenumber : Phone number for the user if provided. </li><li>email : email address for the user if provided </li><li>Culture : a CultureInfo object, can be used for Globalization scenarios. </li><li>ExternalOTPProvider : a wrapper class (<a href="https://ssl.microsofttranslator.com/bv.aspx?from=&to=en&a=Neos.IdentityServer.MultiFactor.Common.dll">Neos.IdentityServer.MultiFactor.Common.dll</a>) used to deserialize metadata stored in configuration file
 used by ADFS
<ul>
<li>Company : string describing your company </li><li>DefaultCountryCode : default country code for sms calls, if not provided in the user’s phone number
</li><li>Sha1Salt : your salt for hashing the message. </li><li>FullQualifiedImplementation :&nbsp; Full description for your assembly and class (implementing IExternalOTPProvider), this type will be dynamically loaded and executed at runtime
</li><li>Parameters : Your custom parameters, are stored in CDATA in configuration file. it’s up to you to parse, decrypt, deserialize this value.
</li></ul>
</li></ul>
</li></ul>
</blockquote>
<blockquote>
<p><font color="#0000ff"><font color="#000000" size="5"><strong>Configuring the Azure MFA demo
</strong></font></font></p>
<p>To use this demo, you must configure authentication multi-factor on your subscription Azure or Office 365 (AAD). Note, that this feature is subject to a payment either by user ($ 1.49 per month) or the number of queries (10 requests $ 1.49)</p>
<p>You must be administrator Global to set up MFA Azure. If you have a valid MSDN account, you can activate your subscription.</p>
<div><span id="ouHighlight__0_3TO0_2">You</span><span id="noHighlight_0.15641831697873432">
</span><span id="ouHighlight__5_10TO4_6">can</span><span id="noHighlight_0.2803847533766795">
</span><span id="ouHighlight__12_15TO8_9">of</span><span id="noHighlight_0.06329899341465583">
</span><span id="ouHighlight__17_23TO11_16">course</span><span id="noHighlight_0.2605802946210285">
</span><span id="ouHighlight__25_32TO18_20">use</span><span id="noHighlight_0.6547390736063974">
</span><span id="ouHighlight__34_35TO22_24">the</span><span id="noHighlight_0.6549082099095922">
</span><span id="ouHighlight__37_44TO26_33">solution</span><span id="noHighlight_0.7880619204076346"> provided</span><span id="noHighlight_0.009869430397831002">
</span><span id="ouHighlight__57_59TO45_46">by</span><span id="noHighlight_0.6700467561190707">
</span><span id="ouHighlight__61_69TO48_56">Microsoft</span><span id="noHighlight_0.8669000705877305">,</span><span id="noHighlight_0.6922446420867543">
</span><span id="ouHighlight__72_75TO59_60">in</span><span id="noHighlight_0.03390647467568042">
</span><span id="ouHighlight__77_78TO62_65">this</span><span id="noHighlight_0.27298200130096045">
</span><span id="ouHighlight__80_82TO67_70">case</span><span id="noHighlight_0.6476770069648111"> there is
</span><span id="ouHighlight__84_86TO81_82">no</span><span id="noHighlight_0.10484125104764524">
</span><span id="ouHighlight__88_93TO84_87">need</span><span id="noHighlight_0.30157269536396835">
</span><span id="ouHighlight__95_96TO89_90">of</span><span id="noHighlight_0.5886904848415967">
</span><span id="ouHighlight__98_102TO92_94">our</span><span id="noHighlight_0.2951134345158802">
</span><span id="ouHighlight__104_112TO96_104">component</span><span id="noHighlight_0.8386245852977856">.</span></div>
<div><span id="ouHighlight__0_103TO0_103"><a href="https://azure.microsoft.com/es-EN/documentation/articles/multi-factor-authentication-get-started-Server/" rel="nofollow" target="_blank"><font color="#0066cc">https://azure.Microsoft.com/es-EN/documentation/articles/multi-factor-authentication-get-started-Server/</font></a></span></div>
<div>&nbsp;</div>
<div>
<div><span id="ouHighlight__0_1TO0_2">The</span><span id="noHighlight_0.5550080342314835">
</span><span id="ouHighlight__3_6TO4_7">demo</span><span id="noHighlight_0.795828628426521">
</span><span id="ouHighlight__8_14TO9_16">provided</span><span id="noHighlight_0.881137275310184">
</span><span id="ouHighlight__16_22TO18_21">uses</span><span id="noHighlight_0.3023952653820941">
</span><span id="ouHighlight__34_36TO23_25">the</span><span id="noHighlight_0.447817196638711">
</span><span id="ouHighlight__38_42TO27_29">MFA</span><span id="noHighlight_0.823809553403458">
</span><span id="ouHighlight__43_43TO31_35">Azure</span><span id="noHighlight_0.12645024113653785">
</span><span id="ouHighlight__27_29TO37_39">SDK</span><span id="noHighlight_0.6599403210299795">.
</span><span id="ouHighlight__45_48TO42_44">You</span><span id="noHighlight_0.9041766662050861">
</span><span id="ouHighlight__50_54TO46_49">must</span><span id="noHighlight_0.40719250525297895">
</span><span id="ouHighlight__56_61TO51_56">follow</span><span id="noHighlight_0.5357766255410878">
</span><span id="ouHighlight__63_65TO58_60">the</span><span id="noHighlight_0.9945173735846944">
</span><span id="ouHighlight__67_78TO62_73">explanations</span><span id="noHighlight_0.7745726577671308">
</span><span id="ouHighlight__80_88TO75_79">given</span><span id="noHighlight_0.7239965130974613">
</span><span id="ouHighlight__90_93TO81_82">in</span><span id="noHighlight_0.5111987129491158">
</span><span id="ouHighlight__95_96TO84_86">the</span><span id="noHighlight_0.2445381808181023">
</span><span id="ouHighlight__103_109TO88_96">following</span><span id="noHighlight_0.8755003497588268">
</span><span id="ouHighlight__98_101TO98_101">link</span><span id="noHighlight_0.23914177797054353">:</span><span id="noHighlight_0.7163472039225507">
</span><span id="ouHighlight__113_201TO104_192"><a href="https://azure.microsoft.com/en-us/documentation/articles/multi-factor-authentication-sdk/" rel="nofollow" target="_blank"><font color="#0066cc">https://azure.microsoft.com/en-us/documentation/articles/multi-factor-authentication-sdk/</font></a></span></div>
<div>&nbsp;</div>
</div>
<p>Once Azure configured, as well as the recovery of the SDK (asp.net).</p>
<p>Take your client certificate from SDK (aka: &quot;c:\\cert_key.p12&quot;) and install it in the machine certificate store with the password in the provided source pf_auth.cs (CERT_PASSWORD)</p>
<p>In this file, please retrieve the values of the following constants:</p>
<p>private const string LICENSE_KEY = &quot;Your license key&quot;;</p>
<p>private const string GROUP_KEY = &quot;Your group key&quot;;</p>
<p>private const string CERT_PASSWORD = &quot;client certificate password&quot;;</p>
</blockquote>
<blockquote>
<p><span id="noHighlight_0.056318494923770945">You will notice that the example does not use the certificate that is stored on disk as in the SDK, it's not very secure...
</span></p>
<div>so you need to retrieve the thumbprint of the certificate when this one will be deployed correctly in the Machine certificate store.</div>
<p><font color="#000000">You’re Done !</font></p>
</blockquote>
<blockquote>
<p><span tabindex="-1" lang="en" id="result_box"><span>To view your configuration you must use PowerShell applets or the MMC (not operational now).</span></span></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Get-MFAExternalOTPProvider </strong>to get information.
</li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Get-MFAExternalOTPProvider</strong></p>
<p>or</p>
<p><strong>$config = </strong><strong>Get-MFAExternalOTPProvider</strong></p>
<p><strong>$config</strong></p>
</blockquote>
<table cellspacing="0" cellpadding="2" width="999" border="1">
<tbody>
<tr>
<td valign="top" width="333">
<p align="center">Properties</p>
</td>
<td valign="top" width="144">
<p align="center">Values</p>
</td>
<td valign="top" width="522">
<p align="center">Comments</p>
</td>
</tr>
<tr>
<td valign="top" width="333">
<p align="left"><strong>Company</strong></p>
</td>
<td valign="top" width="144">&nbsp;</td>
<td valign="top" width="522">
<p align="left">Your company name</p>
</td>
</tr>
<tr>
<td valign="top" width="333">
<p align="left"><strong>Sha1Salt</strong></p>
</td>
<td valign="top" width="144">
<p align="center">0x123456789</p>
</td>
<td valign="top" width="522">
<p align="left">Any salt value</p>
</td>
</tr>
<tr>
<td valign="top" width="333">
<p align="left"><strong>FullQualifiedImplementation</strong></p>
</td>
<td valign="top" width="144">
<p align="center">Auto generated</p>
</td>
<td valign="top" width="522">
<p>Neos.IdentityServer.Multifactor.SMS.SMSCall, Neos.IdentityServer.Multifactor.SMS.Azure,<br>
Version=2.0.0.0, Culture=neutral, PublicKeyToken=175aa5ee756d2aa2</p>
</td>
</tr>
<tr>
<td valign="top" width="333">
<p align="left"><strong>IsTwoWay</strong></p>
</td>
<td valign="top" width="144">
<p align="center">true/false</p>
</td>
<td valign="top" width="522">
<p align="left">Indicates whether the answer code is to be returned by phone or whether the user must enter this code in the ADFS page
</p>
</td>
</tr>
<tr>
<td valign="top" width="333">
<p align="left"><strong>Timeout</strong></p>
</td>
<td valign="top" width="144">
<p align="center">300</p>
</td>
<td valign="top" width="522">
<p align="left">In seconds, max call duration to external provider </p>
</td>
</tr>
<tr>
<td valign="top" width="333">
<p align="left"><strong>Parameters</strong></p>
</td>
<td valign="top" width="144">&nbsp;</td>
<td valign="top" width="522">
<p align="left">Your parameters stored as cdata section</p>
<p align="left">you must use <strong>Parameter.Data = “Your values”</strong></p>
<p align="left"><span tabindex="-1" lang="en" id="result_box"><span>For the Azure example, the format is the following</span></span></p>
<p align="left"><span tabindex="-1" lang="en"><span>LICENSE_KEY = yourlicencekey, GROUP_KEY = yourgroupkey, CERT_THUMBPRINT =<br>
your certificate thumbprint</span></span></p>
</td>
</tr>
</tbody>
</table>
<p><font size="6" style="font-weight:bold"></font></p>
<blockquote>
<p>to change configuration values you must use <strong>Set-</strong><strong>MFAExternalOTPProvider
</strong>Cmdlet</p>
</blockquote>
<blockquote>
<p><strong>$sms = </strong><strong>Get-MFAExternalOTPProvider</strong></p>
<p><strong>$sms.Parameters.Data</strong><strong> = &quot;LICENSE_KEY = V2J41MNLAAAAA, GROUP_KEY = 320034002743b0063600e21500ed154f, CERT_THUMBPRINT = FFFFFFFFFF51AD10D5FAAAAE8A22BBBBBBD241AC&quot;</strong></p>
<p><strong>Set-</strong><strong>MFAExternalOTPProvider</strong> <strong>$sms</strong></p>
<p><strong></strong>&nbsp;</p>
</blockquote>
<h1><u>Configure Security (users Keys management)</u></h1>
<blockquote>
<p>With the 2.0 version we supports 3 Kind of Keys that are used to generated TOTP code and QRCode (RNG, RSA, CUSTOM).</p>
<p>The default value is RNG like in versions 1.x for compatibility.</p>
<blockquote>
<p><span tabindex="-1" lang="en" id="result_box"><span>To view your configuration you must use PowerShell applets or the MMC (not operational now).</span></span></p>
</blockquote>
<ol>
<ol>
<li>Log on the Primary ADFS server of your farm as administrator </li><li>Launch a new PowerShell session as administrator </li><li>type get-help <strong>Get-</strong><strong>MFAConfigKeys</strong><strong> </strong>
to get information. </li><li>Enter your command</li></ol>
</ol>
<blockquote>
<p><strong>Get-MFAConfigKeys</strong></p>
<p>or</p>
<p><strong>$config = </strong><strong>Get-MFAConfigKeys</strong></p>
<p><strong>$config</strong></p>
</blockquote>
</blockquote>
<table cellspacing="0" cellpadding="2" width="999" border="1">
<tbody>
<tr>
<td valign="top" width="342">
<p align="center"><strong>Properties</strong></p>
</td>
<td valign="top" width="143">
<p align="center"><strong>Values</strong></p>
</td>
<td valign="top" width="514">
<p align="center"><strong>Comments</strong></p>
</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>KeyGenerator</strong></p>
</td>
<td valign="top" width="143">
<p align="center"><strong>ClientSecret512</strong></p>
</td>
<td valign="top" width="514">
<p align="left"><strong>RNG</strong> : number length in bytes</p>
<p align="left">- Guid</p>
<p align="left">- ClientSecret128 (128 bytes)</p>
<p align="left">- ClientSecret256 (256 bytes)</p>
<p align="left">-ClientSecret384 (384 bytes)</p>
<p align="left">- ClientSecret512 (512 bytes)&nbsp; - default</p>
</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>KeySize</strong></p>
</td>
<td valign="top" width="143">
<p align="center"><strong>KeySize1024</strong></p>
</td>
<td valign="top" width="514">
<p align="left"><strong>ALL : </strong>max key length to generate TOTP code</p>
<p align="left">Even, if the user key is 2048 bytes length. it will be truncated for better rendering of QRCode. 2048 or 4096 generates a huge QRCode that phone apps can’t capture
<img alt="Sourire" src="http://download-codeplex.sec.s-msft.com/Download?ProjectName=adfsmfa&DownloadId=1669406" style="border-top-style:none; border-bottom-style:none; border-right-style:none; border-left-style:none"></p>
<p align="left">- KeySize512 (512 bytes)</p>
<p align="left">- KeySize1024 (1024 bytes)</p>
<p align="left">- KeySize2048 (2048 bytes)</p>
</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>KeyFormat</strong></p>
</td>
<td valign="top" width="143">
<p align="center"><strong>RNG</strong></p>
</td>
<td valign="top" width="514"><strong>RNG : is a strong Random Number Generator<br>
<br>
RSA&nbsp; : is one certificate RSA encryption with user identity and verification (SHA256)<br>
<br>
CUSTOM : One certificate per user, RSA encryption with user identity and verification (SHA256).
</strong>must create a separate database for storing users keys</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>CertificateThumbprint</strong></p>
</td>
<td valign="top" width="143">
<p align="center">cert thumbprint</p>
</td>
<td valign="top" width="514">
<p align="left"><strong>RSA</strong> only</p>
</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>CertificateValidity</strong></p>
</td>
<td valign="top" width="143">
<p align="center"><strong>5</strong></p>
</td>
<td valign="top" width="514">
<p align="left"><strong>RSA</strong> and <strong>CUSTOM</strong></p>
<p align="left">Duration of certificates (in years)</p>
</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>ExternalKeyManager</strong></p>
</td>
<td valign="top" width="143">&nbsp;</td>
<td valign="top" width="514">
<p align="left"><strong>CUSTOM</strong> only</p>
</td>
</tr>
<tr>
<td valign="top" width="342">
<p align="left"><strong>(ExternalKeyManager).</strong><strong>FullQualifiedImplementation</strong></p>
</td>
<td valign="top" width="143">&nbsp;</td>
<td valign="top" width="514">
<p><strong>CUSTOM</strong> only</p>
<p>Your implementation of <font color="#9bbb59">ISecretKeyManager</font></p>
<p><font color="#000000"><strong>Default</strong></font></p>
<p>Neos.IdentityServer.Multifactor.Keys.CustomKeyManager,<br>
Neos.IdentityServer.Multifactor.Keys.Sample, Version=2.0.0.0, Culture=neutral,<br>
PublicKeyToken=175aa5ee756d2aa2</p>
</td>
</tr>
<tr>
<td valign="top" width="342"><strong>(ExternalKeyManager).Parameters</strong></td>
<td valign="top" width="143">&nbsp;</td>
<td valign="top" width="514">
<p align="left"><strong>CUSTOM </strong>only</p>
<p align="left">Your parameter as cdata, you must use “Parameters.Data” to change value</p>
<p align="left"><strong>Default </strong></p>
<p align="left">ConnectionString to the database created with <strong>New-MFASecretKeysDatabase</strong></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<blockquote>
<p>to change configuration values you must use <strong>Set-MFAConfigMails</strong> Cmdlet</p>
</blockquote>
<blockquote>
<p><strong>$keys = Get-</strong><strong>MFAConfigKeys</strong></p>
<p><strong>$keys.</strong><strong>KeyFormat = CUSTOM</strong></p>
<p><strong>$keys.Parameters.Data</strong><strong> = “mycustomdata”</strong></p>
<p><strong>Set-</strong><strong>MFAConfigKeys</strong><strong> $keys</strong></p>
</blockquote>
<p>&nbsp;</p>
<blockquote>
<p><u>Changing the certificate IN RSA mode</u></p>
<p>to install a new certificate for RSA encryption you have to run <strong>Install-MFACertificate</strong><strong>
</strong>Cmdlet applet or the MMC snapin.</p>
<p>The account under witch you run <strong>Install-MFACertificate</strong><strong>&nbsp;</strong>Cmdlet must have the Administrator role for the server.</p>
<p>The certificate is also stored in ADFS configuration.</p>
<p>&nbsp;</p>
<p><strong>Install-MFACertificate</strong></p>
<p><strong>Install-MFACertificate -RSACertificateDuration 10 –RestartFarm</strong></p>
<p>Remember changing the certificate invalidates all the users keys, you must use it if you want to renew all the keys.</p>
</blockquote>
<p>&nbsp;</p>
<blockquote>
<p><u>Creating Keys Database in CUSTOM mode</u></p>
<p>to initialize an MFA Database you have to run <strong>New-MFASecretKeysDatabase
</strong><strong></strong>Cmdlet applet or the MMC snapin.</p>
<p>The account under witch you run <strong>New-MFASecretKeysDatabase </strong>Cmdlet must have the SQLServer
<strong>dbcreator</strong> role.</p>
<p>Grant of SQL rights are made for the specified account.</p>
<p>&nbsp;</p>
<p><strong>New-MFASecretKeysDatabase -ServerName SQLServer\Instance -DatabaseName MFAKeysDatabase -UserName Domain\ADFSaccount</strong></p>
<p><strong>get-help </strong><strong>New-MFASecretKeysDatabase</strong></p>
<p>&nbsp;</p>
</blockquote>
<p><strong></strong>&nbsp;</p>
<h2><font size="6" style="font-weight:bold">Using PowerShell Cmdlets</font></h2>
<p>to get the complete list of MFA CmdLets :&nbsp; <strong>get-help *-MFA*</strong></p>
<p>To get the list of each mfa CmdLet you must press &lt;TAB&gt;</p>
<p><strong></strong>&nbsp;</p>
<p><u><font size="3">Farm management</font></u></p>
<p><strong>Register-MFASystem</strong></p>
<p><strong>Unregister-MFASystem</strong></p>
<p><strong>Register-MFAComputer</strong></p>
<p><strong>Unregister-MFAComputer</strong></p>
<p><strong>Enable-MFASystem&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</strong></p>
<p><strong>Disable-MFASystem</strong></p>
<p><strong>Get-MFAComputers</strong></p>
<p><strong>Restart-MFAComputer</strong></p>
<p><strong>Get-MFAFarmInformation</strong></p>
<p><strong>Restart-MFAFarm</strong></p>
<p><strong>Install-MFACertificate</strong></p>
<p><strong>New-MFADatabase</strong></p>
<p><strong>New-MFASecretKeysDatabase</strong></p>
<p>&nbsp;</p>
<p><u><font size="3">Users management</font></u></p>
<p><strong>Get-MFAUsers</strong></p>
<p><strong>Set-MFAUsers</strong></p>
<p><strong>Add-MFAUsers</strong></p>
<p><strong>Remove-MFAUsers</strong></p>
<p><strong>Enable-MFAUsers</strong></p>
<p><strong>Disable-MFAUsers&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</strong></p>
<p><strong></strong>&nbsp;</p>
<p><u><font size="3">General configuration management</font></u><br>
<strong></strong></p>
<p><strong>Get-MFAConfig</strong></p>
<p><strong>Set-MFAConfig</strong></p>
<p><strong>Set-MFAPolicyTemplate&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</strong></p>
<p><strong></strong>&nbsp;</p>
<p><u><font size="3">SQL configuration management</font></u></p>
<p><br>
<strong>Get-MFAConfigSQL</strong></p>
<p><strong>Set-MFAConfigSQL</strong></p>
<p><strong>New-MFADatabase</strong></p>
<p><strong></strong>&nbsp;</p>
<p><u>ADDS configuration management</u></p>
<p><strong>Get-MFAConfigADDS</strong></p>
<p><strong>Set-MFAConfigADDS&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</strong></p>
<p><strong></strong>&nbsp;</p>
<p><u>SMTP configuration management</u></p>
<p><strong>Get-MFAConfigMails</strong></p>
<p><strong>Set-MFAConfigMails</strong></p>
<p>&nbsp;</p>
<p><u>KEYS Manager configuration management (RNG, RSA)</u></p>
<p><strong>Get-MFAConfigKeys</strong></p>
<p><strong>Set-MFAConfigKeys</strong></p>
<p><strong></strong>&nbsp;</p>
<p><u>SMS configuration management</u></p>
<p><strong>Get-MFAExternalOTPProvider</strong></p>
<p><strong>Set-MFAExternalOTPProvider&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </p>
</strong></div><div class="ClearBoth"></div>