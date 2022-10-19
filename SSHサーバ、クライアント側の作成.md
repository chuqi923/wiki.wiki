## SSHサーバ設定
許可するクライアントの公開キーを authorized_keys ファイルに追加していく
(winscpでadministatorを登録する場合、administrators_authorized_keysに追加する)

#### sshd_configの設定
~~~
# This is the sshd server system-wide configuration file.  See
# sshd_config(5) for more information.

# The strategy used for options in the default sshd_config shipped with
# OpenSSH is to specify options with their default value where
# possible, but leave them commented.  Uncommented options override the
# default value.

#AddressFamily any
ListenAddress 0.0.0.0:10220
#ListenAddress ::

#HostKey __PROGRAMDATA__/ssh/ssh_host_rsa_key
#HostKey __PROGRAMDATA__/ssh/ssh_host_dsa_key
#HostKey __PROGRAMDATA__/ssh/ssh_host_ecdsa_key
#HostKey __PROGRAMDATA__/ssh/ssh_host_ed25519_key

# Ciphers and keying
#RekeyLimit default none

# Logging
SyslogFacility LOCAL0
#LogLevel INFO

# Authentication:

#LoginGraceTime 2m
#PermitRootLogin prohibit-password
#StrictModes yes
#MaxAuthTries 6
#MaxSessions 10

PubkeyAuthentication yes

# The default is to check both .ssh/authorized_keys and .ssh/authorized_keys2
# but this is overridden so installations will only check .ssh/authorized_keys
AuthorizedKeysFile	__PROGRAMDATA__/ssh/authorized_keys

#AuthorizedPrincipalsFile none

# For this to work you will also need host keys in %programData%/ssh/ssh_known_hosts
#HostbasedAuthentication no
# Change to yes if you don't trust ~/.ssh/known_hosts for
# HostbasedAuthentication
#IgnoreUserKnownHosts no
# Don't read the user's ~/.rhosts and ~/.shosts files
#IgnoreRhosts yes

# To disable tunneled clear text passwords, change to no here!
PasswordAuthentication no
#PermitEmptyPasswords no

# GSSAPI options
#GSSAPIAuthentication no

#AllowAgentForwarding yes
#AllowTcpForwarding yes
#GatewayPorts no
#PermitTTY yes
#PrintMotd yes
#PrintLastLog yes
#TCPKeepAlive yes
#UseLogin no
#PermitUserEnvironment no
#ClientAliveInterval 0
#ClientAliveCountMax 3
#UseDNS no
#PidFile /var/run/sshd.pid
#MaxStartups 10:30:100
#PermitTunnel no
#ChrootDirectory none
#VersionAddendum none

# no default banner path
#Banner none

# override default of no subsystems
Subsystem	sftp	sftp-server.exe

# Example of overriding settings on a per-user basis
#Match User anoncvs
#	AllowTcpForwarding no
#	PermitTTY no
#	ForceCommand cvs server

Match Group administrators
       AuthorizedKeysFile __PROGRAMDATA__/ssh/administrators_authorized_keys
~~~

## クライアント側の設定

### 鍵の作成

<sub>クライアント側の端末で公開鍵と秘密鍵を作成</sub>

`ssh-keygen -C [コメント] -m PEM  -t rsa -b 3072 -f [ファイル名]`

`ssh-keygen -C 'TEST EKY' -m PEM  -t ed25519 -b 3072 -f 'TEST_KEY'`

passphrase (パスフレーズ)の入力を求められるので、入力 (秘密鍵のパスワードのようなもの)

鍵が生成される

* id_deltec_sky1.key.pub → 公開鍵
* id_deltec_sky1.key → 秘密鍵

### known_hostsの生成

ライブラリjschで新しい形式のknown_hostsを認識できないため、rsa形式で作成しておく。

通常このファイルは ユーザーディレクトリの.ssh内に置かれる

`ssh-keyscan -4  -t rsa -p [ポート番号] [ホスト] >> known_hosts`

※文字コードがUTF-8(ASCII)であることを確認すること。古いPowerShellなんかは注意!!

### 公開鍵の登録

SSHサーバーのauthorized_keysに、生成した公開鍵の内容を追加する

### 接続テスト

`ssh -i [秘密鍵のファイル名] [ユーザー]@[ホスト] -p [ポート番号]`


