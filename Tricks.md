# Advance Switch
```powershell
$numbers = 23,45,567,123,23456
switch -Regex ($numbers){
     "^\d{3,6}$" {Write-Host "$_ is Valid number"}
     default {Write-Host "$_ is Invalid number"}
}
```