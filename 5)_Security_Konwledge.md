## JPCERT/CC
[セキュアコーディング](https://www.jpcert.or.jp/securecoding/)

[ライブラリ](https://www.jpcert.or.jp/magazine/)

## デジタル庁
[マイナンバーカードに格納される公的個人認証サービスについて](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/1f2fb150-febe-4bee-b691-f02f68c4e8d4/e376536f/20221219_private-businessjpki-introduction_outline_02.pdf)

[特定認証業務の基準の改正スケジュール等の周知について(令和6年5月15日)](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/614eb74c-d84f-4945-8293-8f36d3a2d4c7/1c74e80d/20240515_digitalsign_law_01.pdf)

## NTTコミュニケーションズ
[痕跡が消えるサイバー攻撃 - Windows標準機能を悪用するファイルレスマルウェア](https://www.ntt.com/content/dam/nttcom/hq/jp/bizon/pdf/sec/cybersec07.pdf)

## GMOイエラエ
[IETFにおける耐量子暗号関連WG(PQUIP)の紹介](https://gmo-cybersecurity.com/blog/ietf117-pquip-report/)

## PowerDMARC
[DMARCタグについて](https://powerdmarc.com/ja/what-are-dmarc-tags/)

## IBM
[共通脆弱性評価システム（CVSS）とは？](https://www.ibm.com/jp-ja/think/topics/cvss)

## その他
[Alexaランキングとは（徹底解説）](https://kinsta.com/jp/blog/alexa-rank/)

[データ漏えいから守る！記録媒体の破壊とデータ消去サービスの詳細解説](https://soho-jp.com/column16332/)

[マイナンバーカードに使われる公開鍵暗号方式とは？その仕組みを解説](https://www.gmosign.com/media/trend/mynumber/)

[マイナカードの電子証明書切れ「特需」で発行の1500万枚に](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/092400133/040800161/?i_cid=nbpnxt_ranking)

[reCAPTCHA（リキャプチャ）とは](https://frauddetection.cacco.co.jp/media/news/1708/)

[コードをいじらずにPythonアプリケーションのメモリリークを検証する方法](https://tech.curama.jp/entry/2020/12/02/174938)

[メモリーリーク](https://c-lang.sevendays-study.com/column-28.html)

[令状のカナリア（Warrant Canary）とは](https://www.cloudflare.com/ja-jp/learning/privacy/what-is-warrant-canary/)

令状のカナリアとは、サービスプロバイダーが行為を行っていないことを記述した公的な声明であり、
サービスプロバイダーがその行為を行うよう法的命令を受けたが、その開示を禁止されている場合、声明は削除されます。

令状カナリアは、通常、透明性レポートに表示されます。透明性レポートとは、ある組織が定期的に発行する報告書で、法執行機関の情報要求について報告するものです。
一部の透明性レポートには、政府の介入の結果、コンテンツが削除またはブロックされた頻度も記載されています。

透明性レポートの最新版から令状のカナリアが消えた場合、
その記述はもはや適用されないこと、言い換えれば、政府機関からカナリアに記載されたとおりの要請を受けたことを示します。

[脆弱性対処の優先順位を決める"脱CVSS"のススメ](https://mnb.macnica.co.jp/2024/07/asm/priority.html)

[IOCとIOAとは？](https://www.satorifactory.jp/overview-endpoint-detection-response/)

IOC (Indicator of Compromise):
既知の攻撃のデータベース。過去に攻撃に使用された情報がデータベースとして登録されており、攻撃を受けた時に残された痕跡を照合することで、攻撃を検知することが可能です。
こちらは侵害された後の「事後対応」を目的とした対応と復旧に利用されます。具体的には、マルウェアのハッシュやファイル名、既知の脆弱性、攻撃に利用されたIPアドレスなどが含まれます。

IOA (Indicator of Attack):
未知の攻撃のデータベース。こちらは攻撃の侵害前の「事前対応」を目的とした検知を行います。
異常なユーザー活動、ネットワークトラフィックの異常、予期しないシステム変更、特定の攻撃パターンなど攻撃の試みを示す兆候が含まれます。IOAは、攻撃が成功する前に早期に検出し、対処するために使用されます。

[PoCやキャンペーンサイトの総点検を、破棄したS3バケットがマルウエア拡散の温床に](https://xtech.nikkei.com/atcl/nxt/column/18/00989/051200177/)

S3バケットを削除した後、数時間が経過すると、他のユーザーが同じバケット名で新たなバケットを作成できてしまうのがリスクの要因だ。攻撃者はこの仕組みを悪用する。削除済みのS3バケットのリンクを攻撃者が発見すると、攻撃者のAWSアカウントで同じ名前のバケットを再作成する。そこに不正なファイルを配置し、利用者がアクセスするのを待つ。Webサイトやアプリケーションからアクセスしたユーザーは、正規のファイルと誤認して、攻撃者が用意したマルウエアなど悪質なファイルをダウンロードしてしまう恐れがある。

[LockBit2.0がグループポリシーで自身を拡散させる様子(YouTube動画)(※広告に注意)](https://www.youtube.com/watch?v=Co8mRfd0iPM)

[LockBit2.0 の GUI が実際に動作する様子(YouTube動画)(※広告に注意)](https://www.youtube.com/watch?v=-LEKTd4rJTU)

[GUIDとUUIDの違い](https://tex2e.github.io/blog/protocol/uuid-and-guid)

GUID（Globally Unique Identifier）とUUID（Universally Unique Identifier）は、どちらも128ビットの一意識別子ですが、以下のような違いがあります。
1. **定義と標準化**
   - **UUID** は、RFC 4122で定義された標準的な識別子であり、広く使用されています。
   - **GUID** は、Microsoftが提唱した識別子であり、Windows環境で特に使われます。

2. **表記の違い**
   - **UUID** は通常、小文字で表記されます（例: `f700105f-0037-47b6-816a-594b08b43c6d`）。
   - **GUID** は大文字で表記されることが多い（例: `3297F0F2-35D3-4231-919D-1CFCF4035975`）。

3. **バージョンと生成方法**
   - **UUID** にはバージョン1～5があり、MACアドレスやタイムスタンプを利用するもの、乱数を使うものなど、異なる生成方法があります。
   - **GUID** はUUIDのバージョン4（乱数ベース）とほぼ同じ方法で生成されることが多い。

**実際の用途**
- **UUID** は、データベースの主キーや分散システムでの識別子として広く利用されます。
- **GUID** は、WindowsのレジストリキーやCOMオブジェクトの識別子としてよく使われます。

つまり、技術的にはUUIDとGUIDはほぼ同じものですが、**GUIDはMicrosoftの実装に特化した名称**であり、**UUIDはより汎用的な識別子**として使われています。

どちらを使うべきかは、環境や用途によりますが、Windows環境ではGUID、その他のシステムではUUIDが一般的です。

## Exploit
[Poll Maker < 5.5.4 - Admin+ Stored XSS](https://wpscan.com/vulnerability/05d5010b-94eb-4fd3-b962-e2a16c032b71/)

[Multiple vulnerabilities in SonicWall SMA 100 series (FIXED)](https://www.rapid7.com/blog/post/2025/05/07/multiple-vulnerabilities-in-sonicwall-sma-100-series-2025/)
