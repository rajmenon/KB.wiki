1. Create a task in ConEmu and add this as the command

    `PowerShell -executionpolicy bypass -File %LocalAppData%\GitHub\shell.ps1; -executionpolicy bypass -File %github_posh_git%\profile.example.ps1 -noexit -new_console:a:P:"<Solarized Git>":d:"c:\git"`

