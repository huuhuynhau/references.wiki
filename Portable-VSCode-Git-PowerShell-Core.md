# Download and Install Portable Visual Studio Code
1. Go to https://code.visualstudio.com/download
1. Download Windows 64 bit zip file. E.g. VSCode-win32-x64-1.3.6.1.zip
1. Make a root folder.
1. Extract the zip file to the root\vscode folder
1. Create root\vscode\data
1. Create root\scripts
1. Run code.exe in vscode folder
1. Open root\scripts
1. Close VSCode and extensions and user-data folders will be created in data folder

# Download and Install Portable Git
1. Go to https://git-scm.com/download/win
1. Download 64-bit Git for Windows Portable e.g. PortableGit-2.22.0-64-bit.7z.exe
1. Run exe and extract to root/portablegit
1. Open root/vscode/code.exe
1. Go to File > Preferences > Settings
1. Search for git.path
1. Click Edit in settings.json
1. Add "git.path": "root\\portablegit\\cmd\\git.exe" and save settings.json
1. Restart vscode
1. Open Source Control
1. Click Initialize Repository then select root\scripts

# Pull from a repository
Open root/portablegit/git-cmd.exe
Run git clone https://dev.azure.com/username/projectname/_git/respositoryname

# Download and Install Portable PowerShell
1. Go to https://github.com/powershell/powershell
1. Find the section for **download the PowerShell binary archives**
1. Download 64-bit stable zip file
1. E.g. https://github.com/PowerShell/PowerShell/releases/download/v6.2.2/PowerShell-6.2.2-win-x64.zip
1. Extract zip file to root/powershell

# Download and Install VSCode PowerShell Extension
1. Go to https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell
1. Click Download Extension under Resources on the right, to download the VSIX file
1. Go to Extension
1. Click on ...
1. Click Install from VSIX...
1. Go to File > Preferences > Settings
1. Search "powershell exe path"
1. Update PowerShell: PowerShell Exe Path to root\powershell\pwsh.exe
1. Update the terminal to "terminal.integrated.shell.windows": "root\\powershell\\pwsh.exe"
1. Restart vscode

# Disable Auto Update
- Extensions: Auto Check Updates
- Extensions: Auto Update
- Update: Enable Windows Background Updates
- Update: Mode = none
- Update: Show Release Notes