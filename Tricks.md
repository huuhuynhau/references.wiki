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
Output:
```
23 is Valid number
45 is Valid number
567 is Valid number
123 is Valid number
23456 is Valid number
4567890 is Invalid number
```