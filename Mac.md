# マウスの軌跡が遅い場合に限界値を超えるコマンド
12.0 くらいがちょうどよかった（SANWA SUPPLYのワイヤレスマウス）
```sh
defaults write "Apple Global Domain" com.apple.mouse.scaling 12.0
```
※コマンド実行後に再起動が必要

# LAN内に接続されている機器とIPアドレスの確認
```sh
arp -a
```

# マウスのスクロールがカクカクになる
- `MOS`をインストールする
- https://mos.caldis.me/
- 参考：[【Mac】カクカクするマウスのスクロールをスムーズにする方法（逆方向スクロールも解消します）](https://gadget-like.net/2021/kaizen/%E3%80%90mac%E3%80%91%E3%83%9E%E3%82%A6%E3%82%B9%E3%81%AE%E3%82%B9%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%AB%E3%82%92%E3%82%B9%E3%83%A0%E3%83%BC%E3%82%BA%E3%81%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95/)
<img width="484" alt="image" src="https://user-images.githubusercontent.com/74887303/219587923-42f38a51-00a0-42b1-9929-80eba3f81481.png">


# Google 日本語入力
- https://www.google.co.jp/ime/

# Alt + Tab
- https://alt-tab-macos.netlify.app/

# Mac → Windows にリモデ接続
- Microsoft Remote Desktop をインストール
![image](https://user-images.githubusercontent.com/74887303/220567638-fc09729d-c909-42f3-99e2-94546c819b93.png)
- windows 側でリモート接続を許可する
- ローカルアカウントに接続する場合は `コントロール パネル\すべてのコントロール パネル項目\Windows ツール`の`ローカルセキュリティポリシー`で以下を設定
  - `ローカルアカウントの空のパスワードの使用をコンソールログオンのみに制限する`を無効にする。
![image](https://user-images.githubusercontent.com/74887303/220568088-a932ebd1-11b6-4357-bcfb-c2c2412680c2.png)
- セキュリティソフトが入っている場合はリモート接続時にブロックされる可能性あるのでブロックを解除する。