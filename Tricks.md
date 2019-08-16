# Advance Switch
This will minimise the use of if statements
```powershell
$numbers = 23,45,567,123,23456,4567890
switch -Regex ($numbers){
    "^\d{3,5}$" { # 3-5 digits
        Write-Host "$_ is Valid number"
    }
    "^\d{2}$" { # 2 digits
        Write-Host "$_ is Valid number"
    }
    default {
        Write-Host "$_ is Invalid number"
    }
}
```