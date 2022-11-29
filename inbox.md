## Windows Update 無効に設定する（うまくいかない）
- https://www.partitionwizard.jp/clone-disk/disable-automatic-update-win10.html
- `Windowsツール ＞ サービス`
  - `Windows Update` を無効にする
  - `Orchestrator Service` を無効にする
- `Windowsツール ＞　タスクスケジューラ`
  - `タスクスケジューラライブラリ\Microsoft\Windows\Windows Update`を開く
  - `Scheduled Start`を無効にする
  - `xxx...`

## Windows Update 無効に設定する
- https://jp.easeus.com/todo-backup-resource/how-to-stop-auto-update-windows-10.html
### サービスでWindows Updateを無効にする
- `win + R`で `services.msc`を実行（サービス）
  - `Windows Update` を無効にする
### ローカルグループポリシーエディターで自動更新を停止する
- `win + R`で　`gpedit.msc`を実行（ローカルグループポリシーエディター）
  - `コンピューターの構成 → 管理用テンプレート → Windowsコンポーネント → Windows Update`
  - `Windows Updateのすべての機能へのアクセスを削除する項目`を`未構成から無効`に変更
### デバイスのインストール設定を変更
- これはやらないほうがいいかも？
