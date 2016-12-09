Welcome to the Test wiki!
hello

```powershell
Get-ChildItem HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall | 
    Get-ItemProperty | 
        Where UninstallString -Like * | 
            Select-Object DisplayName,UninstallString | 
                Export-Csv C:\PSTraining\file.csv
```

Awesome
```powershell
Get-ChildItem HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall | 
    Get-ItemProperty | 
        Where UninstallString -Like * | 
            Select-Object DisplayName,UninstallString | 
                Export-Csv C:\PSTraining\file.csv
```
