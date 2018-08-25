All softwares are managed by [Chocolatey](https://chocolatey.org/) - package manager for Windows.

Powershell scripts are used to run [installation](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Source/install.ps1) and [verification](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Source/verify.ps1) steps.
### Table of Contents
**[Gitshell](#gitshell)**<br>
**[GitHub desktop](#github-desktop)**<br>
**[Zen Hub Plugin](#zen-hub-plugin)**<br>
**[Creatly account](#creatly-account)**<br>
**[Webstorm](#webstorm)**<br>
**[Android studio](#android-studio)**<br>
**[Brackets](#brackets)**<br>
**[Node and NPM](#node-and-npm)**<br>
**[Ionic CLI](#ionic-cli)**<br>
## Gitshell
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> choco install -y git
```
### Verification:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> git --version
git version 2.18.0.windows.1
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> git config --global user.email
kaphc@mail.umkc.edu
```
## GitHub desktop
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> choco install -y github
```
### Verification:
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Documentation/GitHub-Desktop.PNG)
## Zen Hub Plugin
### Verification:
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Documentation/ZenHub.PNG)
## Creatly account
### Verification:
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Documentation/Creatly.PNG)
## Webstorm:
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> choco install -y webstorm
```
### Verification:
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Documentation/Webstorm.PNG)
## Android studio
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> choco install -y androidstudio
```
### Verification:
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Documentation/Android-Studio.PNG)
## Brackets
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> choco install -y brackets
```
### Verification:
![](https://github.com/kaphc/CS5551_ASE_ICP/blob/master/ICP-1/Documentation/Brackets.PNG)
## Node and NPM
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> choco install -y nodejs
```
### Verification:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> npm --version
6.2.0
```
## Ionic CLI
### Installation:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> npm install -g cordova ionic
```
### Verification:
```
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> ionic --version
4.1.1
PS C:\Users\Kavin Kumar\Documents\GitHub\CS5551_ASE_ICP\ICP-1\Source> ionic

   _             _
  (_) ___  _ __ (_) ___
  | |/ _ \| '_ \| |/ __|
  | | (_) | | | | | (__
  |_|\___/|_| |_|_|\___|  CLI 4.1.1


  Usage:

    $ ionic <command> [<args>] [--help] [--verbose] [--quiet] [--no-interactive] [--no-color] [--confirm] [options]

  Global Commands:

    config <subcommand> ...... Manage CLI and project config values (subcommands: get, set, unset)
    docs ..................... Open the Ionic documentation website
    info ..................... Print project, system, and environment information
    login .................... Login to Ionic Pro
    logout ................... Logout of Ionic Pro
    signup ................... Create an account for Ionic Pro
    ssh <subcommand> ......... Commands for configuring SSH keys (subcommands: add, delete, generate, list, setup, use)
    start .................... Create a new project
```