- ドメイン
  - [JPRS whois(.jpの場合)](https://whois.jprs.jp/)
  - [InterNIC whois(.comや.netなどの場合)](https://lookup.icann.org/en)

- マルウェア
  - [Virustotal](https://www.virustotal.com/gui/home/upload)
    - [Virustotal sign-in](https://www.virustotal.com/gui/sign-in)
    - [Virustotal API1](https://docs.virustotal.com/reference/overview)
    - [Virustotal API2](https://docs.virustotal.com/reference/url-info)
    - [70以上のウイルス対策エンジンで一括検査！ VirusTotalの信頼性と使い方](https://vpn-taizen.com/virustotal_reliability/)
  - [トレンドマイクロ 脅威データベース](https://www.trendmicro.com/vinfo/jp/threat-encyclopedia)
  - [URLhaus](https://urlhaus.abuse.ch/)
  - [LOLBAS](https://lolbas-project.github.io/)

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
  - [JVN](https://jvn.jp/)
  - [MyJVN にようこそ](https://jvndb.jvn.jp/apis/myjvn/index.html)
  - [JVN iPedia](https://jvndb.jvn.jp/)
  - [JVN 注意警戒情報サービス](https://jvndb.jvn.jp/alert/)
  - [CVSS計算ソフトウェア多国語版](https://jvndb.jvn.jp/cvss/) 
  - [CVEをサーチするツール](https://zenn.dev/nana/articles/29db73f84f144f)
  - [CVEdetails.com](https://www.cvedetails.com/)
  - [CVEdetails.com APIs](https://www.cvedetails.com/documentation/apis)
  - [VI-Engine](https://vi-engine.com/general-vieuser/login?redirect=%2Fgeneral-vieuser%2Fhome)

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

# Microsoft Defender for Endpoint

https://learn.microsoft.com/ja-jp/

https://lsecurity.microsoft.com

aka.ms/Investigate-Incidents

aka.ms/Investigate-Alerts

aka.ms/MTPVideos(Incident Management Tutorial)

aka.ms/MTPDocsSH

aka.ms/zerotrust

aka.ms/aaddev

aka.ms/power-automate-docs

アラートの重大度

重大度

高 (赤) 
- 高度な永続的な脅威 (APT) に関連してよく見られるアラート。 
これらのアラートは、デバイスに与える可能性のある損害の重大度が高いため、リスクが高いことを示します。
たとえば、資格情報盗難ツールのアクティビティ、グループに関連付けられていないランサムウェア アクティビティ、セキュリティ センサーの改ざん、人間の敵対者を示す悪意のあるアクティビティなどがあります。

中 (オレンジ) 
- 高度な永続的脅威 (APT) の一部である可能性がある、エンドポイント検出と侵害後の動作からのアラート。 
これには、攻撃段階の一般的な動作、異常なレジストリの変更、疑わしいファイルの実行などが含まれます。
内部セキュリティ テストの一部である場合もありますが、高度な攻撃の一部でもある可能性があるため、調査が必要です。

低 (黄色) 
- 一般的なマルウェアに関連する脅威に関するアラート。 
たとえば、hack-tools、探索コマンドの実行、ログのクリアなどのマルウェア以外のハッキング ツールは、多くの場合、組織を対象とする高度な脅威を示していません。 
また、organization内のユーザーによる分離されたセキュリティ ツールのテストからも発生する可能性があります。

情報 (灰色)
- ネットワークに有害と見なされない可能性があるが、潜在的なセキュリティ問題に対する組織のセキュリティ認識を促進できるアラート。

Microsoft Defender ウイルス対策 (Microsoft Defender AV) と Defender for Endpoint アラートの重大度は、異なるスコープを表しているため、異なります。 

Microsoft Defender AV の脅威の重大度は、検出された脅威 (マルウェア) の絶対重大度を表し、感染した場合に個々のデバイスに潜在的なリスクに基づいて割り当てられます。
Microsoft Defender for Endpoint アラートの重大度は、検出された動作の重大度、デバイスに対する実際のリスク、および最も重要なのは組織に対する潜在的なリスクを表します。

Microsoft Defender AV によって検出された脅威を対象とする Defender for Endpoint アラートの深刻度は、
脅威がデバイスに感染せず、実際の損害がなかったため "通知" として分類されます。

実行中に商用マルウェアに関するアラートが検出されましたが、Microsoft Defender AV によってブロックおよび修復されたアラートは、
個々のデバイスに何らかの損害を与えた可能性がありますが、組織の脅威を引き起こさないため、"低" に分類されます。

実行中に検出されたマルウェアに関するアラート。
個々のデバイスだけでなく、最終的にブロックされたかどうかにかかわらず、organizationに脅威を与える可能性があるアラートは、"Medium" または "High" にランク付けされる可能性があります。

ブロックまたは修復されなかった疑わしい動作アラートは、同じ組織の脅威に関する考慮事項に従って、"Low"、"Medium"、または "High" とランク付けされます。

【Microsoft セキュア スコアについて】
Microsoft Defender ポータルの 露出管理 ツールの一部です。セキュリティ スコアの推奨事項に従うことで、組織を脅威から保護できます。 
組織は Microsoft Defender ポータルの一元化されたダッシュボードから、Microsoft 365 の ID、アプリ、デバイスを監視してセキュリティを改善できます。

【セキュア スコアに含まれる製品】
現在、次の製品が推奨されています。

Microsoft Defender for Office
Exchange Online
マイクロソフト エントラ ID
Microsoft Defender for Endpoint（エンドポイント用マイクロソフトディフェンダー）
Microsoft Defender for Identity
クラウドアプリ向けのMicrosoft Defender
Microsoft Purview 情報保護
Defender for Cloud Apps（クラウドアプリケーション用ディフェンダー）
Microsoft Teams
アプリ ガバナンス
Citrix ShareFile
Docusign
GitHub
Okta
セールスフォース
ServiceNow
SharePoint Online
ズーム

【スコアを改善するためのアクションを実行する】
[ 推奨されるアクション ] タブには、考えられる攻撃対象領域に対処するセキュリティに関する推奨事項が一覧表示されます。 
また、それら状態 (対処予定、計画済み、リスクの許容、サード パーティによる解決、代替の軽減策による解決、完了) も示されます。
すべての改善アクションを検索、フィルター処理、およびグループ化できます。

# フレームワーク
[MITRE ATT&CK](https://attack.mitre.org/)

[MITRE ATLASとは何か？：概要編](https://www.trendmicro.com/ja_jp/jp-security/25/b/expertview-20250228-01.html)

[FedRAMP](https://www.trendmicro.com/ja_jp/jp-security/23/k/securitytrend-20231130-01.html#1)

[日本ネットワークセキュリティ協会(JNSA) 生成AIを利用する上でのセキュリティ成熟度モデル 公式GitHub](https://github.com/JNSA-AISecurityWG/Generative_AI_Doc)

[IPA AIセーフティに関するレッドチーミング手法ガイド](https://aisi.go.jp/effort/effort_framework/guide_to_red_teaming_methodology_on_ai_safety/)

[サービスの統制を保証する「SOC2」の概要をざっくりまとめてみた](https://dev.classmethod.jp/articles/soc2_overview/)

[経産省「サプライチェーン強化に向けたセキュリティ対策評価制度構築に向けた中間取りまとめ」公表](https://scan.netsecurity.ne.jp/article/2025/04/28/52761.html)

https://www.meti.go.jp/press/2025/04/20250414002/20250414002.html

https://www.meti.go.jp/press/2025/04/20250414002/20250414002-1.pdf

- NIST文書
  - [NIST Special Publication 800-37 Revision 2](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/NIST.SP.800-37r2_JA.pdf)
  - [NIST Special Publication 800-53 Revision 5](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/begoj9000000bbdx.pdf)
  - [NIST Special Publication 800-53B](https://www.ipa.go.jp/security/reports/oversea/nist/ug65p90000019cp4-att/begoj9000000bbez.pdf)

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

# 暗号鍵管理
[CRYPTREC 暗号鍵管理システム設計指針（基本編）ドラフト版（2019.7.12 版）](https://www.cryptrec.go.jp/report/archives/cryptrec-gl-3002-0.0.pdf)

[NIST cryptographic Key Management System (CKMS)](https://csrc.nist.gov/glossary/term/cryptographic_key_management_system)

[IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理ガイドライン](https://www.ipa.go.jp/security/crypto/guideline/ckms.html)

[IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理システム設計指針（基本編）Ver.1](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3002-1.0.pdf)

[IPA CKMS（Cryptographic Key Management System）関連 CKMS設計指針（基本編）チェックシート](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3002-1.0-checksheets.pdf)

[IPA CKMS（Cryptographic Key Management System）関連 暗号鍵管理ガイダンス ～暗号鍵管理システム設計指針の理解を助ける副読本～ Ver.1](https://www.ipa.go.jp/security/crypto/guideline/gmcbt80000005u7d-att/ipa-cryptrec-gl-3004-1.0.pdf)

- 脆弱性評価・管理
    - [IPA 脆弱性対策関連情報](https://www.ipa.go.jp/security/vuln/scap/index.html)
    - [IPA 共通脆弱性評価システムCVSS v3概説](https://www.ipa.go.jp/security/vuln/scap/cvssv3.html)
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

# サーバ証明書
[Let's Encrypt](https://letsencrypt.org/ja/)

[HTTPSの普及と証明書の無料発行に寄与--「Let's Encrypt」の軌跡](https://japan.zdnet.com/article/35235355/)

[Let's Encryptは最短6日間、加速するサーバー証明書有効期間の短期化](https://xtech.nikkei.com/atcl/nxt/column/18/00001/10361/)

[世界最大の認証局Let's EncryptがOCSPサポート停止、企業ユーザーにも影響](https://xtech.nikkei.com/atcl/nxt/column/18/02958/092600001/?i_cid=nbpnxt_sied_blogcard)

[サーバー証明書はOCSPサポート停止後どうなる、Let's Encryptの別の狙い指摘する声](https://xtech.nikkei.com/atcl/nxt/column/18/02958/092700002/)

[OV証明書とEV証明書の見分け方](https://qiita.com/hisato_imanishi/items/0aed2c3f5f87c1848d34)

[DV証明書/OV証明書/EV証明書の確認方法](https://qiita.com/testnin2/items/51697ad87f896f154a80)

[DV、OV、EVの各 SSL証明書の違いとは？](https://www.digicert.com/jp/difference-between-dv-ov-and-ev-ssl-certificates)
