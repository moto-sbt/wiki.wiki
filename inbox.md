- inbox



```

Write-Host "=== 登録プリンターと参照ドライバー ==="
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Printers" | ForEach-Object {
  $d = (Get-ItemProperty $_.PSPath)."Printer Driver"
  "{0}  ->  {1}" -f $_.PSChildName, $d
}
Write-Host "`n=== 実在するドライバー ==="
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\Version-3" | Select-Object -ExpandProperty PSChildName

```