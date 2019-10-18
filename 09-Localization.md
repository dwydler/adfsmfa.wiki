# Localizing adfsmfa

Currently, adfsfma supports four languages, English (default), French,Spanish and Italian for the Web part, English, French and Italian for the management console.

ADFS is an identification platform, so code must be as reliable as possible.
Rely on external resources not mastered is not recommended.

```
We want to be able to integrate the interface elements into resources
compiled into signed statellite assemblies,
in order to avoid any custom code insertion in the pages. changing the labels is not a problem,
but injecting javascript into resources is also possible.
```

We therefore encourage you to collaborate and send us your translations, which we will integrate without problems.

However, if you want to test changes or new languages without having to recompile the project, you can do it by providing translated resources (interface elements and mail templates).
Please follow the following.

Localizing MFA Web parts
For security reasons, and to avoid unsafe code execution.
The translation of the resources must be done by recompiling the code of the adfsmfa solution with Visual Studio and signing the code with your own key.

Remember that this is an open-source project.
If you think you have a better translation and that it can be shared with everyone. you must post a pull-request at https://github.com/neos-sdi/adfsmfa/pulls.
If these proposals are integrated, they will be maintained in the future.

You can also offer translations for unsupported languages (French, English, Spanish (draft)), such as German, Italian, Russian, etc.

If you do not want or can not recompile the solution, we'll give you a simpler alternative that does not require software development skills.
We think that this is not the best solution, but it can allow you to precisely test the interface you want to offer.
Later, you will need to be able to upgrade your translations or to propose them to the community in order to integrate your work into the project.

Editing resource-based translations is only available for the Web Interface part.
The console and PowerShell do not allow resource-based translation.

How to do ?

- 1- Retrieve the complete code of the solution (version 2.3 or upper)
- 2- unpack the source code on your workstation (no development tool required).
- 3- On your adfs server move to __C:\Program Files\MFA\ResourceSet__
- 4- Copy __ResGen.exe__ on your Workstation
- 5- On Workstation
- 6- Move to the directory ..\Manage_Resources
- 7- Paste the Resgen.exe
- 8- Execute: __0-import_resources.cmd__
- 9- Execute: __1-edit_resources.cmd__
- 10- Move to the directory __.. \Manage_Resources\Sources__
- 11- With a text editor of your choice (__Notepad__, __TextPad__, __VS__, but not MSWord) modify the labels present in the different .resx files.
- 12- Execute: __2-Build_resources.cmd (ES or FR or Other)__ you can add more languages if you want
- 13- Get the __.resources__ files corresponding to the .resx files you have modified
- 14- Copy the __.resources__ files on the different ADFS servers in __C:\Program Files\MFA\ResourceSet__
- 15- Restart the ADFS services (net stop adfssrv and net start adfssrv)

- 16- Done!