- ドメイン
  - [JPRS whois(.jpの場合)](https://whois.jprs.jp/)
  - [InterNIC whois(.comや.netなどの場合)](https://lookup.icann.org/en)
  - [the information on root name servers](https://www.internic.net/zones/named.root)

- Network
  - [超初心者向けWiresharkの使い方](https://qiita.com/OtsukaTomoaki/items/eb22bc2b8869fcd81600)

- IPアドレス、AS番号
  - [JPNIC WHOIS Gateway](https://www.nic.ad.jp/ja/whois/ja-gateway.html)

- 一般的な調査
  - [aguse](https://www.aguse.jp/)
  - [httpbin.org](https://httpbin.org/#/)
    - HTTPリクエストをすると、いろいろなレスポンスを返してくれるWebサイトです。
    - リクエストの書き方が正しいか、きちんとHTTP通信を行えるものなのかをさらりと確認できます！
    - URLを少し変えるだけで、GETやPOSTをそれぞれ行えたり、終了コードを400や500にしたりすることもできます。
    - curlに限らず、HTTP/HTTPS通信するコードだけぬるっと試してみたい時におすすめのWebサービスです。

- マルウェア
  - [Virustotal](https://www.virustotal.com/gui/home/upload)
    - [Virustotal sign-in](https://www.virustotal.com/gui/sign-in)
    - [Virustotal API1](https://docs.virustotal.com/reference/overview)
    - [Virustotal API2](https://docs.virustotal.com/reference/url-info)
    - [70以上のウイルス対策エンジンで一括検査！ VirusTotalの信頼性と使い方](https://vpn-taizen.com/virustotal_reliability/)
  - [トレンドマイクロ 脅威データベース](https://www.trendmicro.com/vinfo/jp/threat-encyclopedia)
  - [URLhaus](https://urlhaus.abuse.ch/)

- Technique
  - [LOLBAS](https://lolbas-project.github.io/)
  - [GTFOBins](https://gtfobins.org/)

- URLカテゴリ
  - [PaloAlto Test A Site](https://urlfiltering.paloaltonetworks.com/)
  - [トレンドマイクロによるWebサイトの安全性の評価](https://global.sitesafety.trendmicro.com/?cc=jp)
    - [Webサイトの評価について](https://helpcenter.trendmicro.com/ja-jp/article/tmka-17340)
  - [詐欺サイトチェッカー](https://checker.sagiwall.jp/)
  - [SAGICHECK](https://sagicheck.jp/)

- 脆弱性
  - [CVE Program](https://www.cve.org/)
  - [Search Common Platform Enumerations (CPE)](https://nvd.nist.gov/products/cpe/search)
  - [NVD Dashboard](https://nvd.nist.gov/general/nvd-dashboard)
  - [Search Vulnerability Database](https://nvd.nist.gov/vuln/search)
  - [Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
  - [KEV Collider](https://www.runzero.com/kev-collider/)
  - [SSVC-Calculator](https://www.cisa.gov/ssvc-calculator)
  - [JVN](https://jvn.jp/)
  - [MyJVN にようこそ](https://jvndb.jvn.jp/apis/myjvn/index.html)
  - [JVN iPedia](https://jvndb.jvn.jp/)
  - [JVN 注意警戒情報サービス](https://jvndb.jvn.jp/alert/)
  - [CVSS計算ソフトウェア多国語版](https://jvndb.jvn.jp/cvss/) 
  - [CVEをサーチするツール](https://zenn.dev/nana/articles/29db73f84f144f)
  - [CVEdetails.com](https://www.cvedetails.com/)
  - [CVEdetails.com APIs](https://www.cvedetails.com/documentation/apis)
  - [VI-Engine](https://vi-engine.com/general-vieuser/login?redirect=%2Fgeneral-vieuser%2Fhome)
  - [Nessusとは(1)](https://www.networld.co.jp/product/tenable/pro_info/nessus-professional/)
  - [Nessusとは(2)](https://adengineer.internet.gmo/2023/12/09/nessus/)
  - [ネットワーク診断の現場から（netcat編・その1）](https://www.intellilink.co.jp/column/security/2015/070100.aspx)
  - [netcat](https://labex.io/ja/tutorials/wireshark-how-to-use-netcat-to-create-a-persistent-server-for-cybersecurity-testing-414963)
  - [Vulnrichment](https://github.com/cisagov/vulnrichment)(https://mnb.macnica.co.jp/2024/07/asm/priority.html)
  ```Vulnrichmentプロジェクトと呼ばれるものをCISAが開始しており、重要な脆弱性に関しては、SSVC運用時に必須となる攻撃の発生状況や自動化可否の状況などの情報が無償で提供されています。```

- 脆弱性評価・管理
    - [IPA 脆弱性対策関連情報](https://www.ipa.go.jp/security/vuln/scap/index.html)
    - [IPA 共通脆弱性評価システムCVSS v3概説](https://www.ipa.go.jp/security/vuln/scap/cvssv3.html)
    - [IPA「脆弱性診断内製化ガイド」公開](https://scan.netsecurity.ne.jp/article/2025/08/14/53424.html)
    - [4年ぶりの改訂となった「CVSS v4.0」‐脆弱性管理で抑えておくべきポイントは？](https://www.trendmicro.com/ja_jp/jp-security/23/k/securitytrend-20231122-02.html#4)
    - [CVSSバージョン4.0の変更点と活用可能性](https://www.pwc.com/jp/ja/knowledge/column/awareness-cyber-security/cvss-ver4.html)
    - [脆弱性対応におけるリスク評価手法のまとめ_ver1.1](https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2024/f55m8k0000003v30-att/f55m8k0000003v94.pdf)
    - [脆弱性管理の手引書_システム管理者編（Ver.1.0）公開版](https://www.nca.gr.jp/activity/pub_doc/2024/imgs_u/%E8%84%86%E5%BC%B1%E6%80%A7%E7%AE%A1%E7%90%86%E3%81%AE%E6%89%8B%E5%BC%95%E6%9B%B8_%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0%E7%AE%A1%E7%90%86%E8%80%85%E7%B7%A8%201.0%E7%89%88(%E5%85%AC%E9%96%8B%E7%89%88).pdf)

- 脆弱性評価指標の例
  - CVSS
    - CVSS は潜在的な危険度を示すもので、実際に悪用される可能性までは考慮されていない。
    - スコアに利用されるのは「攻撃経路」「複雑さ」「必要な特権」「ユーザーインタラクションの有無」「情報の CIA（機密性 完全性 可用性）への影響」といったパラメータである。
    - 攻撃が発見者の PoC だけなのか、実際に攻撃が発生しているのか、必要な条件に適合する業界やシステムといった要素は含まれない。

  - EPSS（Exploit Prediction Scoring System）
    - CVSS の課題点を補うものとして、ソフトウェアの脆弱性が悪用される可能性（確率）をデータ駆動型で推定するもので、攻撃の可能性を指標化する。
    - 指標は 0 から 1 の間で 1 がもっとも危険ということになる。逆に言えば、CVSS で考慮されるようなシナリオは含まれない。

  - KEVカタログ
    - CISA が公開しているもので、実際に攻撃が発生しており即応が求められる脆弱性のカタログである。
    - EPSS でスコアが高いものは KEVカタログにも掲載される脆弱性が多い。

- CVSS と EPSS 双方の組み合わせによる効果
  - CVSS が 7 以上の脆弱性について、実際に攻撃が発生したものは 6.1 ％程度という統計が EPSS の論文で出されている。
  - EPSS や KEVカタログの情報を組み合わせることでより効果的な脆弱性対応が可能になる。

---

- 脆弱性診断

[【セキュリティ診断結果報告書 (Webアプリケーション診断)】※サンプル](https://www.digicert.com/content/dam/digicert/jp/pdfs/sample/webapp-or-report-sample.pdf)

[【window.alert】※javascript構文](https://developer.mozilla.org/ja/docs/Web/API/Window/alert)

---
- ZAP

  - ZAPのインストールから起動まで(Ubuntu 24.04 LTS)
    - ```java --version```でJAVAの存在確認をする(8以上が入っていたらOK)
      - 入っていなければ、```sudo apt install default-jre```でインストール

    - プロジェクトのリンクから"Linux Package"をインストール 
      - ```$ tar xvfz ```でgzファイルを解凍
      - ```zap.sh```を起動する

    - [参考1](https://www.a-frontier.jp/technology/security06/)

    - [参考2](https://qiita.com/deBroglieeeen/items/cb35eadaa4cf4d2cef3f)

  - ZAP のローカルプロキシポート番号を変更する（GUI）
    - オプション画面を開く
      - メニュー
        - Tools
          - Options
            - ネットワーク
              - ローカルサーバ
    - 変更後、ZAPを再起動する(再起動後のウィンドウ左下で変更後のポート番号を確認できる)
---
- Burp Suite

[Burp Suiteの初期設定](https://hwdream.com/burp_suite/#toc4)

Burp Suiteをプロキシとして機能させるためには、「Burp Suite側の設定」と「ブラウザ側の設定」の2つが必要です。
ここでは、最も重要な証明書のインストールについて解説します。

1. Burp Suiteを起動し、「Proxy」タブ > 「Proxy Settings」サブタブを開きます。
    
2. 「Proxy Listeners」セクションで、デフォルトで127.0.0.1:8080が設定されていることを確認します。これは「自分のPC（127.0.0.1）の8080番ポートで通信を待ち受ける」という意味です。

3. Burp Suiteのプロキシが起動した状態で、ブラウザのアドレスバーに 127.0.0.1:8080 と入力してアクセスします。

4. 画面右上の「CA Certificate」をクリックし、証明書ファイル（cacert.der）をダウンロード。

5. ダウンロードした証明書を、お使いのブラウザやOSの指示に従ってインポート（インストール）します。この際、「この証明書を信頼する」といった設定を有効にしてください。

---

[Firefoxへ証明書ファイルをインポートするには](https://jp.globalsign.com/support/ssl/config/cert-import-firefox.html)

ブラウザによって表記は少し違うけれど、Chrome / Firefox / Edge / Safari すべてで CA として信頼させるのが正しい流れ。
選択肢	何を意味するか	Burp の証明書に適切？
あなたの証明書	個人用のクライアント証明書	❌
認証の決定	証明書の信頼レベル設定	❌（後工程）
個人証明書	クライアント認証用	❌
サーバ証明書	Web サーバが使う証明書	❌
認証局証明書	CA として信頼する証明書	⭕ 正解

Edge
1. Edge で Burp の証明書をダウンロード
Edge を開く
アドレスバーに http://burp と入力
「CA Certificate」をクリックして cacert.der を保存

2. Edge の証明書設定を開く
Edge の右上「…」→ 設定
左メニューから プライバシー、検索、サービス
下の方へスクロールして
[セキュリティ] → [証明書の管理] をクリック
→ Windows の証明書管理ツール（certmgr.msc）が開く

3. Windows 証明書ストアにインポート
「信頼されたルート証明機関」
→「証明書」を選択
右クリック → すべてのタスク → インポート
先ほどの cacert.der を選択
「証明書ストアを自動選択」ではなく
「信頼されたルート証明機関」 を明示的に選ぶ
完了

✔ Edge のポイント
Edge は Windows の証明書ストアを使う
インポート先は 「信頼されたルート証明機関」
つまり CA 証明書として登録するのが正しい

Chrome
1. Chrome で Burp の証明書をダウンロード
Chrome を開く
http://burp にアクセス
「CA Certificate」をクリックして cacert.der を保存

2. Chrome の証明書設定を開く
Chrome の右上「︙」→ 設定
左メニューから プライバシーとセキュリティ
セキュリティ を選択
下の方にある 「証明書の管理」 をクリック
→ Windows の証明書管理ツールが開く

3. Windows 証明書ストアにインポート
Edge と同じ：
「信頼されたルート証明機関」
→「証明書」
→右クリック → インポート
→ cacert.der を選択
→ 完了

✔ Chrome のポイント
Chrome も Windows の証明書ストアを使う
インポート先は 「信頼されたルート証明機関」
つまり CA 証明書として登録するのが正しい

🔍 Edge / Chrome 共通の注意点
■ 1. 「個人証明書」や「サーバ証明書」に入れてはいけない
Burp の証明書は CA（認証局） なので、
個人証明書やサーバ証明書に入れると動作しない。

■ 2. インポート後はブラウザ再起動が必要
特に HTTPS インターセプトが有効にならない場合は
Edge / Chrome を再起動すると反映される。

---

[Webアプリケーションセキュリティの検証のためのローカルプロキシツール（Burp Suite）の利用](https://www.anet.co.jp/security/engineer_blog/webburp_suite.html)

[HTTP通信を止めて書き換えるBurp Suite入門](https://dev.classmethod.jp/articles/burp-suite-getting-started/)

[セキュリティ診断 リクエスト数の考え方](https://www.anet.co.jp/security/security_column/request.html)

---

- OSINT
  - [SHODAN](https://www.shodan.io/)
一般的なWeb検索（Googleなどを用いて検索）ではヒットしないような、インターネットに接続されているデバイスを検索できる検索エンジンです。
公開されているサーバやIoT機器のポート番号やIPアドレス、位置情報などを収集しています。脆弱性情報やアクセス制御の確認などに用いることができます。
  - [Maltego](https://www.maltego.com/)
データの関連付けとビジュアル分析を行うツールで、
人物、グループ、組織、Webサイト、インターネットインフラ、社会ネットワークなどの関連性を視覚的にマッピングできます。
複雑な関連性の可視化ができるため、情報を結びつけた全体像を理解するうえで役立ちます。

- メール
  - [SPFレコードチェッカーツール](https://powerdmarc.com/ja/spf-record-lookup/)
  - [DKIMチェッカーツール](https://powerdmarc.com/ja/dkim-record-lookup/)
    - [DKIMセレクターとは何ですか？](https://www.skysnag.com/ja/blog/what-is-dkim-selector-and-how-does-it-work/)
  - [DMARCチェッカーツール](https://powerdmarc.com/ja/dmarc-record-checker/)
  - [BIMIチェッカーツール](https://powerdmarc.com/ja/free-bimi-record-lookup/)

- アーカイブ
  - [INTERNET ARCHIVE WAYBACK MACHINE]( https://archive.org/)

- Google Dorks（Google検索の高度なコマンド利用）
  - [Google Hacking Database](https://www.exploit-db.com/google-hacking-database)
    - Googleが提供している検索機能は高度なコマンドを組み合わせることで、通常の検索では得られない詳細な情報や特定のデータを効率的に抽出できます。
そのような検索機能の使い方は「Google Dorks」と呼ばれており、インデックスされた情報が検索結果に表示されます。
この機能を利用することで自組織が公開すべきでない情報を誤って公開していないかを確認できます。
    - Googleハッキング手法: キーワード、ファイル形式、サイトタイプを組み合わせる – 文書内の情報を取得するには、特定のキーワード（例：budget、revenue）、ファイル形式（csv、xlsx）とサイトタイプを組み合わせます。例：```file type: csv site:za budget``` 結果を得るには、記載順を守ることが大切です。
  - [「Google Hacking（グーグル ハッキング）」とは](https://atmarkit.itmedia.co.jp/ait/articles/1605/20/news026.html)
  - [Google Hacking Database – ハック向けGoogleキーワード集](https://web.archive.org/web/20150524142458/http://developer.cybozu.co.jp/akky/2007/03/google-hacking-database/)
  - [Google Dorks（Google検索の高度なコマンド利用）](https://www.wallarm.com/jp/what/google-dork-concepts-and-commands)
  - [Google Hack](https://www.wallarm.com/what/what-is-a-google-hack)
  - [Google Dorksを使った脆弱なサービスの検索方法－１](https://infoshield.co.jp/blog/security-news/20200213-699/)
  - [Google Dorksを使った脆弱なサービスの検索方法－２](https://infoshield.co.jp/blog/security-news/20200221-701/)

  - 演算子の例
      - ```cache:``` 特定のWebページのGoogleによるキャッシュバージョンを表示
      - ```filetype:``` 特定のファイル形式のドキュメントを表示
      - ```imagesize:``` 特定サイズの画像を表示
      - ```site:``` 特定のWebサイト限定で表示
      - ```inurl:``` URL内に特定の単語が含まれるページを表示
      - ```intitle:``` ページのタイトルに特定の単語が含まれるウェブページを表示

  - 単独指定の例
      - URLの一部に特定の単語が含まれるページを表示する
        - ```inurl:/global-protect```

      - ページのタイトルに特定の単語が含まれるウェブページを表示する
        - ```intitle:能動的サイバー防御```
        - ```intitle:GlobalProtect Portal```

  - 複数指定の例
      - Webサイトのドメイン + URLの特定の単語を指定する
        - ```site:github.com inurl: exam```
「inurl:」は、URLに「exam」が含まれているかだけを見ている。Webページ本文内に「exam」があっても、「exam」がURLに含まれていなければヒットしない。

      - Webサイトのドメイン + Webページの本文やタイトルを指定する
        - ```site:github.com exam``` 
        - ```site:fortinet.com Pythonコード```
        - ```site:qiita.com Maltego```
        - ```site:go.jp 能動的サイバー防御```

     - Webサイトのドメイン + URLの特定の単語を指定する + Webページの本文やタイトルを指定する
        - ```site:github.com inurl:exam exam``` URLにexamを含み、かつページ内にもexamがあるものを探す。

     - Webサイトのドメイン + タイトルの特定の単語を指定する + Webページの本文やタイトルを指定する
        - ```site:github.com intitle:exam exam``` タイトルにexamを含み、かつページ内にもexamがあるものを探す。

     - ファイルの拡張子 + 本文中の特定の単語を指定する(完全一致) 
        - ```filetype:pdf "能動的サイバー防御"```  拡張子が `.pdf` のファイル、かつPDFファイルの本文・タイトルに「能動的サイバー防御」を含むものを探す。

     - 特定のWebサイト + ファイルの拡張子 + 本文中の特定の単語を指定する(完全一致) 
        - ```site:go.jp filetype:pdf "能動的サイバー防御"``` 日本政府関連サイト（*.go.jp）に限定して検索する。
        - ```site:mod.go.jp filetype:pdf "能動的サイバー防御"``` 防衛省関連サイト（*.mod.go.jp）に限定して検索する。

     - 特定のサブドメインを除外する場合
        - ```site:mod.go.jp -site:nids.mod.go.jp filetype:pdf "能動的サイバー防御"``` 上記条件から防衛研究所関連サイト（nids.mod.go.jp）を除外して検索する。

     - 複数のサブドメインを対象にしたい場合
        - ```site:nisc.go.jp OR site:mod.go.jp filetype:pdf "能動的サイバー防御"``` (nisc.go.jp)と(mod.go.jp)をOR演算子で連結して複数のサブドメインを対象とする。

     - ページの公開日を指定したい場合
        - ```site:mod.go.jp "能動的サイバー防御" after:2025-01-01``` 2025年1月1日以降に公開・更新されたページ
        - ```site:mod.go.jp "能動的サイバー防御" after:2025-01-01 before:2025-08-01``` 2025年1月1日から2025年7月31日に公開・更新されたページ
          - Google検索の after: 演算子は、単に年号(例:after:2025)を指定するだけでなく、日付形式(例:after:2025-01-01)を指定することで精度が上がる。

     - GHDBより
        - ```intext:GlobalProtect Portal inurl:/global-protect intitle:GlobalProtect Portal```

- MITRE ATT&CK
  - [MITRE ATT&CK](https://attack.mitre.org/)
  - [MITRE ATLASとは何か？：概要編](https://www.trendmicro.com/ja_jp/jp-security/25/b/expertview-20250228-01.html)

- FedRAMP
  - [FedRAMP](https://www.trendmicro.com/ja_jp/jp-security/23/k/securitytrend-20231130-01.html#1)

- 生成AI関連
  - [日本ネットワークセキュリティ協会(JNSA) 生成AIを利用する上でのセキュリティ成熟度モデル 公式GitHub](https://github.com/JNSA-AISecurityWG/Generative_AI_Doc)
  - [IPA AIセーフティに関するレッドチーミング手法ガイド](https://aisi.go.jp/effort/effort_framework/guide_to_red_teaming_methodology_on_ai_safety/)
  - [仕様駆動開発（Spec Driven Development; SDD）1](https://forest.watch.impress.co.jp/docs/serial/aidev/2071380.html)
  - [仕様駆動開発（Spec Driven Development; SDD）2](https://tech.algomatic.jp/entry/2025/09/22/143931)

- SOC2
  - [サービスの統制を保証する「SOC2」の概要をざっくりまとめてみた](https://dev.classmethod.jp/articles/soc2_overview/)

- 経産省
  - [経産省「サプライチェーン強化に向けたセキュリティ対策評価制度構築に向けた中間取りまとめ」公表](https://scan.netsecurity.ne.jp/article/2025/04/28/52761.html)
  - https://www.meti.go.jp/press/2025/04/20250414002/20250414002.html
  - https://www.meti.go.jp/press/2025/04/20250414002/20250414002-1.pdf

- NIST
  - [NIST Special Publication 800-37 Revision 2](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/NIST.SP.800-37r2_JA.pdf)
  - [NIST Special Publication 800-53 Revision 5](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/begoj9000000bbdx.pdf)
  - [NIST Special Publication 800-53B](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/begoj9000000bbez.pdf)
  - [CSF2.0](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/begoj9000000d400.pdf)
  - [サイバー・フィジカル・セキュリティ対策 フレームワーク（案）](https://www.meti.go.jp/shingikai/mono_info_service/sangyo_cyber/wg_seido/pdf/004_06_00.pdf)

- NIST SP 800-53 の概要
  - 目的:
    - 情報システムをより安全にし、効果的にリスク管理を行うことを目的としています。﻿
  - 対象:
    - 米国連邦政府機関、民間企業、国際組織など、情報システムを扱うあらゆる組織が対象となります。﻿
  - 内容:
    - セキュリティ管理策とプライバシー管理策の2つの側面から構成されています。﻿
  - 改訂版:
    - 現在、最新版はRevision 5です。﻿
  - 活用:
    - 米国政府機関では、連邦情報セキュリティ管理法（FISMA）に基づき、NIST SP 800-53の遵守が義務付けられています。また、民間企業や国際組織でも、セキュリティ対策のフレームワークとして広く活用されています。

- NIST SP 800-53 の主な内容
  - セキュリティ管理策:
    - アクセス制御、メディアの保護、インシデント対応、システムおよび情報の完全性など、多岐にわたるセキュリティ対策が規定されています。﻿
  - プライバシー管理策:
    - 個人情報の公正な運用に関する原則（Fair Information Practice Principles）に基づき、プライバシー保護のための管理策が定められています。﻿
  - ファミリー:
    - 管理策は20のファミリーに分類され、それぞれに複数の管理策が含まれています。﻿
  - ベースライン管理策:
    - 情報システムの重要度（高、中、低）に応じて、必須となる管理策がベースラインとして規定されています。﻿

- NIST SP 800-53 と関連文書
  - NIST SP 800-171:
    - NIST SP 800-53を基に、民間企業やサプライチェーン向けに要件を抽出したものです。﻿
  - NIST SP 800-161:
    - サプライチェーンのリスクマネジメントに関する管理策が規定されています。﻿

- NIST関連記事
  - [NIST サイバーセキュリティフレームワーク 2.0を解説｜約10年ぶりの大幅改訂、押さえるべき要点とは？](https://www.nri-secure.co.jp/blog/nist-cybersecurity-framework-2.0)
  - [ソフトウェア協会、NISTのセキュアソフトウェア開発フレームワーク日本語翻訳版を公開](https://japan.zdnet.com/article/35235311/)
  - [NIST（米国標準技術研究所）とセキュリティ（その２）～NIST SP800-53の概要～](https://www.intellilink.co.jp/column/security/2019/091100.aspx)
  - [The Ultimate Guide to NIST SP 800-53](https://hyperproof.io/nist-800-53/)
  - [NIST SP 800-53とは？　解説と対策](https://www.manageengine.jp/solutions/nist_publications/nist_SP800-53/lp/)
  - [【解説】NIST サイバーセキュリティフレームワークの実践的な使い方](https://www.nri-secure.co.jp/blog/nist-cybersecurity-framework)
  - [ゼロトラスト導入指南書 〜情報系・制御系システムへのゼロトラスト導入〜](https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2021/ngi93u0000002klo-att/000092243.pdf)
    - (7.2 境界型防御とゼロトラストの組み合わせ)
    - (図7-1 サイバーセキュリティフレームワークへの防御機能の落とし込み)

- CRYPTREC
  - [CRYPTREC](https://www.cryptrec.go.jp/)
  - [電子政府における調達のために参照すべき暗号のリスト(CRYPTREC暗号リスト)](https://www.cryptrec.go.jp/list/cryptrec-ls-0001-2022r1.pdf)
  - ブロック暗号
    - 固定長のビット列ごとにまとめて暗号化する仕組み。
    - 実際に暗号化対象となる平文の長さは異なるため、任意の平文を暗号化するためには、ブロック暗号を繰り返し適用することで暗号化を行う。
    - ブロック暗号を用いてどのように暗号文を得るのかの方法を定めたものが「暗号利用モード」。
    - 実際にプログラム上などで暗号方式を指定する際には、仮にAESであれば「AES-128-CBC」といった形で指定。最後の「CBC」が暗号利用モードの指定となる。
    - ブロック暗号の暗号利用モードには、この設問で問われているCTRの他にも、ECB、CBC、CFB、OFBなどがある。
      - `ECB（Electronic CodeBook）` 平文ブロックごとに暗号化したものを、そのままを暗号文ブロックとする（解析される危険性があるため非推奨）
      - `CBC（Cipher Block Chaining）` ひとつ前の暗号文ブロックと平文ブロックの排他的論理和をとり、排他的論理和の値に暗号化を行って暗号文ブロックを得る
      - `CFB（Cipher FeedBack）` ひとつ前の暗号文ブロックをさらに暗号化し、それと平文ブロックの排他的論理和を行って暗号文ブロックを得る
      - `OFB（Output FeedBack）` 暗号アルゴリズムの出力と平文ブロックの排他的論理和を行って暗号文ブロックを得る
      - `CTR（CounTeR）` 1ずつ増加していくカウンタを利用した鍵ストリームと、平文ブロックの排他的論理和をとって暗号文ブロックを得る
  - 前方秘匿性
    - 暗号化鍵の共有に使われている秘密鍵が漏えいしたとしても、過去に暗号化された通信データは解読されないという鍵交換プロトコルに求められる性質。
    - 暗号通信において暗号鍵の元となる情報を共有する場合に、送信側は受信側の公開鍵で暗号化して送信し、受信側で秘密鍵で送って鍵を共有する方式を考えると、
    - 秘密鍵が漏えいした際に過去の通信データより暗号通信に使われた鍵を割り出すことができ、過去の通信データが解読されてしまうおそれがある。
    - 公開鍵暗号でなくても長期的に同じ鍵ペアを使う場合も同様。
    - 過去のデータの安全性が脅かされることになるため、鍵交換には前方秘匿性を有するプロトコルを使用するのが推奨される。
    - 前方秘匿性をもつ鍵交換プロトコルには以下の2点が要求される。
      - データを暗号するための鍵から別の鍵を生成しない
      - 暗号鍵の基となる情報は一度だけの使い捨てとする
    - 実際に2014年にはOPEN SSLの脆弱性を突いて秘密鍵が漏えいし得るバグ「ハートブリード」が確認されたため、前方秘匿性が強く求められるようになっている。
    - その流れを受けて、TLS1.3で使用できる鍵交換プロトコルは、前方秘匿性を有するDHE（ディフィー・ヘルマン鍵共有・一時的）とECDHE（楕円曲線ディフィー・ヘルマン鍵共有・一時的）に限定されている。

  - AES(Advanced Encryption Standard)
    - アメリカ合衆国の次世代暗号方式として規格化された【共通鍵暗号方式】
    - 暗号化に用いるブロック長は128ビット，使用する鍵の長さは128/192/256ビットから選択が可能となっている
    - 段数(ラウンド数)は鍵長によって10段、12段、14段と3種類に変化する
    - 2022年現在、WPA2やTLSの暗号化方式として標準的に使われている
    - AESは、ブロックと呼ばれる固定長のデータを単位として暗号化を行う「ブロック暗号」に分類される
    - ブロック長は常に128ビット、使用する鍵の長さは128/192/256ビットから選択可能

  - ハッシュ関数には解読攻撃への耐性を得るための次の特性が必須となる
    - 衝突発見困難性（強衝突耐性）
      - ハッシュ値が一致する、すなわち、hash(M1)＝hash(M2)となるようなメッセージM1とM2を探索することが困難であること。
      - 衝突発見困難性とは，ハッシュ値が一致する二つの元のメッセージの発見に要する計算量が大きいことによる，発見の困難性のことである。

    - 第二原像計算困難性（弱衝突耐性）
      - 既知のメッセージM1に対するハッシュ値が与えられた時に、ハッシュ値が一致する、すなわち、hash(M1)＝hash(M2)となるようなメッセージM2を探索することが困難であること。

    - 原像計算困難性
      - ハッシュ値から元の入力値を探すことが困難であること、すなわち、hash(M)から元のメッセージMを探索することが困難であること。
      - ハッシュ値が与えられたときに，元のメッセージの発見に要する計算量が大きいことによる，発見の困難性のことである。

- 暗号鍵管理
  - [CRYPTREC 暗号鍵管理システム設計指針（基本編）ドラフト版（2019.7.12 版）](https://www.cryptrec.go.jp/report/archives/cryptrec-gl-3002-0.0.pdf)
  - [NIST cryptographic Key Management System (CKMS)](https://csrc.nist.gov/glossary/term/cryptographic_key_management_system)
  - [IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理ガイドライン](https://www.ipa.go.jp/security/crypto/guideline/ckms.html)
  - [IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理システム設計指針（基本編）Ver.1](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3002-1.0.pdf)
  - [IPA CKMS（Cryptographic Key Management System）関連 CKMS設計指針（基本編）チェックシート](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3002-1.0-checksheets.pdf)
  - [IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理ガイダンス ～暗号鍵管理システム設計指針の理解を助ける副読本～ Ver.1](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3004-1.0.pdf)

- データ
  - [AkaRank Web サイトランキング](https://www.akamai.com/ja/security-research/akarank)

- ダークウェブ
  - [NICTER Blog](https://blog.nicter.jp/)

- アプリケーション
  - [JPCERT/CC 公式GitHub](https://github.com/JPCERTCC)

- サーバ証明書
  - [Let's Encrypt](https://letsencrypt.org/ja/)
  - [HTTPSの普及と証明書の無料発行に寄与--「Let's Encrypt」の軌跡](https://japan.zdnet.com/article/35235355/)
  - [Let's Encryptは最短6日間、加速するサーバー証明書有効期間の短期化](https://xtech.nikkei.com/atcl/nxt/column/18/00001/10361/)
  - [世界最大の認証局Let's EncryptがOCSPサポート停止、企業ユーザーにも影響](https://xtech.nikkei.com/atcl/nxt/column/18/02958/092600001/?i_cid=nbpnxt_sied_blogcard)
  - [サーバー証明書はOCSPサポート停止後どうなる、Let's Encryptの別の狙い指摘する声](https://xtech.nikkei.com/atcl/nxt/column/18/02958/092700002/)
  - [OV証明書とEV証明書の見分け方](https://qiita.com/hisato_imanishi/items/0aed2c3f5f87c1848d34)
  - [DV証明書/OV証明書/EV証明書の確認方法](https://qiita.com/testnin2/items/51697ad87f896f154a80)
  - [DV、OV、EVの各 SSL証明書の違いとは？](https://www.digicert.com/jp/difference-between-dv-ov-and-ev-ssl-certificates)

- パスキー、パスワードレス、FIDO認証
  - [パスキー管理の注意点：変更も削除もあなたの手で--実はけっこう複雑な仕組みとは - (page 3)](https://japan.zdnet.com/article/35236443/3/)
  - [FIDO認証を回避するダウングレード攻撃手法、プルーフポイントが危険性を指摘](https://japan.zdnet.com/article/35236693/)
    - 特定のFIDOベースの認証実装がダウングレード攻撃に対して脆弱（ぜいじゃく）である可能性
      - 「Windows」上で「Safari」ブラウザーを使用する場合は、「Microsoft Entra ID」によるパスキー（FIDO2）認証がサポートされていない。
      - 「ChromeOS」でも「Chrome」以外の主要ブラウザーではMicrosoft Entra IDのFIDO2認証がサポートされていない。
      - FIDO以外の代替認証方法が用意されていることを前提とする。
      - 標的（被害者）に、メールやショートメッセージ（SMS）、OAuth同意リクエストなどを通じてフィッシングサイトなどへのリンクを送り付ける。
      - 被害者がリンクをクリックすると、上述のフィッシュレットによって被害者に認証エラーのメッセージが表示され、別の方法を選択するよう促される。
      - 被害者が攻撃者の用意するインターフェースを介して認証を行うと、攻撃者が通常の中間者攻撃と同様に認証情報やセッションクッキーを傍受したり閲覧したりできるという。
