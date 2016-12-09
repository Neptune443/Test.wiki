Welcome to the Test wiki!
hello

```powershell
Get-ChildItem HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall | 
    Get-ItemProperty | 
        Where UninstallString -Like * | 
            Select-Object DisplayName,UninstallString | 
                Export-Csv C:\PSTraining\file.csv
```

My awesome prompt
```powershell

function prompt {
    <#
    # Is Elevated?    
    $prompt = get-item function:\prompt
     if($prompt.IsElevated -eq $null) {
        $wid=[System.Security.Principal.WindowsIdentity]::GetCurrent()
        $prp=new-object System.Security.Principal.WindowsPrincipal($wid)
        $adm=[System.Security.Principal.WindowsBuiltInRole]::Administrator
        $IsAdmin=$prp.IsInRole($adm)
        $prompt | Add-Member -Name IsElevated -MemberType NoteProperty -Value $IsAdmin
    } #>
    $tags=@()        
    $oneDriveFolder = Get-ItemProperty HKCU:\SOFTWARE\Microsoft\OneDrive\ -ErrorAction SilentlyContinue | Select-Object -ExpandProperty UserFolder
    if($oneDriveFolder -ne $null -and $pwd.Path.StartsWith($oneDriveFolder)) {
        $tags+="OneDrive"
    }
    if(Get-item .git -Force -ErrorAction SilentlyContinue) {
        $subtag = @()
        $untracked = @($(git status) -match "untracked files present").count -eq 1
        $modified  = @($(git status) -match "modified:").count -gt 0
        if($untracked) {$subtag+="Adds"}
        if($modified) {$subtag+="Mods"}
        if($subtag.count -gt 0){
            $tag = "GIT($($subtag -join ','))"
        } else {
            $tag = "GIT"
        }
        $tags+=$tag
    }
    #if($(get-item function:\prompt).IsElevated) {
    #    $tags+="ADM"
    #}
    $parts = $pwd.Path.split("\")
    Write-Host "[" -NoNewline -ForegroundColor Gray
    Write-Host $parts[0] -NoNewline -ForegroundColor Cyan
    $parts | Select-Object -Skip 1 | ForEach-Object {
        Write-Host "\" -ForegroundColor DarkCyan -NoNewline
        Write-Host $_ -ForegroundColor Cyan -NoNewline
    } 
    if($tags.Count){
        Write-Host " [$($tags -join ',')]" -NoNewline -ForegroundColor Green
    }
    Write-Host "]" -ForegroundColor Gray
    # Write-Host "$("{0:D3} " -f ((Get-History -Count 1).id + 1))" -NoNewline -ForegroundColor DarkGray
    "> "
}
```

[I'm an inline-style link](https://www.google.com)

[I'm an inline-style link with title](https://www.google.com "Google's Homepage")

[I'm a reference-style link][Arbitrary case-insensitive reference text]

[I'm a relative reference to a repository file](../blob/master/LICENSE)


0. olle
0. pelle
0. anna
  0. johan
  0. olof
0. anders