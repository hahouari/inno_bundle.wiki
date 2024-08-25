Inno Setup does not come with the operating system, you have to download and install it manually.

## Option 1: Using winget (Recommended)

WinGet is the defacto CLI tool to install Microsoft Windows apps
```ps
winget install -e --id JRSoftware.InnoSetup
```

## Option 2: From official website

Download Inno Setup from <a href="https://jrsoftware.org/isdl.php" target="_blank">official website</a>. Then install it in your machine.

## Option 3: Using Chocolatey

Another well maintained alternative to WinGet is to use `choco`
```ps
choco install innosetup
```

_Note: This package is tested on Inno Setup version `6.3.3`, latest version as of time editing this wiki._