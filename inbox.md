```
net stop spooler
reg export "HKLM\SYSTEM\CurrentControlSet\Control\Print\Printers" C:\printers_backup.reg /y
reg delete "HKLM\SYSTEM\CurrentControlSet\Control\Print\Printers" /f
reg add "HKLM\SYSTEM\CurrentControlSet\Control\Print\Printers"
net start spooler

```