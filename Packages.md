# Packages

MiniStoreDotnet uses Nuget packages to store components. This packages are referenced by the Modules projects and services projects.

**Nuget feed:**

[https://github.com/orgs/TotemApps/packages](https://github.com/orgs/TotemApps/packages)

## Publish packages anually

Run from PowerShell terminal

`.\src\PowerShellScripts.ps1 -pat [GITHUB PERSONAL ACCESS TOKEN]`

## Build packages from local repository folder

Run from PowerShell terminal

`.\src\PowerShellScripts\BuildAllProjects.ps1`

## Delete packages from local folder repository folder

Run from PowerShell terminal

`.\src\PowerShellScripts\DeletaAllPackges.ps1`