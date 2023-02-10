# ハード情報を調べるコマンド
`PowerShell`で以下のコマンドを実行する

### シリアル番号, 製品名, 型番 を表示
```ps1
Get-WmiObject Win32_ComputerSystemProduct
```

```cmd
Powershell -command "Get-WmiObject Win32_ComputerSystemProduct"
```

### OSバージョン情報を表示
```ps1
(Get-WmiObject Win32_OperatingSystem).Caption
```

```cmd
Powershell -command "(Get-WmiObject Win32_OperatingSystem).Caption"
```

### CPUの情報を表示
```ps1
Get-WmiObject Win32_Processor
```

```cmd
Powershell -command "Get-WmiObject Win32_Processor"
```

### メモリの情報を表示
```ps1
Get-WmiObject Win32_PhysicalMemory | select PartNumber,SerialNumber,ConfiguredClockSpeed,ConfiguredVoltage,Capacity,DeviceLocator
```
```cmd
Powershell -command "Get-WmiObject Win32_PhysicalMemory | select PartNumber,SerialNumber,ConfiguredClockSpeed,ConfiguredVoltage,Capacity,DeviceLocator"
```

### 容量の情報を表示
```ps1
Get-WmiObject Win32_DiskDrive
```

```cmd
Powershell -command "Get-WmiObject Win32_DiskDrive"
```

### CDドライブの情報を表示
```ps1
Get-WmiObject Win32_CDROMDrive
```

```cmd
Powershell -command "Get-WmiObject Win32_CDROMDrive"
```

# デスクトップ上のフォルダとファイルを全削除するコマンド
- 注意 :warning: : このコマンドを実行すると、デスクトップ上のすべてのファイルやフォルダが削除されます。削除したいものが重要なものである場合は、事前にバックアップを取るようにしてください。
```ps1
Remove-Item -Path "$env:USERPROFILE\Desktop\*" -Recurse -Force
```
