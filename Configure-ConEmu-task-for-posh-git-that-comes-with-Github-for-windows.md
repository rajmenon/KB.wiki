Create a new task called {Git}, use this as the command 

1. Open elevated powershell command prompt 
2. Set all github for windows environment variables by running shell.ps1 from github for window install folder. To do this type: 
   
 `-executionpolicy bypass -File %LocalAppData%\GitHub\shell.ps1`

3. Next install posh-git module using %github_posh_git% env variable. To do this type

    `-executionpolicy bypass -File %github_posh_git%\install.ps1`

4. Modify profile file from posh-git install to run github for window shell.ps1 file so that git is available in path. Type 

     `notepad %github_posh_git%\profile.example.ps1`

and add 
    `File C:\Users\Rajiv_Menon\AppData\Local\GitHub\shell.ps1` 

as the first line in the profile file

5. Create a task in ConEmu and add this as the command

    `PowerShell -noexit -executionpolicy bypass -File "c:\Users\Rajiv_Menon\AppData\Local\GitHub\shell.ps1" -new_console:a:P:"<Solarized Git>":d:"c:\git"`

