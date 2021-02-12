What does Scoop do?
Scoop installs programs from the command line with a minimal amount of friction. It tries to eliminate things like:

Permission popup windows
GUI wizard-style installers
Path pollution from installing lots of programs
Unexpected side-effects from installing and uninstalling programs
The need to find and install dependencies
The need to perform extra setup steps to get a working program

Scoop is a package manager for windows that you can install *nix software.  Similar to `brew`, `yum`, `apt`, etc.

https://github.com/lukesampson/scoop



Requirements
Windows 7 SP1+ / Windows Server 2008+
PowerShell 5 (or later, include PowerShell Core) and .NET Framework 4.5 (or later)
PowerShell must be enabled for your user account e.g.`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

```
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')

# or shorter
iwr -useb get.scoop.sh | iex
```

Install aria2 to take advantage of parallel download:
```
scoop install aria2
```

When installing software, just perform the command:

```
scoop install <software>

# Example

scoop install neofetch
```