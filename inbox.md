```
Write-Host "=== (2) Version-4 ==="
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\Version-4" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty PSChildName

Write-Host "`n=== (3) Print Processors ==="
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Print Processors" | ForEach-Object {
  $d = (Get-ItemProperty $_.PSPath)."Driver"
  "{0} -> {1} -> 実在:{2}" -f $_.PSChildName, $d, (Test-Path "C:\Windows\System32\spool\prtprocs\x64\$d")
}

Write-Host "`n=== (4) Client Side Rendering ==="
Get-ChildItem "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Print\Providers\Client Side Rendering Print Provider" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty PSChildName

Write-Host "`n=== (5) 各プリンターのPrint Processor ==="
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Printers" | ForEach-Object {
  $p = Get-ItemProperty $_.PSPath
  "{0} -> Processor:{1} / Port:{2}" -f $_.PSChildName, $p."Print Processor", $p."Port"
}

```