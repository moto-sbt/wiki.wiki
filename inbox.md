```
Write-Host "=== 登録済みポート ==="
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Monitors\Standard TCP/IP Port\Ports" -ErrorAction SilentlyContinue | Select-Object -ExpandProperty PSChildName
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Monitors" | ForEach-Object {
  $ports = Join-Path $_.PSPath "Ports"
  if (Test-Path $ports) {
    "--- {0} ---" -f $_.PSChildName
    Get-ChildItem $ports | Select-Object -ExpandProperty PSChildName
  }
}

```