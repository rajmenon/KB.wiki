Create a task in ConEmu and add this as the command

    `powershell -noexit -command Set-ExecutionPolicy bypass;.$env:LocalAppData\GitHub\shell.ps1;.$env:github_posh_git\profile.example.ps1 -new_console:a`


This will start an elevated powershell command prompt with add git paths to environment and import posh-git module ready to start gitting.

You could modify above ConEmu task to add a pallete and a start directory like this

    `powershell -noexit -command Set-ExecutionPolicy bypass;.$env:LocalAppData\GitHub\shell.ps1;.$env:github_posh_git\profile.example.ps1 -new_console:a**:P:"<Solarized Git>":d:"c:\git\dev\tinker"**`

![ConEmu git task using GitHub For Windows](http://imagebin.ca/1uUiDyVCr7Y0)