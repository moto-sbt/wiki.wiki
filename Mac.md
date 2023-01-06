# マウスの軌跡が遅い場合に限界値を超えるコマンド
12.0 くらいがちょうどよかった
```sh
defaults write "Apple Global Domain" com.apple.mouse.scaling 12.0
```

# LAN内に接続されている機器とIPアドレスの確認
```cmd
arp -a
```