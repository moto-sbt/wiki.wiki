# バッテリーレポート
```cmd
powercfg /batteryreport
```

# リモートアクセス時に Ctrl＋Alt＋Delete の動作
```cmd
explorer.exe shell:::{2559a1f2-21d7-11d4-bdaf-00c04f60b9f0}
```

# 資格情報マネージャを起動
```cmd
control.exe /name Microsoft.CredentialManager
```

# プログラムと機能を起動
```cmd
appwiz.cpl
```

# LAN内に接続されている機器とIPアドレスの確認
```cmd
arp -a
```

# Officeライセンスキー下五桁の確認
2019, 2016
```cmd
cscript “%programfiles(x86)%\Microsoft Office\Office16\ospp.vbs” /dstatus
```

# CPUの温度を確認
以下を管理者で実行。結果を10で割って273を引いたら℃で確認できる。
```cmd
wmic /namespace:\\root\wmi PATH MSAcpi_ThermalZoneTemperature get CurrentTemperature
```
　
# プロダクトキー確認
```cmd
wmic path SoftwareLicensingService get OA3xOriginalProductKey
```

# Windowsのライセンス確認
```cmd
slmgr -dli
```
[参考](https://qiita.com/oishi-d/items/f8115f923376afed5a71)

# 特定のシリアル番号のPCのみ処理する
```cmd

@echo off

for /f "tokens=2 delims==" %%a in ('wmic csproduct get identifyingnumber /value') do set serial=%%a

REM シリアル番号を設定
set targetSerial=xxxxxxxx

if "%serial%"=="%targetSerial%" (
    REM 実行したいバッチ処理をここに書く。
    echo このPCでは実行できます。
) else (
    echo このPCでは実行できません。
)

pause

```

- `for /f`でループを回す際の変数`%%a`を設定。
- `"tokens=2 delims=="`のオプションを指定して、WMICコマンドの出力から2番目のトークンを抽出。
- WMICコマンドを' 'で囲んで実行。`csproduct`クラスから`identifyingnumber`プロパティを取得するため`wmic csproduct get identifyingnumber /value`というコマンドを実行。
- do以下のsetコマンドで、変数`serial`に取得したシリアル番号を代入。