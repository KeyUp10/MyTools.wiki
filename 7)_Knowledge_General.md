***
| BIOS | Basic I/O System | 
| :--- | :--- | 
| UEFI | Unified Extensible Firmware Interface | 
***
- Webアプリケーション
  - Webの基本要素はURI、HTML、HTTPだが、これだけでは条件に応じて動的に表示する内容を変更することはできない
  - CGI(サーバーサイドアプリケーション)やJavaScript(クライアントサイドアプリケーション)と言ったWebブラウザで利用するアプリケーションのこと

| 仕組み | 説明 |
| :--- | :--- | 
| CGI(サーバーサイドアプリケーション) | サーバー上でプログラムを実行し、その結果を表示できる |
| | CGI(Common Gateway Interface)は、Webサーバーが外部プログラムを呼び出すサーバーサイドアプリケーションの仕組み | 
| | CGIを使うとユーザーの操作に応じてさまざまに変化する情報（動的な情報）を転送することができる | 

| 仕組み | 説明 |
| :--- | :--- | 
| JavaScript(クライアントサイドアプリケーション) | Webブラウザ上でプログラムを実行できる |
| | JavaScriptはHTMLに埋め込めるプログラミング言語で、多くの種類のWebブラウザ上で動作する
| | JavaScriptが埋め込まれたHTMLを、ブラウザがHTTPでダウンロードすると、JavaScriptで記述されたプログラムがクライアント側で実行される |
| | これらのプログラムは、ユーザーが入力した数値が許容範囲を超えている場合や、入力や選択が必須の欄が未入力である場合のチェックの処理などに使われる |
| | HTMLやXMLドキュメントの論理的な構造（DOM：Document Object Model）をJavaScriptで操作し、Webページとして表示する情報やスタイルを動的に変更することもできる |
| | 近年では、サーバーからWebページ全体を読み込むことなくJavaScriptでDOMを操作し、<br>より動的なWebサイトを作成することも可能になってきた(Ajax（Asynchronous JavaScript and XML）) |

***

<img width="718" height="271" alt="image" src="https://github.com/user-attachments/assets/d49d17ab-ccd3-402c-a58b-c4f02d382e7c" />
<img width="730" height="188" alt="image" src="https://github.com/user-attachments/assets/53160e6e-d249-4afb-aa64-917c25bb3c79" />

***
動画ファイルの拡張子には、「.mp4」「.mov」「.avi」「.wmv」などがあります。
これらは動画のファイル形式をあらわすもので、「コーデック」ではありません。

動画ファイルは1つのデータのように見えますが、映像データと音声データを一緒に入れられる「入れ物」のような構造になっています。
そのため、動画ファイルは「コンテナ（入れ物）」とも呼ばれています。

動画ファイル内の映像データと音声データは、それぞれエンコード（符号化／圧縮）された状態で格納されています。
そしてそれを再生するときには、それぞれをデコード（復号化／復元）する必要があります。
この場合の、映像データをエンコードおよびデコードするための技術規格を「ビデオコーデック」、音声データをエンコードおよびデコードするための技術規格を「オーディオコーデック」と呼んでいます。

代表的なビデオコーデックとオーディオコーデックには、次のようなものがあります。

◇ビデオコーデック：MPEG-1、MPEG-2、MPEG-4、H.264、H.265、Apple ProRes

◇オーディオコーデック：MP3、AAC、AC-3、FLAC、PCM
***
明るさを主に256階調（8ビット）で表現する従来の画像フォーマットは、SDR（Standard Dynamic Range）と呼ばれています。
それに対して、明るさを主に1024階調（10ビット）以上にして白飛びや黒つぶれをおさえ、よりリアルな表現を可能にした技術をHDR（High Dynamic Range：ハイダイナミックレンジ）と呼んでいます。

標準的なJPEGは256階調（8ビット）のみのサポートで、HDRには対応していません。
ただし後継の「JPEG XL」などはHDRに対応しています。

標準的なPNGは8ビットまたは16ビットをサポートしていますが、HDRには対応していません。
ただし、今後はサポートする方向で拡張版の研究が進められています。

WebPは最大12ビットまでサポートしていますが、HDRのメタデータには対応していないため、標準的にHDRに対応しているとは言えません。

HEIF(HEIC)はAppleが採用している画像フォーマットで、HDR（ドルビービジョン）に対応しています。

AVIF(AV1 Image File Format)は、2024年の段階ですべての主要なWebブラウザでサポートされている画像フォーマットで、HDRに対応しています。

***
WWPN（World Wide Port Name）は、ファイバーチャネル（FC）やiSCSIなどのSAN（ストレージエリアネットワーク）環境で、
ストレージ機器やサーバーの各ポートに割り当てられる世界に一つだけの固有の識別子で、EthernetにおけるMACアドレスのような役割を果たします。

