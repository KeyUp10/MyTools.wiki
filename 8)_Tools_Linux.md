## ShellScript

| ジャンル | 実現したいこと | コード |
| :--------------------| :-------------------- | :-------------------- | 
| サービス | (named-chrootの)サービスを再起動する | ```systemctl restart named-chroot``` |
| | (rsyslogの)設定を変更した場合、変更を適用する | ```systemctl restart rsyslog.service```<br>```systemctl restart rsyslog``` |
| | | |
| ID、<br>グループ | IDの状況確認(root権限の有無も確認できる) | ```id <user>``` |
| | UIDを確認したい | ```id -u <user>```|
| | ユーザの所属するプライマリグループのGIDを確認する | ```id -g <user>``` |
| | ユーザの所属する全てのグループのGIDを確認する | ```id -G <user>``` |
| | ユーザが所属するグループ(グループ名)を確認する | ```groups <user>``` |
| | | |
| システム全般| 「/home」ディレクトリの詳細情報のみを表示させたい | ```ls -dl /home``` |
| | OSやカーネル、アーキテクチャの情報を返す | ```hostnamectl \| cut -d : -f 2``` |
| | 現在のシステムで使用できるロケールを確認する | ```locale -a``` |
| | インストール時の systemd-machine-id-setup コマンドの実行結果を確認する | ```cat /etc/machine-id``` |
| | リダイレクション「>」による上書きを禁止する<br>(不注意で既存ファイルを上書きしないための設定)| ```set -o noclobber``` |
| | noclobberの解除 | ```set +o noclobber``` |
| | | |
| base64 | 文字列をbase64でエンコードする | ```echo hogehoge \| base64``` |
| | 文字列をbase64をデコードする | ```echo aG9nZWhvZ2UK \| base64 -d``` |
| URL | エンコード | ```jq -Rr @uri <<< "脆弱性診断"``` |
| | デコード | ```str='%E8%84%86%E5%BC%B1%E6%80%A7%E8%A8%BA%E6%96%AD'```<br>```printf '%b\n' "${str//%/\\x}"``` |
| | | |
| | | |
| ハッシュ値 | ファイルのハッシュ値を取得する(MD5) | ```md5sum hogehoge.txt``` |
| | 任意の文字列のハッシュ値を取得する(MD5)(※改行あり) | ```echo "Hello World" \| md5sum``` |
| | 任意の文字列のハッシュ値を取得する(MD5)(※改行なし) | ```echo -n "Hello World" \| md5sum``` |
| | ファイルのハッシュ値を取得する(SHA256) | ```sha256sum hogehoge.txt``` |
| | 任意の文字列のハッシュ値を取得する(SHA256)(※改行あり) | ```echo "Hello World" \| sha256sum``` |
| | 任意の文字列のハッシュ値を取得する(SHA256)(※改行なし) | ```echo -n "Hello World" \| sha256sum``` |
| | | |
| DNS | DMARCポリシーが設定されているかどうかを確認する | ```dig _dmarc.example.com txt``` |
| | DKIMが設定されているかどうかを確認する | ```dig セレクタ._domainkey.example.com txt``` |
| | namedプロセスを檻(/var/named/chroot)に入れて<br>本物のルートディレクトリを見えなくする仕組み。<br>サーバに不正侵入され、namedの権限を奪取されても、<br>被害を限定的にすることができる。 | ```chroot jail``` |
| | | |
| Network | 接続先を指定してwhoisを実行する(1) | ```whois -h whois.nic.ad.jp <IPアドレス>``` |
| | 接続先を指定してwhoisを実行する(2) | ```whois -h whois.jprs.jp <ドメイン名>``` |
| | 経路制御表を表示する | ```netstat -r``` |
| | 経路制御表を表示する<br>(IPアドレスやサービス名の名前解決をせず数値で表示する) | ```netstat -rn``` |
| | 通過するルーターのIPアドレスを1つずつ知る。<br>IPの生存時間を1から順番に増やしながらUDPパケットを送信し、<br>ICMP時間超過メッセージを無理矢理返させる。<br>通過するルーターのIPアドレスを1つずつ知ることができる。<br>障害の発生時などに特に威力を発揮するプログラム。<br>https://ee.lbl.gov/ | ```traceroute <ドメイン名 または IPアドレス>``` |
| | サーバまでの通信経路を表示する<br>（名前解決なし、つまり経路を全てIPアドレスで表示する） | ```traceroute -n <ドメイン名 または IPアドレス>``` |
| | 全てのTCPソケットを表示する | ```ss -at``` |
| | サービス名の名前解決をせずに表示する | ```ss -ant``` |
| | インターフェースの状態を表示する | ```ip link show``` |
| | IPアドレスの設定状況を表示する | ```ip addr show``` |
| | ルーティングテーブルを表示する | ```ip route show``` |
| | | |
| セキュリティ | 自分自身のパスワードを変更する方法<br>(ログイン中のユーザが自分のパスワードを変える場合) | ```passwd``` |
| | (ロックした)パスワードをアンロック（解除）する | ```passwd -u```<br>```usermod -U``` |
| | 別ユーザのパスワードを変更する方法（管理者ユーザで実行）<br>(admin2 や newuser のように、他のユーザのパスワードを<br>管理者が変更する場合) | ```sudo passwd <user>``` |
| | sudo 権限を外す | ```sudo deluser <user> sudo``` |
| | sudo 権限を付ける | ```sudo usermod -G sudo <user>```<br>```sudo usermod -aG sudo <user>``` |
| | root のログインシェルが起動、root のログインシェルを再現する<br>PATH や環境変数が root のものになるので、管理作業が安定する | ```sudo -i``` |
| | 一時的に root になる(ユーザ環境のまま root 権限だけ得る)ため、<br>PATH の違いによる挙動差が出ることがある。 | ```sudo -s``` |
| | 自身に委譲されているコマンドを確認する | ```sudo -l``` |
| | ファイルの実行権限を、数値で参照する。<br>(ls -lが見にくいための代替手段)<br>https://koduki.hatenablog.com/entry/2013/03/23/233117 | ```stat --format="%a" file``` |
| | ファイルの実行権限を、数値で参照する。<br>(ls -lが見にくいための代替手段)<br>https://koduki.hatenablog.com/entry/2013/03/23/233117 | ```stat --format="%a %U:%G" file``` |
| | ファイルの実行権限を、数値で参照する。<br>(ls -lが見にくいための代替手段) | ```stat file \| grep "("``` |
| | 対話的ログインを禁止する | ```chsh -s /sbin/nologin hoge2```<br>```usermod -s /bin/false hoge2``` |
| | セキュリティ上、SUIDとSGIDの両方が設定されたファイルをすべて把握する<br>find [検索場所] -perm -[モード]<br>[モード]で指定されている許可属性ビットのすべてが、<br>ファイルでも立っていたら真 | ```find / -perm /6000 2>/dev/null``` |
| | SUIDが設定されているファイルが増えていないかを確認するためのコマンド<br>「権限昇格の可能性がある実行ファイルを洗い出す」 ための基本ツール<br>SUID（Set-UID）ビットが付いた実行ファイルを、システム全体から探して一覧表示する(セキュリティ監査でよく使う)<br>「- / … ルートディレクトリ（＝全ファイルシステム）」から<br>「  -perm -u+s … ユーザ（owner）」に SUID ビットが付いているファイル」を探索する| ```find / -perm -u+s``` |
| | /var配下に不正に作成されたシンボリックリンクが無いか、<br>定期的にシンボリックリンクを検索してチェックしたい。 | ```find /var -type l```|
| | セキュリティ上、所有ユーザがrootであり、かつSUIDが設定されたファイルをすべて把握しておきたい。 | ```find / -perm -u+s -uid 0```<br>```find / -perm -4000 -uid 0``` |
| | セキュリティ上、所有グループがrootであり、かつSGIDが設定されたファイルやディレクトリをすべて把握しておきたい。 |```find / -perm -g+s -gid 0```<br>```find / -perm -2000 -gid 0``` |
| | 不正プログラムによって、キー操作が/tmp/.keylogに書き込まれていることがわかった。<br>書き込みをしているプログラムのプロセスID、実行ユーザー情報の確認とプロセスの強制終了を同時に行いたい。 | ```fuser -uk /tmp/.keylog``` |
| | 【lampp】<br>準備 | ```sudo /opt/lampp/lampp status```<br>```sudo /opt/lampp/lampp start``` |
| | 【ZAP】<br>利用開始 | ```cd ZAP_2.17.0```<br>```. zap.sh``` |
| | | |

## 参考記事
[オンラインマニュアル](https://www.man7.org/linux/man-pages/index.html)

[Linuxの習得に役立つゲーム5選--コマンドラインなどを無料で楽しく学ぼう](https://japan.zdnet.com/article/35237348/)

[OverTheWire](https://overthewire.org/wargames/bandit/bandit0.html)

[Linux - vi](https://www.infraexpert.com/infra/linux24.html#:~:text=%E2%97%86%E3%80%80%E3%83%A2%E3%83%BC%E3%83%89%E3%81%AE%E5%88%87%E3%82%8A%E6%9B%BF%E3%81%88)

[viコマンド（vimコマンド）一覧（検索・置換）](https://uguisu.skr.jp/Windows/vi.html)

[【 vi 】 テキスト・ファイルを編集する](https://xtech.nikkei.com/it/article/COLUMN/20060228/230985/)

[IBM AIX](https://www.ibm.com/docs/ja/aix/7.2.0)

[LinuxでSSHのセキュリティを強化するヒント](https://japan.zdnet.com/article/35215771/)

[LinuxでSSH鍵認証をセットアップするには--ログインの安全性を高める](https://japan.zdnet.com/article/35195433/)

[hpcサポート](https://www.hpc.co.jp/support/)

