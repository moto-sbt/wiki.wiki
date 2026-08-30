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

```
Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Printers" | Select-Object -ExpandProperty PSChildName

```


```

Get-ChildItem "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Monitors" | ForEach-Object {
  $drv = (Get-ItemProperty $_.PSPath -ErrorAction SilentlyContinue)."Driver"
  $exists = if ($drv) { Test-Path "C:\Windows\System32\$drv" } else { "値なし" }
  "{0}  ->  {1}  ->  実在:{2}" -f $_.PSChildName, $drv, $exists
}

```

```
$base = "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Environments\Windows x64\Drivers\Version-3"
$dir  = "C:\Windows\System32\spool\drivers\x64\3"
Get-ChildItem $base | ForEach-Object {
  $p = Get-ItemProperty $_.PSPath
  foreach ($k in @("Driver","Data File","Configuration File","Help File")) {
    $f = $p.$k
    if ($f) {
      $leaf = Split-Path $f -Leaf
      $hit  = Test-Path (Join-Path $dir $leaf)
      if (-not $hit) { "欠落: {0} / {1} = {2}" -f $_.PSChildName, $k, $leaf }
    }
  }
}


```