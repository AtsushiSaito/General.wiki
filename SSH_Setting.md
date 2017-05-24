# UbuntuなどをSSHサーバにする際に必要な設定

## 管理者権限のあるユーザーを作成する。

### 1.ユーザーを作成
```
adduser ユーザー名
```
### 2.パスワードの設定
```
passwd ユーザー名
```
### 3.wheel(管理者権限のグループ？)に追加
```
gpasswd -a ユーザー名 wheel
```
Ubuntuの場合はこっち？
```
gpasswd -a ユーザー名 sudo
```
### 4.ログインできるか確認
```
su ユーザー名
```
### 5.sudoのお試しコマンド
```
sudo echo “114514”
```
### 6.SSHの設定をする
```
sudo vi /etc/ssh/sshd_config
```
### 7.以下の様に編集(コメントアウトは外す)
```
RSAAuthentication yes (RSA 認証を有効にする)
PubkeyAuthentication yes (公開鍵認証を有効にする)
AuthorizedKeysFile      .ssh/authorized_keys (公開鍵のパス)
```
### 8.SSHフォルダに移動(無ければ.sshを作成)
```
cd ~/.ssh
```
### 9.キーの作成(Mac側)
```
ssh-keygen -t rsa(以下は基本リターンキーでOK)
(Enter file in which to save the key() ファイル名を指定できる。試しにASSH)
(Enter passphrase: パスワードを設定する場合は入力してEnter。不要ならEnter。)
(Enter some passphrase again: もう一度同じように入力。)
```
### 10.キーがあるか確認
```
ls ~/.ssh
```
ASSHとASSH.pubの二つがあるはず
ASSHは秘密鍵でクライアント側に必要、ASSH.pubはサーバー側に必要
	
### 11.簡単にログインできる様に設定をする。
```
sudo vim .ssh/config
```
以下のように編集
```
#サーバー名
Host AS
　HostName ホストの名前
　User ユーザー名
　Port ポート番号
　IdentityFile 鍵のパス
```
### 12.(必要な場合)クラインアント側に秘密鍵の登録(Mac側)
```
ssh-add -K ~/.ssh/ASSH
```

### 13.サーバーに公開鍵を送る
```
scp ローカルの鍵があるパス ユーザー名@ホストネーム:~/.ssh/authorized_keys
```
### 14.公開鍵のパーミッションを変更
```
chmod 600 authorized_keys
```
### 15.再びSSHの設定をする
```
sudo vi /etc/ssh/sshd_config 
```
### 16.RootからのSSH接続を無効化する
```
PasswordAuthentication no
```
### 17.パスワードログインを無効
```
PasswordAuthentication no
```
### 18.SSHDを再起動
```
sudo service sshd restart
```