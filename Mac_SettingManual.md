## リモートサーバのマウント手順
実際にやってみると速度が遅くて使えなかった(何か改善の余地があるのかな？)
### FUSE for macOSとsshfsのインストール
```
https://osxfuse.github.io
```
### インストールされたか確認
```
sshfs —version
```
### 以下のコマンドを実行
```
sshfs -p ポート番号 ユーザ名@IPアドレス:リモートのフォルダ ローカルのマウントポイント -o IdentityFile=鍵ファイルのフルパス
```
### アンマウント方法
```
diskutil unmount ~/Mount/
```