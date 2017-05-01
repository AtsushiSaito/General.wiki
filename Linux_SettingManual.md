# Linuxの初期設定メモ

## 固定IPアドレスの設定

`sudo vi /etc/network/interfaces`

```
# The primary network interface
auto enp0s25
iface enp0s25 inet static
address 192.168.3.99
netmask 255.255.255.0
gateway 192.168.3.1
dns-nameservers 192.168.3.1
```

## CentOSのバージョン確認方法
```
cat /etc/redhat-release
```

## エラー：WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!
このエラーはサーバのOSを入れ替えると発生するため以下のコマンドを実行することで改善できる。
```
ssh-keygen -R 133.130.111.121
```

## CentOS7のFireWallの設定(httpの追加)
```
sudo vim /etc/firewalld/zones/public.xml

# 以下を追加
<service name="http"/>
```

## サービスの自動起動と無効化
```
systemctl enable サービス名
systemctl disable サービス名
```

## サービスの起動と停止
```
systemctl start サービス名
systemctl stop サービス名
```

## ディスクのUUIDを確認
```
sudo blkid
```
以下の場合はsdbのみの表示となる。
```
sudo blkid | grep -I sdb
```

## ディスクドライブのベンチマーク
### dbenchをインストール
```
sudo apt install dbench
```
### 増設HDDを測定する場合(2core)
```
dbench -D /mnt/WD_Data/ 2
```
### 内臓SSDの場合(2core)
```
dbench 2
```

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