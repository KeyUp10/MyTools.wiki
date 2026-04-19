## ShellScript

| ジャンル | 実現したいこと | コード |
| :--------------------| :-------------------- | :-------------------- | 
| base64 | 文字列をbase64でエンコードする | echo hogehoge \| base64 |
| | 文字列をbase64をデコードする | echo aG9nZWhvZ2UK \| base64 -d |
| ハッシュ値 | ファイルのハッシュ値を取得する(MD5) | md5sum hogehoge.txt |
| | 任意の文字列のハッシュ値を取得する(MD5)(※改行あり) | echo "Hello World" \| md5sum |
| | 任意の文字列のハッシュ値を取得する(MD5)(※改行なし) | echo -n "Hello World" \| md5sum |
| | ファイルのハッシュ値を取得する(SHA256) | sha256sum hogehoge.txt |
| | 任意の文字列のハッシュ値を取得する(SHA256)(※改行あり) | echo "Hello World" \| sha256sum |
| | 任意の文字列のハッシュ値を取得する(SHA256)(※改行なし) | echo -n "Hello World" \| sha256sum |
| DNS | DMARCポリシーが設定されているかどうかを確認する | dig _dmarc.example.com txt |
| | DKIMが設定されているかどうかを確認する | dig セレクタ._domainkey.example.com txt |
| | namedプロセスを檻(/var/named/chroot)に入れて<br>本物のルートディレクトリを見えなくする仕組み。<br>サーバに不正侵入され、namedの権限を奪取されても、<br>被害を限定的にすることができる。 | chroot jail |
| Network | 接続先を指定してwhoisを実行する(1) | whois -h whois.nic.ad.jp <IPアドレス> |
| | 接続先を指定してwhoisを実行する(2) | whois -h whois.jprs.jp <ドメイン名> |
| | 経路制御表を表示する | netstat -r |
| | 経路制御表を表示する<br>(IPアドレスやサービス名の名前解決をせず数値で表示する) | netstat -rn |
| | 通過するルーターのIPアドレスを1つずつ知る。<br>IPの生存時間を1から順番に増やしながらUDPパケットを送信し、<br>ICMP時間超過メッセージを無理矢理返させる。<br>通過するルーターのIPアドレスを1つずつ知ることができる。<br>障害の発生時などに特に威力を発揮するプログラム。<br>https://ee.lbl.gov/ | traceroute <ドメイン名 または IPアドレス> |
| 共通 | サービスを再起動する | systemctl restart named-chroot |
| | 状態確認(root権限の有無を確認できる) | id <user> |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
| | | |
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
