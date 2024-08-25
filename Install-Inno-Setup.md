Inno Setup does not come with the operating system, you have to download and install it manually.

## Option 1: Using winget (Recommended)

WinGet is the defacto CLI tool to install Microsoft Windows apps
```ps
winget install -e --id JRSoftware.InnoSetup
```
WinGet comes with latest versions of Windows 10 and 11, If you do not have it, consider [installing it](https://learn.microsoft.com/en-us/windows/package-manager/winget/#install-winget) or checkout other options below.

## Option 2: From official website

Download Inno Setup from [official website](https://jrsoftware.org/isdl.php). Then install it in your machine. Choose the nearest link to you.
<img width="900" alt="Download Link Preview" src="https://github.com/user-attachments/assets/764ea097-5e97-43e9-9571-e9fb67edba65">

## Option 3: Using Chocolatey

Another well maintained alternative to WinGet is to use `choco`
```ps
choco install innosetup
```

_Note: This package is tested on Inno Setup version `6.3.3`, latest version as of time editing this wiki._