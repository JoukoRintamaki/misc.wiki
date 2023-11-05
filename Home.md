# KONEEN ASENNUS

- [KONEEN ASENNUS](#koneen-asennus)
  - [WINDOWS](#windows)
    - [Oh My Posh](#oh-my-posh)
    - [$PROFILE](#profile)
  - [WSL](#wsl)
    - [.profile](#profile-1)

## WINDOWS

#gpedit.msc\Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections\Restrict Remote Desktop Services’ --> Disabled

```powershell
#https://winget.run
#source: winget
winget install --exact --id Nvidia.GeForceExperience
winget install --exact --id Microsoft.PowerToys
winget install --exact --id Microsoft.PowerShell
winget install --exact --id JanDeDobbeleer.OhMyPosh
winget install --exact --id Microsoft.VisualStudioCode
winget install --exact --id Yubico.YubikeyManager
winget install --exact --id Valve.Steam
winget install --exact --id GOG.Galaxy
winget install --exact --id SlackTechnologies.Slack
#source: msstore
#Microsoft Defender
winget install --id 9P6PMZTM93LR --exact --source msstore --accept-package-agreements --accept-source-agreements
```

### Oh My Posh

```powershell
Set-PSRepository -Name PSGallery -InstallationPolicy Trusted
Install-Module -Name Terminal-Icons -Scope CurrentUser
Install-Module -Name PSReadLine -Scope CurrentUser -Force
oh-my-posh font install meslo
```

### $PROFILE

```powershell
Import-Module -Name Terminal-Icons
Import-Module -Name PSReadLine
$ohmyposhtheme = Invoke-RestMethod -Uri https://raw.githubusercontent.com/JanDeDobbeleer/oh-my-posh/main/themes/jandedobbeleer.omp.json
$ohmyposhtheme.blocks[0].segments = $ohmyposhtheme.blocks[0].segments | Where-Object type -ne 'executiontime'
$ohmyposhtheme | ConvertTo-Json -Depth 10 -Compress | Out-File ohmyposhtheme.json
oh-my-posh init pwsh --config ohmyposhtheme.json | Invoke-Expression
Set-PSReadLineOption -PredictionSource History
Set-PSReadLineOption -PredictionViewStyle ListView
Set-PSReadLineOption -EditMode Windows
Set-Alias -Name ll -Value Get-ChildItem
```

## WSL

```bash
#wsl
#wsl --install
sudo echo 'jouko ALL=(ALL) NOPASSWD:ALL' /etc/sudoers.d/jouko
sudo apt update && sudo apt upgrade
git config --global user.name ""
git config --global user.email ""
git config --global core.editor vim
git config --global init.defaultBranch main
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

### .profile

```bash
eval "$(oh-my-posh init bash --config '/mnt/c/Users/jouko/ohmyposhtheme.json')"
```
