```
net stop spooler

# 正しいポートを作成
New-Item -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Monitors\Standard TCP/IP Port\Ports\192.168.100.203" -Force
$p = "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Monitors\Standard TCP/IP Port\Ports\192.168.100.203"
New-ItemProperty $p -Name "Protocol"     -Value 1 -PropertyType DWord -Force
New-ItemProperty $p -Name "Version"      -Value 1 -PropertyType DWord -Force
New-ItemProperty $p -Name "HostName"     -Value "" -PropertyType String -Force
New-ItemProperty $p -Name "IPAddress"    -Value "192.168.100.203" -PropertyType String -Force
New-ItemProperty $p -Name "HWAddress"    -Value "" -PropertyType String -Force
New-ItemProperty $p -Name "PortNumber"   -Value 9100 -PropertyType DWord -Force
New-ItemProperty $p -Name "SNMP Community" -Value "public" -PropertyType String -Force
New-ItemProperty $p -Name "SNMP Enabled" -Value 0 -PropertyType DWord -Force
New-ItemProperty $p -Name "SNMP Index"   -Value 1 -PropertyType DWord -Force

# 荷札プリンターのポート参照を修正
Set-ItemProperty "HKLM:\SYSTEM\CurrentControlSet\Control\Print\Printers\荷札" -Name "Port" -Value "192.168.100.203"

net start spooler

```