WWPNとWWNNの違い
WWPN (World Wide Port Name): 各ポートに割り当てられる固有の128ビットの識別子（例: 50:00:00:00:c9:0a:1a:2b）。
WWNN (World Wide Node Name): HBA（ノード）自体に割り当てられる識別子。WWPNはWWNNから生成されることが多いです。 

プロトコルとの関係
WWPNは、ファイバーチャネルプロトコル（FCP）やiSCSIプロトコル上で、機器と通信するための「住所」として機能します。
プロトコル自体（例：FCP）が通信のルールを定め、WWPNがそのルールの中で通信相手を特定する役割を担う、という関係性です。 

iSCSIプロトコルは、
SCSIコマンドをTCP/IPでカプセル化し、トランスポート層**（TCP/IP）上で動作するブロックレベルのストレージプロトコルです。
物理層（Ethernet）とネットワーク層（IP）を介して、イニシエータ（クライアント）とターゲット（ストレージ）間でSCSIコマンド（ブロックデータ）をやり取りします。
これにより、標準のIPネットワーク上でストレージをローカルディスクのように扱えるのが特徴です。 

iSCSIプロトコルのレイヤー構造（概念）
・アプリケーション層（SCSI層）: ブロックレベルのデータ転送要求（SCSIコマンド）
・トランスポート層（TCP層）: SCSIコマンドをTCP/IPパケットにカプセル化し、信頼性の高い通信を保証
・ネットワーク層（IP層）: IPアドレスを使ってデータパケットをルーティング
・データリンク層（Ethernet層）: 実際のデータ転送（通常はEthernetを使用）
***
[Markdown入門ガイド：これだけは知っておきたい基本と便利な技](https://qiita.com/i-chini-techoes/items/b77c4370be167c2def2b)

[ITエンジニアを目指すなら覚えておきたいMarkdown記法](https://blog.pyq.jp/entry/IT_tips_180502)

[Microsoft Teams の Markdown 書式設定を使用する](https://support.microsoft.com/ja-jp/office/microsoft-teams-%E3%81%AE-markdown-%E6%9B%B8%E5%BC%8F%E8%A8%AD%E5%AE%9A%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B-4d10bd65-55e2-4b2d-a1f3-2bebdcd2c772#id0ebd=%E3%83%87%E3%82%B9%E3%82%AF%E3%83%88%E3%83%83%E3%83%97)

[Markdow で表を作成する方法](https://support.microsoft.com/ja-jp/office/microsoft-teams-%E3%81%AE-markdown-%E6%9B%B8%E5%BC%8F%E8%A8%AD%E5%AE%9A%E3%82%92%E4%BD%BF%E7%94%A8%E3%81%99%E3%82%8B-4d10bd65-55e2-4b2d-a1f3-2bebdcd2c772#id0ebd=%E3%83%87%E3%82%B9%E3%82%AF%E3%83%88%E3%83%83%E3%83%97)
***
| ポスト量子暗号(PQC)について | |
| :----- | :----- |
| 格子基盤暗号 | 高次元格子の最短ベクトル問題などに基づいている。ML-KEMなどが代表的。 |
| ハッシュ基盤署名 | 暗号学的ハッシュ関数の安全性に依存。LMS/XMSSなどが標準化されている。 |
| 符号基盤暗号 | 誤り訂正符号の復号の難しさを利用。歴史が長く、信頼性が高い方式。 |
***
NIST PQC標準の概要について
|  | FIPS 203(鍵カプセル化) | FIPS 204(デジタル署名) | FIPS 205(デジタル署名) | 
| :----- | :----- | :----- | :----- |
| 名称 | ML-KEM(旧Kyber) | ML-DSA(Dilithium) | SLH-DSA(SPHINCS+) |
| 方式 | 格子暗号(Module-LWE) | 格子暗号(Module-LWE/SIS) | ハッシュベース暗号 |
| 用途 | TLS鍵交換・VPN・SSH | コード署名・証明書・JWT | ファームウェア署名・長期証明書 |
| 鍵サイズ | Kyber-512 / 768 / 1024 | Dilithium2 / 3/ 5 | SHA2-128s/f/192s/256s/f |
|  | 最も広く実装済。OpenSSL3.x / BoringSSLで統合 | Sigstore / cosignへの統合が進行中 | 格子暗号の代替。量子安全性の保守的選択 |
***
Webブラウザで `http://localhost` に接続すると、自身の内部で動作するWebサーバにアクセスしに行きます（青色矢印）。
<img width="557" height="307" alt="image" src="https://github.com/user-attachments/assets/df7e9370-1a77-41e4-9352-c3ee918cf0e1" />
***