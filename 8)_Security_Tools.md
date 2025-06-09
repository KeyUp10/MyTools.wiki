# Webベース

[Virustotal](https://www.virustotal.com/gui/home/upload)

[Virustotal sign-in](https://www.virustotal.com/gui/sign-in)

[Virustotal API1](https://docs.virustotal.com/reference/overview)

[Virustotal API2](https://docs.virustotal.com/reference/url-info)

[トレンドマイクロ 脅威データベース](https://www.trendmicro.com/vinfo/jp/threat-encyclopedia)

[URLhaus](https://urlhaus.abuse.ch/)

[LOLBAS](https://lolbas-project.github.io/)

[SHODAN](https://www.shodan.io/)

一般的なWeb検索（Googleなどを用いて検索）ではヒットしないような、インターネットに接続されているデバイスを検索できる検索エンジンです。
公開されているサーバやIoT機器のポート番号やIPアドレス、位置情報などを収集しています。脆弱性情報やアクセス制御の確認などに用いることができます。

[Maltego](https://www.maltego.com/)

データの関連付けとビジュアル分析を行うツールで、
人物、グループ、組織、Webサイト、インターネットインフラ、社会ネットワークなどの関連性を視覚的にマッピングできます。
複雑な関連性の可視化ができるため、情報を結びつけた全体像を理解するうえで役立ちます。

[SPFレコードチェッカーツール](https://powerdmarc.com/ja/spf-record-lookup/)

[DKIMチェッカーツール](https://powerdmarc.com/ja/dkim-record-lookup/)
[DKIMセレクターとは何ですか？](https://www.skysnag.com/ja/blog/what-is-dkim-selector-and-how-does-it-work/)

[DMARCチェッカーツール](https://powerdmarc.com/ja/dmarc-record-checker/)

[BIMIチェッカーツール](https://powerdmarc.com/ja/free-bimi-record-lookup/)

[INTERNET ARCHIVE WAYBACK MACHINE]( https://archive.org/)

# Google Dorks（Google検索の高度なコマンド利用）

[Google Hacking Database](https://www.exploit-db.com/google-hacking-database)

[「Google Hacking（グーグル ハッキング）」とは](https://atmarkit.itmedia.co.jp/ait/articles/1605/20/news026.html)

[Google Hacking Database – ハック向けGoogleキーワード集](https://web.archive.org/web/20150524142458/http://developer.cybozu.co.jp/akky/2007/03/google-hacking-database/)

[Google Dorks（Google検索の高度なコマンド利用）](https://www.wallarm.com/jp/what/google-dork-concepts-and-commands)

[Google Hack](https://www.wallarm.com/what/what-is-a-google-hack)

Googleが提供している検索機能は高度なコマンドを組み合わせることで、通常の検索では得られない詳細な情報や特定のデータを効率的に抽出できます。
そのような検索機能の使い方は「Google Dorks」と呼ばれており、インデックスされた情報が検索結果に表示されます。
この機能を利用することで自組織が公開すべきでない情報を誤って公開していないかを確認できます。

cache:		特定のWebページのGoogleによるキャッシュバージョンを表示

filetype:	特定のファイル形式のドキュメントを表示

imagesize:	特定サイズの画像を表示

site:		特定のWebサイト限定で表示

inurl:		URL内に特定の単語が含まれるページを表示

intitle:	ページのタイトルに特定の単語が含まれるウェブページを表示

Googleハッキング手法
キーワード、ファイル形式、サイトタイプを組み合わせる – 文書内の情報を取得するには、特定のキーワード（例：budget、revenue）、ファイル形式（csv、xlsx）とサイトタイプを組み合わせます。例：[file type: csv site:za budget]。結果を得るには、記載順を守ることが大切です。

[Google Dorksを使った脆弱なサービスの検索方法－１](https://infoshield.co.jp/blog/security-news/20200213-699/)

[Google Dorksを使った脆弱なサービスの検索方法－２](https://infoshield.co.jp/blog/security-news/20200221-701/)

intext:GlobalProtect Portal inurl:/global-protect intitle:GlobalProtect Portal

intitle: GlobalProtect Portal

site:github.com exam

site:fortinet.com Pythonコード

site:qiita.com Maltego

filetype:PDF inurl: 能動的サイバー防御

site: go.jp 能動的サイバー防御

inurl: 能動的サイバー防御

intitle: 能動的サイバー防御

site: go.jp 能動的サイバー防御 after:2025

# フレームワーク
[MITRE ATT&CK](https://attack.mitre.org/)

[MITRE ATLASとは何か？：概要編](https://www.trendmicro.com/ja_jp/jp-security/25/b/expertview-20250228-01.html)

[FedRAMP](https://www.trendmicro.com/ja_jp/jp-security/23/k/securitytrend-20231130-01.html#1)

[NIST サイバーセキュリティフレームワーク 2.0を解説｜約10年ぶりの大幅改訂、押さえるべき要点とは？](https://www.nri-secure.co.jp/blog/nist-cybersecurity-framework-2.0)

[日本ネットワークセキュリティ協会(JNSA) 生成AIを利用する上でのセキュリティ成熟度モデル 公式GitHub](https://github.com/JNSA-AISecurityWG/Generative_AI_Doc)

[IPA AIセーフティに関するレッドチーミング手法ガイド](https://aisi.go.jp/effort/effort_framework/guide_to_red_teaming_methodology_on_ai_safety/)

[サービスの統制を保証する「SOC2」の概要をざっくりまとめてみた](https://dev.classmethod.jp/articles/soc2_overview/)

[経産省「サプライチェーン強化に向けたセキュリティ対策評価制度構築に向けた中間取りまとめ」公表](https://scan.netsecurity.ne.jp/article/2025/04/28/52761.html)

https://www.meti.go.jp/press/2025/04/20250414002/20250414002.html

https://www.meti.go.jp/press/2025/04/20250414002/20250414002-1.pdf

# 暗号鍵管理
[CRYPTREC 暗号鍵管理システム設計指針（基本編）ドラフト版（2019.7.12 版）](https://www.cryptrec.go.jp/report/archives/cryptrec-gl-3002-0.0.pdf)

[NIST cryptographic Key Management System (CKMS)](https://csrc.nist.gov/glossary/term/cryptographic_key_management_system)

[IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理ガイドライン](https://www.ipa.go.jp/security/crypto/guideline/ckms.html)

[IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理システム設計指針（基本編）Ver.1](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3002-1.0.pdf)

[IPA CKMS（Cryptographic Key Management System）関連 CKMS設計指針（基本編）チェックシート](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3002-1.0-checksheets.pdf)

[IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理ガイダンス ～暗号鍵管理システム設計指針の理解を助ける副読本～ Ver.1](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3004-1.0.pdf)

# 脆弱性評価・管理
[IPA 脆弱性対策関連情報](https://www.ipa.go.jp/security/vuln/scap/index.html)

[IPA 共通脆弱性評価システムCVSS v3概説](https://www.ipa.go.jp/security/vuln/scap/cvssv3.html)

[4年ぶりの改訂となった「CVSS v4.0」‐脆弱性管理で抑えておくべきポイントは？](https://www.trendmicro.com/ja_jp/jp-security/23/k/securitytrend-20231122-02.html#4)

[CVSSバージョン4.0の変更点と活用可能性](https://www.pwc.com/jp/ja/knowledge/column/awareness-cyber-security/cvss-ver4.html)

[脆弱性対応におけるリスク評価手法のまとめ_ver1.1](https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2024/f55m8k0000003v30-att/f55m8k0000003v94.pdf)

[CVE Program](https://www.cve.org/)

[Search Vulnerability Database](https://nvd.nist.gov/vuln/search)

[Search Common Platform Enumerations (CPE)](https://nvd.nist.gov/products/cpe/search)

[NVD Dashboard](https://nvd.nist.gov/general/nvd-dashboard)

[JVN](https://jvn.jp/)

[JVN iPedia](https://jvndb.jvn.jp/)

[JVN 注意警戒情報サービス](https://jvndb.jvn.jp/alert/)

[MyJVN にようこそ](https://jvndb.jvn.jp/apis/myjvn/index.html)

[CVSS計算ソフトウェア多国語版](https://jvndb.jvn.jp/cvss/) (https://jvndb.jvn.jp/cvss/ja/v31.html#CVSS:3.1/【AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:L/A:N】)

[Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)

[CVEdetails.com](https://www.cvedetails.com/)

[CVEdetails.com APIs](https://www.cvedetails.com/documentation/apis)

[VI-Engine](https://vi-engine.com/general-vieuser/login?redirect=%2Fgeneral-vieuser%2Fhome)

[CVEをサーチするツール](https://zenn.dev/nana/articles/29db73f84f144f)

# Splunk
### 概要
[Splunk技術コンテンツのご紹介](https://licensecounter.jp/engineer-voice/blog/articles/20200116_splunk_1.html)

[Splunkを体験してみよう！](https://licensecounter.jp/engineer-voice/blog/articles/20191004_splunk.html)

[はじめてのSplunk その1：サーチ言語(SPL)とは？](https://licensecounter.jp/engineer-voice/blog/articles/20200116_splunk_1spl.html)

[はじめてのSplunk その2：データを検索してみる](https://licensecounter.jp/engineer-voice/blog/articles/20200116_splunk_2.html)

[はじめてのSplunk その3：フィールドを抽出する](https://licensecounter.jp/engineer-voice/blog/articles/20200116_splunk_3.html)

[はじめてのSplunk その5：Splunk Appsとは](https://licensecounter.jp/engineer-voice/blog/articles/20200116_splunk_5splunk_apps.html)

[Splunk Dashboard Studioのソースコードについて改めて整理してみた](https://qiita.com/ykoe/items/474f34e282ef860cf700)

[デプロイメントサーバークラスターによってフォワーダー管理の可用性向上！ダッシュボードスタジオでより柔軟なカスタマイズが可能になりました。](https://www.macnica.co.jp/public-relations/news/2024/144978/)

[Splunkにおけるダッシュボードの機能比較](https://jpn.nec.com/cybersecurity/blog/250307/index.html)

### ダッシュボード作成
[はじめてのSplunk その4：ダッシュボードを作ってみる](https://licensecounter.jp/engineer-voice/blog/articles/20200116_splunk_4.html)

[Splunk ダッシュボードの作成](https://docs.sophos.com/esg/sls/help/ja-jp/managingAlerts/exportAlerts/KB0010046-Creating_a_Splunk_Dashboard/index.html)

[使い勝手の良いSplunkダッシュボードの作り方](https://techblog.zozo.com/entry/splunk-easy-to-use-dashboard)

### トラブルシュート
[splunkにデータが取り込まれない時のトラブルシュートtips](https://qiita.com/bashi100kmrun/items/a962dbbc6e782f6921e3)

### 公式
[ダッシュボード設計：ベストプラクティスをもとに作成を始める(パート1)](https://www.splunk.com/ja_jp/blog/tips-and-tricks/dashboard-design-getting-started-with-best-practices-part-1.html)

[Dashboard Studio：ダッシュボードのカスタマイズが簡単に](https://www.splunk.com/ja_jp/blog/platform/dashboard-studio-dashboard-customization-made-easy.html)

[Splunkクイックリファレンスガイド](https://www.splunk.com/ja_jp/resources/splunk-quick-reference-guide.html)

[Lizzy Li's Blog Posts](https://www.splunk.com/en_us/blog/author/elizabethl.html)

[無料トライアル版とダウンロード](https://www.splunk.com/ja_jp/download.html)

[コースカタログ](https://www.splunk.com/ja_jp/training/course-catalog.html?sort=Newest&search=dashboards)

# データ
[AkaRank Web サイトランキング](https://www.akamai.com/ja/security-research/akarank)

# ダークウェブ
[NICTER Blog](https://blog.nicter.jp/)

# アプリケーション
[JPCERT/CC 公式GitHub](https://github.com/JPCERTCC)

# 証明書
[Let's Encrypt](https://letsencrypt.org/ja/)
